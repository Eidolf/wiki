---
title: Net-App CLI
description: Nützliche Befehle um Net-App Speicher über die Command Line zu verwalten
published: true
date: 2026-12-15T18:55:07.773Z
tags: net-app, speicher, storage, cli
editor: markdown
dateCreated: 2025-09-15T08:14:47.149Z
---

> Diese gesamte Seite ist mit Vorsicht zu betrachten, ich bein kein NetApp Experte und mache das nur mit "learning by doing". Abfragen sollte kein Problem darstellen und bei allen Konfigurationen bei welchen Datenverlust stattfinden kann, werde ich einen weiterer Warnungsblock im Wiki eingefügen.
{.is-warning}

# Abfragen
## Speicher von VServern
- Aufbau
`vol show -vserver "vserver Name"`
- Beispiel (Name von vserver = freigaben1)
`vol show -vserver freigaben1`

# Aktionen
## Lizenzen Eintragen und auslesen
> Getestet bei Version 9.8P21, kann bei neueren Versionen anders sein.
{.is-info}

Auslesen: `system license show`
Setzen: `system license add -license-code <Lizenzschlüssel>`

Prüfen für welchen Node der Key gedacht ist: `system node show -fields serialnumber`

## Speicher von VServern erweitern
- Aufbau
`vol size -vserver "vserver Name" -volume "Volume Name" +"Speichergröße in MB,GB,TB"`
- Beispiel (Name von vserver = freigaben1, Volume = Datengrab, 10GB mehr Speicher)
`vol size -vserver freigaben1 -volume Datengrab +10GB`

## Herunterfahren
1. Befehl eingeben
`system node halt -node * -ignore-quorum-warnings true -inhibit-takeover true`
2. An Komsole sieht man das sie heunterfahren, Anzeige "Loader-A"
3. Kippschalter umstellen (optional)

# Erweiterte Root Partitions Verteilung
> Folgende Anleitung hat schlussendlich nicht funktioniert und wurde nach dem Cluster Wizard zerstört. Somit lasse ich diese Anleitung nur stehen, um zu sehen was ausprobiert wurde.
{.is-danger}

> Hier wird definitiv Datenverlust stattfinden, ich konnte diese Aufgabe ein paar mal durchtesten, da ich auf grüner Wiese angefangen habe.
{.is-warning}
## Einleitung
Ich habe zwei Shelfs im Einsatz, eines mit 
Shelf 1 (24 3,5 Zoll Schächte)
- 12 x 8TB Platten in den oberen Slots
- 12 x 2TB Platten in den unteren Slots
Shelf 2 (24 2,5 Zoll Schächte)
- 24 x 1,2TB Platten

**Shelf 2** ist kein Problem, da die Platten nicht automatisch für das System Root verwendet werden, aber bei Shelf 1 konnte ich nicht unterteilen und der Automatismus hat immer Root quer über alle Platten verteilt.
In meinen Augen konnte somit nicht der volle Speicherplatz der großen Platten genutzt werden und es musste mit Tricks gearbeitet werden.

## Vorgehen
### Kurze Zusammenfassung
Ich denke dieser ganze "Trick" ist nur mit ADP Initialisierung möglich.

FSAS sind die großen Platten
BSAS sind die kleinen Platten

Root soll ausschließlich auf die kleineren Platten

### Ausgeführte Befehle
1. System ist im Halt Modus
**Anzeige `Loader A/B`**
Hier folgenden Befehl:
`LOADER> boot_ontap`

2. Unter dem Laden der Komponenten wird irgendwann gefragt ob man mit
**Ctrl-C** drücken ins Boot-Menü will, 
Ja möchte man

3. Im Boot Menü 
`(9) Configure Advanced Drive Partitioning`

4. Danach
`(9a) Unpartition all disks and remove their ownership information.`

5. Wenn das durch ist, kann es evtl. verschieden weiter gehen, bei mir folgendermaßen.
`(5)  Maintenance mode boot.`
dort rein um danach einen 

6. `halt` durchzuführen

> Die ganzen bisherigen Befehle habe ich relativ Zeitgleich auf beiden Nodes durchgeführt
{.is-info}

7. Große Disk physisch entfernen

8. Wieder in Boot Menü leider nochmal alles (jedenfalls bei mir)
`9 > 9a > 9b`

9. Nach dem Neustart ist man im Cluster Wizard, hier mit Exit rausgehen.

10. Dann muss man einfach mit admin ohne Passwort in den SP Modus

11. Prüfen ob Root auf die BSAS Platten verteilt wurde mit 
`storage disk show -partition-ownership`

12. Mit `halt` wieder in den Loader Modus

13. FSAS (große Disks) wieder einbauen

14. `boot_ontap`

15. Entweder nochmal prüfen ob die Root Partition nur auf den kleinen Disks liegt (bei mir war es der Fall) oder gleich den Cluster Wizard durchlaufen.


# ONTAP 9.8P21 – CIFS über LAG (ifgrp) einrichten und LIF sauber migrieren
Ziel
Ich möchte eine CIFS‑LIF auf eine LACP‑Bündelung (ifgrp, z. B. a0a) legen.
Weil die ONTAP 9.8‑GUI Broadcast Domains nicht vollständig bearbeiten kann, nutze ich GUI + CLI:

GUI: ifgrp (LAG) anlegen/prüfen, LIF migrieren  
CLI: Ports zur Broadcast Domain hinzufügen (Pflicht, sonst Fehlermeldung „An eligible port was not found“)

## 1. ifgrp (LAG) am Node anlegen/prüfen (GUI)

System Manager öffnen.  
Network → Ethernet Ports (oder Settings → Network je nach 9.8‑Build).  
Interface Groups / LAGs anzeigen.  
Eine neue ifgrp erstellen oder prüfen (z. B. a0a):

Mode: LACP (active)  
Member Ports: meine gewünschten physischen Ports (z. B. e0c, e0d oder 10 GbE‑Ports)  
Load Distribution/Hash: IP oder MAC+IP (für SMB i. d. R. optimal)

Sicherstellen, dass die ifgrp up ist.

Hinweis: Ich lege pro Node eine eigene a0a an (Node‑lokal, LAGs sind nicht node‑übergreifend).

## 2. a0a der richtigen Broadcast Domain zuordnen (CLI)
Die GUI von ONTAP 9.8 kann das nicht zuverlässig – deshalb CLI.

2.1 LIF‑Kontext prüfen (Name der Broadcast Domain herausfinden)

```
network interface show -vserver <SVMNAME> -lif <LIFNAME> -fields ipspace,broadcast-domain,home-node,home-port,address
```

Ich merke mir IpSpace und Broadcast‑Domain der LIF (z. B. Default / Data).

2.2 Prüfen, ob a0a sichtbar ist

```
network port show -node <NODE2> -port a0a
```

2.3 a0a zur Broadcast Domain hinzufügen  
Wichtig: Ich nutze genau den IpSpace und die Broadcast Domain der LIF aus 2.1.

```
network port broadcast-domain add-ports \
  -ipspace <IPSPACE> \
  -broadcast-domain <BDOM> \
  -ports <NODE2>:a0a
```

Beispiel:

```
network port broadcast-domain add-ports \
  -ipspace Default \
  -broadcast-domain Data \
  -ports eidnas02:a0a
```

2.4 Verifizieren

```
network port broadcast-domain show -ipspace <IPSPACE> -broadcast-domain <BDOM>
```

Jetzt sehe ich node2:a0a in der Port‑Liste dieser Domain.

Ohne diesen Schritt bekommt die LIF‑Migration den Fehler „An eligible port was not found“.

## 3. (Optional) Failover‑Group passend setzen (GUI oder CLI)  
Ich möchte, dass meine CIFS‑LIF nur auf die passenden Ports (beider Nodes) failovern darf.

GUI:  
Network → Failover Groups → Gruppe öffnen oder erstellen → a0a von node1 und node2 hinzufügen → Save.

CLI:

```
# Gruppe erstellen (falls nicht vorhanden)
network interface failover-groups create -vserver <SVMNAME> -failover-group cifs_fg

# Ports hinzufügen
network interface failover-groups add-ports \
  -vserver <SVMNAME> -failover-group cifs_fg \
  -ports <NODE1>:a0a,<NODE2>:a0a

# LIF der Failover Group zuweisen
network interface modify -vserver <SVMNAME> -lif <LIFNAME> -failover-group cifs_fg
```

## 4. LIF auf a0a migrieren und Home‑Port setzen (GUI oder CLI)

4.1 Live‑Migration (ohne Downtime für SMB3)

GUI:  
SVM → Network Interfaces → LIF auswählen → Migrate →  
Destination Node auswählen → Destination Port: a0a → Apply

CLI:

```
network interface migrate \
  -vserver <SVMNAME> \
  -lif <LIFNAME> \
  -destination-node <NODE2> \
  -destination-port a0a
```

4.2 Home‑Port anpassen

GUI:  
LIF Edit → Home `Node/Port` auf `<NODE2>/a0a` stellen.

CLI:

```
network interface modify \
  -vserver <SVMNAME> \
  -lif <LIFNAME> \
  -home-node <NODE2> \
  -home-port a0a
```

Tipp:  
Mit

```
network interface show -failover -vserver <SVMNAME> -lif <LIFNAME>
```

sehe ich alle eligible Failover Targets.

## 5. LACP/SMB‑Optimierung (Best Practices)

- LACP Mode: active (Switch‑seitig active/active)
- Hash/Distribution: IP oder MAC+IP
- SMB Multichannel aktiv
- MTU konsistent (1500 oder 9000)
- Mindestens 1–2 CIFS‑LIFs pro Node

## 6. Typische Fehler & schnelle Checks

Fehler: *An eligible port was not found*  
Ursache: a0a ist nicht in der richtigen Broadcast Domain / IpSpace / Failover‑Group.

Checkliste:

```
network interface show -vserver <SVM> -lif <LIF> -fields ipspace,broadcast-domain,home-node,home-port,address
network port show -node <NODE> -port a0a
network port broadcast-domain show -ipspace <IPSPACE> -broadcast-domain <BDOM>
network interface show -failover -vserver <SVM> -lif <LIF>
```

## 7. Rollback

```
network interface migrate -vserver <SVM> -lif <LIF> -destination-node <ALT_NODE> -destination-port <ALT_PORT>
network interface modify -vserver <SVM> -lif <LIF> -home-node <ALT_NODE> -home-port <ALT_PORT>
network port broadcast-domain remove-ports \
  -ipspace <IPSPACE> \
  -broadcast-domain <BDOM> \
  -ports <NODE2>:a0a
```

## 8. Plattform‑Hinweise (FAS2554)

- ifgrp/LACP ist pro Node separat  
- HA erfolgt über LIF‑Failover  
- SMB profitiert von Multichannel & Transparent Failover

Kurzfazit:

- GUI: ifgrp/LAG anlegen, LIF migrieren, Failover Group setzen  
- CLI: a0a der Broadcast Domain hinzufügen  
- Danach keine „eligible port“‑Fehler mehr.

# Volume unterbrechungsfrei in ein anderes Aggregat verschieben (ONTAP Volume Move)
Diese Anleitung gilt für alle ONTAP‑Systeme mit FlexVol Volumes.

## 1. Ausgangslage prüfen
Bevor ein Volume verschoben wird, müssen folgende Daten geprüft werden:
1.1 Welches Volume soll verschoben werden?
`volume show -volume <VOLUME_NAME> -fields aggregate,state,tiering-policy`
1.2 Größe und Nutzung des Volumes prüfen
`volume show -volume <VOLUME_NAME> -fields size,used,available`
1.3 Welches Aggregat ist das neue Ziel?
Kapazität prüfen:
`aggr show -aggregate <ZIEL_AGGR> -fields size,available,state`

## 2. Platz im Zielaggregat sicherstellen
Wenn das Zielaggregat zu wenig Platz hat, müssen alte oder ungenutzte Volumes gelöscht oder verschoben werden.
2.1 Volumes im Zielaggregat anzeigen
`volume show -aggregate <ZIEL_AGGR> -fields volume,size,used`
2.2 Nicht benötigtes Volume löschen
(Nur wenn sicher!)
```
volume offline -vserver <SVM> -volume <VOLUME>
volume delete -vserver <SVM> -volume <VOLUME>
```
2.3 Alternativ: Volume in anderes Aggregat verschieben
`volume move start -vserver <SVM> -volume <VOLUME> -destination-aggregate <ANDERES_AGGR>`

## 3. Unterbrechungsfreien Volume‑Move starten
Wenn genug Platz vorhanden ist, kann das Volume „live“ verschoben werden.
Volume Move starten
`volume move start -vserver <SVM> -volume <VOLUME> -destination-aggregate <ZIEL_AGGR>`

ONTAP führt dabei:
- Block‑Copy im Hintergrund
- anschließenden „Cutover“ mit typischer Unterbrechung < 10 Sekunden durch.

Hyper‑V, VMware, LUN‑basiert, NFS, SMB → alles bleibt online.

## 4. Status des Volume‑Moves überwachen
Status prüfen
`volume move show`

Detaillierter Status
`volume move show-details`

## 5. Abschlussphase: Cutover
ONTAP führt einen kurzen „Cutover“ durch, bei dem das Volume final umgeschwenkt wird.
Falls manuell erforderlich:
`volume move trigger-cutover -vserver <SVM> -volume <VOLUME>`
Dies passiert normalerweise automatisch.

## 6. Nachkontrolle
6.1 Prüfen, ob Volume im neuen Aggregat liegt
`volume show -volume <VOLUME> -fields aggregate`
6.2 LUN‑Mappings prüfen (optional)
LUNs werden automatisch korrekt übernommen:
`lun show -fields path,mapped`
6.3 Eventuelle SnapMirror/SnapVault Beziehungen
`snapmirror show`

Hinweise & Best Practices
- Volume Move ist vollständig online und für Produktions‑VMs geeignet
- Vorher immer Platz im Zielaggregat prüfen
- Aggregate müssen vom selben HA‑Pair sein
- FlexVols bis mehrere hundert TB → problemlos
- Volume Move erzeugt Last → am besten nicht während Backup‑Fenstern

# Hyper-V-Cluster: iSCSI-Pfade fehlen trotz erfolgreichem Porttest

## 1. Ausgangslage

Ein Hyper-V-Cluster besteht aus zwei Hosts. Beide sollen über jeweils zwei iSCSI-Verbindungen auf dieselben Cluster-LUNs der Storage VM `svm_hyperv` zugreifen.

Alle Hostnamen, SVM-/LIF-Namen und IP-Adressen dieses Beispiels sind fiktiv. Die Adressen stammen aus dem Dokumentationsnetz `192.0.2.0/24`; sie sind vor einer Umsetzung durch die tatsächlichen Werte zu ersetzen. Die Tabelle bildet die vorgegebene Pfadzuordnung ab und ist keine allgemeine Empfehlung für das Netzwerkdesign.

| Hyper-V-Host | Lokale iSCSI-IP (Initiator) | NetApp-Node | Ziel-IP (Target-LIF) | Beispiel-LIF |
|---|---|---|---|---|
| `hv-a` | `192.0.2.101` | `node-a` | `192.0.2.11` | `iscsi_a1` |
| `hv-a` | `192.0.2.102` | `node-b` | `192.0.2.13` | `iscsi_b1` |
| `hv-b` | `192.0.2.103` | `node-b` | `192.0.2.14` | `iscsi_b2` |
| `hv-b` | `192.0.2.104` | `node-a` | `192.0.2.12` | `iscsi_a2` |

Im System Manager unter **Storage VMs > svm_hyperv > Settings > iSCSI** werden nur `192.0.2.14` und `192.0.2.12` angezeigt. Die für `hv-a` vorgesehenen Ziele fehlen dort. Gleichzeitig ist ein TCP-Test auf Port 3260 zu dessen Zieladressen erfolgreich.

**Wichtig:** Target-LIFs sind nicht fest einem Hyper-V-Host zugeordnet. Mehrere berechtigte Initiatoren können dieselben LIFs verwenden. Ob `hv-a` tatsächlich keinen Speicherzugriff hat oder lediglich seine vorgesehenen Pfade fehlen, muss anhand der aktiven Sessions, Verbindungen und LUN-Pfade geprüft werden.

## 2. Warum ein erfolgreicher Porttest nicht ausreicht

```powershell
Test-NetConnection -ComputerName 192.0.2.11 -Port 3260 -InformationLevel Detailed
Test-NetConnection -ComputerName 192.0.2.13 -Port 3260 -InformationLevel Detailed
```

`TcpTestSucceeded : True` bestätigt nur, dass über den von Windows gewählten Netzwerkpfad eine TCP-Verbindung angenommen wird. Das beweist weder die Zugehörigkeit zur richtigen SVM noch einen erfolgreichen iSCSI-Login, ein LUN-Mapping oder funktionierendes MPIO.

Insbesondere `SourceAddress` und `InterfaceAlias` prüfen: Ohne explizite Bindung muss Windows nicht die gewünschte iSCSI-Netzwerkkarte verwenden. Zwei Karten im selben Subnetz machen die Quelladressauswahl besonders wichtig.

Die Fehleranalyse trennt deshalb vier Ebenen:

1. **Netzwerk:** Ist das Ziel über die gewünschte Quelladresse erreichbar?
2. **iSCSI:** Gehört die LIF zur richtigen SVM, und gelingt die Anmeldung am richtigen Target-IQN?
3. **LUN-Zugriff:** Sind Initiator-IQN, igroup und LUN-Mapping korrekt?
4. **Multipathing:** Werden die vorgesehenen Verbindungen als Pfade zu derselben LUN genutzt?

## 3. Zuerst nur lesen: NetApp-Konfiguration prüfen

Die folgenden Befehle auf der **ONTAP-Cluster-CLI** ausführen. Syntax und verfügbare Felder hängen vom ONTAP-Release ab; bei Abweichungen die lokale Hilfe mit `?` verwenden.

### Zieladressen clusterweit einer SVM zuordnen

```text
network interface show -address 192.0.2.11 -instance
network interface show -address 192.0.2.13 -instance
network interface show -vserver svm_hyperv -instance
```

Für jede Zieladresse prüfen:

- Welche SVM besitzt die LIF?
- Stimmen IPspace, Netzmaske, Home-Node und Home-Port mit dem SAN-Netz überein?
- Sind administrativer und operativer Status `up`?
- Ist das Datenprotokoll `iscsi` vorgesehen und die Service Policy für iSCSI geeignet?

Eine Antwort auf Port 3260 kann beispielsweise von einer LIF einer **anderen SVM** stammen. Deren Target und LUN-Zugriff sind unabhängig von `svm_hyperv`. Wenn die CLI die Adresse gar nicht findet, trotz erfolgreichem Porttest auch eine fremde oder doppelt vergebene IP sowie den tatsächlich getesteten Netzwerkpfad prüfen.

### iSCSI-Dienst und freigegebene Schnittstellen prüfen

```text
vserver iscsi show -vserver svm_hyperv
vserver iscsi interface show -vserver svm_hyperv
vserver iscsi interface show -vserver svm_hyperv -enabled false
```

Den **Target-IQN** aus `vserver iscsi show` notieren. Der Dienst muss aktiv sein. Die vorgesehenen LIFs müssen für iSCSI aktiviert und betriebsbereit sein. Die zusätzliche Abfrage mit `-enabled false` ist wichtig, weil die Standardabfrage deaktivierte iSCSI-Schnittstellen ausblenden kann.

### Anmeldungen, Verbindungen und LUN-Freigaben prüfen

```text
vserver iscsi session show -vserver svm_hyperv
vserver iscsi connection show -vserver svm_hyperv
lun igroup show -vserver svm_hyperv -instance
lun mapping show -vserver svm_hyperv
lun show -vserver svm_hyperv
```

Die Initiator-IQNs beider Hyper-V-Hosts müssen über die vorgesehenen igroups Zugriff auf dieselben Cluster-LUNs erhalten. Bei einer gemeinsamen igroup für beide Hosts müssen beide IQNs enthalten sein; bei getrennten igroups müssen die Mappings entsprechend konsistent sein. Für Hyper-V ist der passende Windows-Hosttyp zu verwenden.

Fehlende LUNs trotz erfolgreichem Login sprechen eher für igroup-/Mapping-Probleme als für ein reines TCP-Problem. Bei CHAP außerdem die Authentifizierung beider Seiten prüfen, ohne Kennwörter oder Secrets in Diagnoseausgaben zu veröffentlichen.

## 4. Auf beiden Hyper-V-Hosts den Istzustand erfassen

In einer administrativen PowerShell **lokal auf jedem Host** ausführen:

```powershell
Get-Service -Name MSiSCSI
Get-NetIPAddress -AddressFamily IPv4 |
    Format-Table InterfaceAlias, IPAddress, PrefixLength
Get-InitiatorPort | Format-List NodeAddress, PortAddress
Get-IscsiTargetPortal | Format-List *
Get-IscsiTarget | Format-Table NodeAddress, IsConnected
Get-IscsiSession | Format-List *
Get-IscsiConnection | Format-List *
Get-WindowsFeature -Name Multipath-IO
mpclaim.exe -s -d
Get-Disk | Format-Table Number, FriendlyName, SerialNumber, OperationalStatus, IsOffline
```

Dabei die tatsächlichen Initiator- und Targetadressen der **Verbindungen** mit der Tabelle vergleichen. Ein gespeichertes Discovery-Portal ist noch keine aktive Session. Auch `IsConnected = True` am Target allein bestätigt nicht beide gewünschten Pfade.

`Multipath-IO` muss für mehrere Pfade passend eingerichtet sein; die betroffenen LUNs müssen vom vorgesehenen DSM verwaltet werden. NetApp Windows Host Utilities und die zur Kombination aus Windows, ONTAP und Hardware unterstützte Konfiguration beachten. Eine fehlende MPIO-Konfiguration nicht während laufender Cluster-I/O beiläufig installieren oder umstellen: Dafür können Wartung und Neustart erforderlich sein.

## 5. Korrektur abhängig vom Befund

> Änderungen an produktiven SAN-Pfaden nur mit dokumentiertem Istzustand, freigegebenem Vorgehen und geprüftem verbleibendem Speicherzugriff durchführen. Bestehende Sessions, LIFs und LUN-Mappings nicht zur Fehlersuche löschen. Cluster-LUNs niemals neu initialisieren oder formatieren.
{.is-warning}

### Fall A: Die LIF existiert korrekt, ist aber für iSCSI deaktiviert

Nur wenn die Abfragen die Zugehörigkeit zu `svm_hyperv`, das passende Datenprotokoll und die korrekte Netzkonfiguration bestätigen, gezielt aktivieren:

```text
vserver iscsi interface enable -vserver svm_hyperv -lif iscsi_a1
vserver iscsi interface enable -vserver svm_hyperv -lif iscsi_b1
```

Diese Befehle ersetzen weder eine fehlende LIF noch korrigieren sie eine falsche SVM-Zuordnung. Bei administrativ deaktivierter Netzwerk-LIF zuerst den Grund klären; erst danach gegebenenfalls gezielt mit `network interface modify -vserver svm_hyperv -lif <LIFNAME> -status-admin up` einschalten.

### Fall B: Die benötigten iSCSI-LIFs fehlen tatsächlich

Zuerst Ports, Broadcast Domains und die vorhandene iSCSI-Service-Policy prüfen:

```text
network port show
network port broadcast-domain show
network interface service-policy show -vserver svm_hyperv
```

Nur **nachweislich freie und für das SAN reservierte** IP-Adressen verwenden. Antwortet eine vermeintlich fehlende Adresse bereits auf Port 3260, muss dieser Widerspruch vor einer Neuanlage geklärt sein. Eine belegte IP keinesfalls nochmals konfigurieren.

Beispiel für ONTAP 9.6 und neuer: `<SAN_PORT_NODE_A>`, `<SAN_PORT_NODE_B>` und `<NETMASK>` durch die geprüften Werte ersetzen. Die Policy `default-data-iscsi` muss vorhanden und passend sein. Jede Befehlszeile vollständig in der ONTAP-CLI eingeben:

```text
network interface create -vserver svm_hyperv -lif iscsi_a1 -data-protocol iscsi -service-policy default-data-iscsi -home-node node-a -home-port <SAN_PORT_NODE_A> -address 192.0.2.11 -netmask <NETMASK>
network interface create -vserver svm_hyperv -lif iscsi_b1 -data-protocol iscsi -service-policy default-data-iscsi -home-node node-b -home-port <SAN_PORT_NODE_B> -address 192.0.2.13 -netmask <NETMASK>
```

Anschließend die LIFs und deren iSCSI-Status erneut wie in Abschnitt 3 prüfen. Keine bestehenden SMB-LIFs umwidmen und keine SMB-Anleitung zur LIF-Migration oder zu LACP ungeprüft auf SAN übertragen. SAN-Ausfallsicherheit erfolgt in dieser Konfiguration über die unterstützte MPIO-/ALUA-Konfiguration; LIF-Failover ist plattform- und versionsabhängig.

### Fall C: Die Adressen gehören zu einer anderen SVM oder dienen nicht iSCSI

Die LIFs nicht einfach löschen, verschieben oder deren Protokoll ändern. Zuerst deren Nutzung klären. Entweder freigegebene, freie iSCSI-Adressen für `svm_hyperv` ergänzen oder die bereits vorhandenen iSCSI-LIFs `192.0.2.12` und `192.0.2.14` verwenden, sofern Netzwerkdesign und Erreichbarkeit dies erlauben.

Auch `hv-a` darf diese vorhandenen LIFs verwenden. Dabei müssen Discovery und Verbindungen auf die **bewusst gewählten** Quell-/Zielpaare angepasst werden. Eine exklusive Zuordnung einer Target-IP zu einem Host ist nicht erforderlich.

### Fall D: NetApp ist korrekt, aber Windows nutzt die gewünschten Pfade nicht

Die folgenden Beispiele gelten für die ursprüngliche Zuordnung von `hv-a` aus Abschnitt 1, **nachdem** die Ziel-LIFs geprüft bzw. korrigiert wurden. Nur fehlende Portale/Verbindungen ergänzen, nicht bei jeder Prüfung erneut anlegen.

Voraussetzungen: MPIO/DSM ist bereits korrekt eingerichtet, beide lokalen IP-Adressen sind vorhanden und der Target-IQN wurde mit der richtigen SVM abgeglichen. Die Beispiele enthalten keine CHAP-Parameter; falls CHAP vorgeschrieben ist, die Befehle um die passende Authentifizierung ergänzen, statt CHAP zu deaktivieren.

```powershell
New-IscsiTargetPortal -TargetPortalAddress 192.0.2.11 -InitiatorPortalAddress 192.0.2.101 -ErrorAction Stop
New-IscsiTargetPortal -TargetPortalAddress 192.0.2.13 -InitiatorPortalAddress 192.0.2.102 -ErrorAction Stop
Get-IscsiTarget
```

Danach `<TARGET_IQN_DER_SVM>` durch den tatsächlich geprüften IQN ersetzen und jede noch fehlende Verbindung separat aufbauen:

```powershell
$TargetIqn = '<TARGET_IQN_DER_SVM>'
Connect-IscsiTarget -NodeAddress $TargetIqn -TargetPortalAddress 192.0.2.11 -InitiatorPortalAddress 192.0.2.101 -IsPersistent $true -IsMultipathEnabled $true -ErrorAction Stop
Connect-IscsiTarget -NodeAddress $TargetIqn -TargetPortalAddress 192.0.2.13 -InitiatorPortalAddress 192.0.2.102 -IsPersistent $true -IsMultipathEnabled $true -ErrorAction Stop
```

Für `hv-b` gelten entsprechend die Paare `192.0.2.103 -> 192.0.2.14` und `192.0.2.104 -> 192.0.2.12`. Funktionierende Verbindungen dieses Hosts bleiben unverändert.

`-IsPersistent $true` speichert die Anmeldung für den Wiederaufbau. `-IsMultipathEnabled $true` ersetzt weder die Installation noch die korrekte Einrichtung von MPIO/DSM.

## 6. Erfolgskontrolle und Rücknahme

Nach jeder Änderung die lesenden Abfragen aus Abschnitt 3 und 4 wiederholen:

- Alle vorgesehenen Target-LIFs gehören zur richtigen SVM und sind für iSCSI aktiviert sowie `up/up`.
- Beide Hosts melden sich mit dem erwarteten Initiator-IQN am Target-IQN dieser SVM an.
- Die aktiven Verbindungen zeigen die geplanten Quell-/Zielpaare.
- Beide Hosts sehen dieselben vorgesehenen Cluster-LUNs mit konsistenten LUN-IDs und Datenträgeridentitäten.
- MPIO zeigt die erwarteten Pfade **je LUN**, nicht mehrere unabhängige Datenträger für dieselbe LUN. ALUA-Pfade müssen nicht alle optimiert sein; Anzahl und Zustand hängen unter anderem von Plattform und Selective LUN Map ab.
- Bestehende Cluster-Datenträger/CSVs und VMs bleiben fehlerfrei erreichbar.

Ein gezielter Pfadausfalltest und ein Neustarttest für persistente Verbindungen gehören in ein abgestimmtes Wartungsfenster. Jeweils nur einen Pfad testen und vorher die verbleibenden Pfade nachweisen; keine pauschalen Trenn- oder Neustartbefehle auf dem produktiven Cluster ausführen.

Bei Problemen nur die eigene, dokumentierte Änderung zurücknehmen. Eine neu ergänzte Session oder LIF erst entfernen bzw. deaktivieren, nachdem ihre Nutzung geprüft und ein funktionierender alternativer Pfad bestätigt wurde. Bestehende LUN-Mappings bleiben erhalten.

**Fazit:** Die fehlenden IP-Adressen in der iSCSI-Ansicht sind ein wichtiger Hinweis auf fehlende oder falsch zugeordnete Target-LIFs. Sie beweisen aber ebenso wenig wie ein erfolgreicher Porttest den tatsächlichen Speicherzugriff eines Hosts. Entscheidend sind SVM-Zuordnung, iSCSI-Login, LUN-Freigabe und nutzbare MPIO-Pfade.

## Quellen

- [NetApp: SVM für iSCSI konfigurieren](https://docs.netapp.com/us-en/ontap/san-admin/configure-svm-iscsi-task.html)
- [NetApp: iSCSI-Schnittstellen anzeigen (ONTAP 9.9.1)](https://docs.netapp.com/us-en/ontap-cli-991/vserver-iscsi-interface-show.html)
- [NetApp: iSCSI-Schnittstelle aktivieren (ONTAP 9.9.1)](https://docs.netapp.com/us-en/ontap-cli-991/vserver-iscsi-interface-enable.html)
- [Microsoft: New-IscsiTargetPortal](https://learn.microsoft.com/en-us/powershell/module/iscsi/new-iscsitargetportal)
- [Microsoft: Connect-IscsiTarget](https://learn.microsoft.com/en-us/powershell/module/iscsi/connect-iscsitarget)

# Nach der Migration: Alte NetApp-Nodes zurücksetzen und Initialisierung prüfen

## 1. Ausgangslage und bisheriger Ablauf

Diese Anleitung führt die bereits ausgeführten Schritte und die anschließende Kontrolle zusammen. Die Namen `alt-node-a` und `alt-node-b` sind anonymisierte Beispiele für das alte HA-Paar.

| Phase | Stand im beschriebenen Szenario |
|---|---|
| Migration auf das verbleibende/neue System | Vorangegangener Arbeitsschritt; Funktionskontrolle und Datensicherung vor dem Reset erforderlich |
| Alte Nodes aus dem ONTAP-Cluster entfernen | Beide alten Nodes wurden bereits entfernt |
| Initialisierung starten | Im Boot-Menü wurde `Clean configuration and initialize all disks.` gewählt und anschließend gewartet |
| Ergebnis prüfen | Für jeden alten Node separat nachweisen; eine erfolgreiche Initialisierung beider Nodes ist noch nicht bestätigt |

Mit „Cluster“ ist hier der **ONTAP-Storage-Cluster** gemeint, nicht der Hyper-V-Failovercluster. Diese Anleitung beschreibt nicht erneut das Entfernen der Nodes.

## 2. Sicherheitsgrenze: Nur das ausgemusterte System bearbeiten

> Die Boot-Menü-Option löscht Daten und setzt die Node-Konfiguration zurück. Nur auf den eindeutig identifizierten, aus dem Cluster entfernten alten Controllern verwenden. Keine produktiven oder weiterverwendeten Shelfs/Disks einbeziehen. Die Initialisierung niemals allein zur Kontrolle erneut starten.
{.is-danger}

Vor einem solchen Reset müssen Migration, Backups und der Zugriff auf die neuen Speicherpfade geprüft sein. Controller-Seriennummern/System-IDs sowie die tatsächlich zugehörigen Shelfs und Disks dokumentieren. Eine Migration oder das Entfernen eines Nodes beweist nicht automatisch, dass jedes angeschlossene Laufwerk entbehrlich ist.

**Besonderheiten vor einer Initialisierung:**

- **ADP/partitionierte Disks:** Option 4 ist kein universeller Ersatz für das plattformgerechte ADP-Verfahren. NetApp nennt für Root-Data-partitionierte Disks eine vorherige Aufhebung der Partitionierung und verweist auf Boot-Option 9. Nicht nachträglich ungeprüft `9a`, `9b` oder `9c` ausführen; diese Optionen verändern bzw. löschen ebenfalls Daten.
- **Verschlüsselte SAS-/NVMe-Laufwerke (SED/NSE/FIPS):** NetApp verlangt vor Boot-Option 4 oder 9 das passende Verfahren zum Zurücksetzen in den ungeschützten Modus. Wurde dies möglicherweise übersprungen, Schlüssel und Unterlagen aufbewahren und das weitere Vorgehen mit NetApp klären, statt weitere Reset-Versuche zu starten.
- **Shared Disks und HA-Paar:** Sichtbarkeit einer Disk an beiden Controllern bedeutet nicht, dass sie von beiden initialisiert wurde. Ownership und gegebenenfalls Partitions-Ownership sind maßgeblich.

Diese Punkte dienen auch zur nachträglichen Einordnung des bereits gestarteten Vorgangs, nicht als Aufforderung, ihn nochmals auszuführen.

## 3. Bereits ausgeführter Schritt: Boot-Menü-Option 4

Über die Konsole des jeweiligen alten Controllers wurde im ONTAP-Boot-Menü folgende Option gewählt:

```text
(4) Clean configuration and initialize all disks.
```

Die Auswahl setzt die Node-Konfiguration zurück und initialisiert die Disks des Nodes einschließlich der Anlage eines neuen Root-Volumes. Sie ist **pro Node** zu betrachten, nicht als einmaliger Reset des gesamten HA-Paars. Wenn die Auswahl bisher nur auf einem Controller erfolgte, ist der zweite damit nicht automatisch erledigt; dessen Zustand und die Voraussetzungen zuerst separat prüfen.

Den Vorgang nicht durch Ausschalten oder erzwungene Neustarts unterbrechen. Laufzeit und Konsolenausgabe hängen von ONTAP-Version, Plattform, Disk-Typ und Zeroing-Verfahren ab. Neu installierte bzw. mit ONTAP 9.4 oder neuer reinitialisierte Systeme können Fast Zeroing nutzen. Eine kurze Laufzeit ist deshalb allein kein Fehler; langes Warten allein ist umgekehrt kein Erfolgsnachweis.

## 4. Jetzt prüfen: Beide Controller-Konsolen einzeln kontrollieren

Serielle Konsole oder die **Systemkonsole über SP/BMC** für `alt-node-a` und `alt-node-b` öffnen. Ein erreichbarer SP/BMC-Login allein sagt nichts über den Abschluss von ONTAP aus.

Für **jeden Controller**:

1. Identität anhand der zuvor dokumentierten Seriennummer/System-ID prüfen. Der alte Node-Name kann nach dem Reset fehlen.
2. Konsolenverlauf sichern: Start der Initialisierung, Fortschritt, eventuelle Fehler und anschließenden Bootvorgang. Bei vorhandener Konsolenprotokollierung den vollständigen Ablauf nutzen.
3. Aktuellen Zustand mit der folgenden Tabelle vergleichen.

| Konsolenzustand | Bewertung und nächster Schritt |
|---|---|
| Neueinrichtung, beispielsweise `Welcome to the cluster setup wizard` | Der Node ist bis zur Ersteinrichtung gebootet. Zusammen mit einem fehlerfreien Initialisierungsverlauf ist dies ein starkes Indiz für einen erfolgreichen Node-/Root-Reset, aber kein Löschbeleg für alle Disks des HA-Paars. |
| Initialisierung, Zeroing oder Root-Erstellung läuft noch | Noch nicht abgeschlossen. Weiter beobachten, nicht ausschalten. Bei ausbleibendem Fortschritt Meldungen und Zeitverlauf sichern und plattformspezifisch prüfen. |
| `LOADER>` oder erneut das Boot-Menü | Kein Erfolgsnachweis. Vorherige Meldungen prüfen. Nur wenn sicher keine Initialisierung mehr läuft und keine ungeklärten Fehler vorliegen, den normalen Start über `boot_ontap` am LOADER bzw. `1` im Boot-Menü versuchen; nicht erneut Option 4 wählen. |
| Panic, Boot-Schleife, Disk-/RAID-Fehler, fehlendes Root-Volume | Nicht als erfolgreich abschließen. Exakte Meldungen sichern und Ursache mit passender NetApp-Dokumentation bzw. Support klären. |
| Alte Anmeldung oder alte Cluster-Konfiguration erscheint wieder | Nicht als erfolgreichen Reset werten. Controller-Identität, Bootverlauf und tatsächlich ausgeführte Option prüfen. |

Beispiel einer möglichen Ausgabe nach erfolgreichem Booten zur Neueinrichtung; Wortlaut und Folgeschritte sind versionsabhängig:

```text
Welcome to the cluster setup wizard...
```

**Nicht nur für die Kontrolle einen neuen Cluster anlegen und die alten Nodes keinesfalls wieder dem produktiven Cluster hinzufügen.** Soll das System zurückgesetzt bleiben, den Wizard nicht weiter konfigurieren. Ein einzelner Screenshot des Wizards ohne Vorgeschichte bestätigt weder, dass Option 4 tatsächlich ausgeführt wurde, noch dass alle vorgesehenen Disks erfasst wurden.

Fehlt der Konsolenverlauf, lässt sich der genaue historische Ablauf nicht allein aus dem aktuellen Wizard rekonstruieren. Den vorhandenen Zustand und die fehlende Nachweislage dokumentieren, statt durch eine erneute Initialisierung vermeintlich Gewissheit zu schaffen.

## 5. Zusätzliche Disk-Prüfung bei geplanter Wiederinbetriebnahme

Die folgenden **lesenden ONTAP-Cluster-CLI-Befehle** erst verwenden, wenn das alte System im Rahmen einer ohnehin geplanten Wiederinbetriebnahme neu eingerichtet und die CLI verfügbar ist. Sie funktionieren nicht am `LOADER>`, im SP/BMC-Prompt oder direkt im noch nicht abgeschlossenen Setup-Wizard.

```text
system node show
storage disk show
storage disk show -ownership
storage disk show -partition-ownership
storage disk show -longop
storage disk show -errors
storage aggregate show
volume show
```

Die Ausgabe mit dem vor dem Reset erfassten Hardware-Inventar abgleichen:

- Sind **alle vorgesehenen Disks und Shelfs** sichtbar? Anzahl, Seriennummern und Zuordnung kontrollieren; nur sichtbare Disks können beurteilt werden.
- Passen Disk- und gegebenenfalls Partitions-Ownership zu den neu eingerichteten Nodes? `shared` kann bei ADP normal sein und ist allein kein Fehler.
- Sind die erwarteten neuen Root-Aggregate/-Volumes vorhanden und online? Root-Daten und Ownership sind nach einer Initialisierung normal; „alle Disks unassigned“ ist kein Erfolgskriterium.
- Gibt es unerwartete alte Datenaggregate oder Volumes? Falls ja, den Umfang des Resets klären, nicht einfach weitere Disks löschen.
- Zeigt `storage disk show -longop` noch laufende Zeroing-/Kopier-/Rekonstruktionsvorgänge? Dann ist diese Arbeit noch nicht abgeschlossen. Leere oder nicht anwendbare Prozentfelder sind kein pauschaler Nachweis für vollständig überschriebene Disks.
- Gibt es Disk-Fehler oder fehlende Laufwerke? Diese getrennt bearbeiten; ein erfolgreich gebooteter Node bestätigt nicht den Zustand jeder Disk.

Die Abfragen bilden den **aktuellen Zustand** ab. Sie sind kein nachträgliches vollständiges Protokoll von Option 4 und kein Sanitization-Nachweis.

## 6. Abschlussprotokoll für beide Nodes

Diese Prüfliste pro Controller ausfüllen. „Unbekannt“ ist zu dokumentieren, wenn Nachweise fehlen.

| Prüfkriterium | `alt-node-a` | `alt-node-b` |
|---|---|---|
| Richtiger Controller über Seriennummer/System-ID identifiziert | offen | offen |
| Aus Cluster entfernt; keine produktive Nutzung der betroffenen Disks | offen | offen |
| Ausführung von Option 4 für diesen Node dokumentiert | offen | offen |
| Initialisierung ohne ungeklärte Fehler beendet | offen | offen |
| Normaler Boot bis zur Neueinrichtung dokumentiert | offen | offen |
| Vorgesehene Disks einschließlich ADP-/Verschlüsselungsbesonderheiten erfasst | offen | offen |
| Bei Wiederinbetriebnahme: Disk-Inventar und neuer Root-Zustand geprüft | offen/nicht zutreffend | offen/nicht zutreffend |

**Bewertung:** Erst mit getrennten Nachweisen für beide Controller ist der Node-Reset beider Seiten bestätigt. Für die Aussage „alle vorgesehenen Festplatten wurden erfasst“ ist zusätzlich der vollständige Disk-/Partitionsumfang abzugleichen. Ohne Konsolenausgaben und Inventar lässt sich der Erfolg im konkreten System nicht aus der Wartezeit ableiten.

## 7. Zurückgesetzt ist nicht sicher gelöscht

> `Clean configuration and initialize all disks.` und ein Zeroing-Status sind kein Nachweis einer sicheren, nicht wiederherstellbaren Datenlöschung. Für Verkauf, Rückgabe oder Entsorgung ein für Plattform und Laufwerkstyp unterstütztes Sanitization-/Secure-Erase- bzw. kryptografisches Löschverfahren mit eigenem Abschlussnachweis planen.
{.is-warning}

Ein erfolgreicher Reset macht das System neu einrichtbar. Eine sichere Löschung ist ein **separates Ziel**; defekte, fehlende oder nicht erfasste Laufwerke müssen ebenfalls nach der geltenden Löschrichtlinie behandelt werden. Deshalb enthält diese Kontrolle bewusst keine pauschalen zusätzlichen Löschbefehle.

## Quellen zum Reset und zur Kontrolle

- [NetApp: Node über das Boot-Menü verwalten, einschließlich Optionen 4 und 9](https://docs.netapp.com/us-en/ontap/system-admin/manage-node-boot-menu-task.html)
- [NetApp: Cluster erstellen und Nodes hinzufügen – Setup-Wizard](https://docs.netapp.com/us-en/ontap/software_setup/setup-cluster.html)
- [NetApp: Disk-Inventar, Ownership, Long Operations und Fehler anzeigen (ONTAP 9.9.1)](https://docs.netapp.com/us-en/ontap-cli-991/storage-disk-show.html)
- [NetApp: Fast Zeroing](https://docs.netapp.com/us-en/ontap/disks-aggregates/fast-zeroing-drives-concept.html)
- [NetApp: FIPS-/SED-Laufwerke vor der Initialisierung in den ungeschützten Modus zurücksetzen](https://docs.netapp.com/us-en/ontap/encryption-at-rest/return-seds-unprotected-mode-task.html)
- [NetApp: Disk Sanitization](https://docs.netapp.com/us-en/ontap/disks-aggregates/sanitization-overview-concept.html)