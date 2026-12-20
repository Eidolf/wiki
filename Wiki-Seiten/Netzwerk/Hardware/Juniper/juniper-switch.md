---
title: Juniper-Switch
description: Erstzugriff, DHCP/ZTP, Passwortwiederherstellung, VLANs, LAGs und CLI-Upgrade bei Juniper-Switches mit Junos OS
published: true
date: 2026-12-13T12:35:49.661Z
tags: juniper, switch, junos, ex3400
editor: markdown
dateCreated: 2026-12-11T19:23:48.942Z
---

# Juniper-Switch

Diese Seite beschreibt den Erstzugriff, die Passwortwiederherstellung, VLANs und Link Aggregation sowie ein Software-Upgrade per CLI auf einem Juniper-EX-Switch mit Junos OS. Einzelheiten zum Bootmenü und zu den Schnittstellen können je nach Modell und Junos-Version abweichen; Besonderheiten des EX3400 sind entsprechend gekennzeichnet.

> Nur an Geräten durchführen, für die eine Berechtigung vorliegt. Der Neustart unterbricht den Netzwerkverkehr. Bei einem Virtual Chassis oder einem produktiven Switch vorher Auswirkungen und Wartungsfenster prüfen.
{.is-warning}

# Kurzübersicht: Wichtige Junos-CLI-Befehle

Eine kompakte Zusammenfassung der wichtigsten Modi, Befehle und des Speicherns der Konfiguration – die jeweiligen Details stehen in den nachfolgenden Abschnitten.

## CLI-Modi und Wechsel

| Prompt | Modus | Zweck | Wechsel / Verlassen |
| --- | --- | --- | --- |
| `%` | FreeBSD-Shell (Root-Shell) | Systemebene (z. B. nach Login als `root`) | Mit `cli` in den Operational Mode (`>`) wechseln |
| `>` | Operational Mode (Anzeigemodus) | Status prüfen, Diagnose, Neustart, Upgrade | Mit `configure` (oder `edit`) in `#`; mit `start shell` in `%` |
| `#` | Configuration Mode (Konfigurationsmodus) | Konfiguration ändern (`set` / `delete`) | Mit `exit` zurück (ggf. mehrfach bis `>`); mit `top` ganz nach oben |

**Nützliche Kürzel im Konfigurationsmodus (`#`):**
- `up` – eine Konfigurationsebene nach oben
- `top` – direkt zur obersten Konfigurationsebene
- `run <befehl>` – einen Operational-Befehl ausführen, ohne `#` zu verlassen (z. B. `run show interfaces terse`)

## Konfiguration aktivieren und dauerhaft speichern

Anders als z. B. bei Cisco IOS (`write memory` / `copy run start`) trennt Junos OS zwischen **Candidate Configuration** (Entwurf) und **Active Configuration**. Mit einem **`commit`** wird die Änderung **sofort aktiv und automatisch dauerhaft gespeichert** – sie bleibt beim nächsten Neustart erhalten.

| Befehl (im Modus `#`) | Wirkung |
| --- | --- |
| `show \| compare` | Zeigt ungespeicherte Änderungen im Vergleich zur aktiven Konfiguration |
| `commit check` | Prüft Syntax und Logik, ohne Änderungen zu aktivieren |
| `commit` | **Aktiviert und speichert** die Konfiguration dauerhaft (übersteht Neustarts) |
| `commit and-quit` | Wie `commit`, wechselt danach direkt zurück zu `>` |
| `commit confirmed 5` | Test-Aktivierung für 5 Minuten (automatischer Rollback ohne zweites `commit`) |
| `rollback 0` | Verwirft alle noch nicht committeten Änderungen |
| `rollback 1` | Lädt die vorherige aktive Konfiguration (anschließend `commit` nötig) |
| `delete <pfad>` | Entfernt einen Konfigurationszweig aus dem Entwurf |

> Ohne `commit` gehen Änderungen bei `exit` oder einem Neustart verloren. Erst nach der Meldung `commit complete` ist die Konfiguration aktiv und persistent gespeichert.
{.is-info}

## Wichtige Befehle im Operational Mode (`>`)

| Befehl | Zweck |
| --- | --- |
| `show version` | Modell, Seriennummer und Junos-OS-Version anzeigen |
| `show configuration` | Aktive Konfiguration anzeigen (`\| display set` zeigt die zugehörigen `set`-Befehle) |
| `show interfaces terse` | Kurzübersicht aller Ports, Link-Status und IP-Adressen |
| `show vlans` | VLANs und zugeordnete Schnittstellen prüfen |
| `show log messages` | Systemmeldungen und Fehlerprotokoll anzeigen |
| `request system reboot` | Switch kontrolliert neu starten |

# Konsole verbinden

Beim **EX3400** befinden sich der RJ-45-Konsolenanschluss und der separate Ethernet-Managementanschluss auf der Rückseite. Nicht verwechseln: Der Konsolenanschluss ist seriell und wird nicht mit einer normalen Netzwerkkarte verbunden.

1. Den Rechner mit einem passenden RJ-45-Konsolenkabel bzw. Rollover-Kabel und gegebenenfalls einem USB-Seriell-Adapter mit dem Konsolenanschluss verbinden.
2. Im Terminalprogramm, zum Beispiel PuTTY, den passenden COM-Port bzw. das serielle Gerät auswählen.
3. Die Verbindung mit **9600 Baud, 8 Datenbits, keiner Parität, 1 Stoppbit und keiner Flusskontrolle** öffnen.
4. Enter drücken. Sollte keine Ausgabe erscheinen, Kabel, Adaptertreiber und Einstellungen prüfen.

Der EX3400 hat zusätzlich vorne eine Mini-USB-B-Konsole. Laut Hersteller ist standardmäßig die RJ-45-Konsole aktiv; die Mini-USB-Konsole muss gegebenenfalls erst aktiviert werden. Für die Wiederherstellung daher vorzugsweise RJ-45 verwenden.

# Root-Passwort über die Konsole zurücksetzen

Dies ist eine **Passwortwiederherstellung**, kein Zurücksetzen auf Werkseinstellungen. Die vorhandene Konfiguration soll erhalten bleiben; sie kann jedoch weiterhin unbekannte Benutzer, Dienste und Netzwerkeinstellungen enthalten.

> Den Factory-Reset-Knopf nicht für diese Anleitung verwenden. Falls die Konsole als `insecure` konfiguriert oder der Bootloader gesperrt wurde, kann die Wiederherstellung blockiert sein. Dann zunächst die Herstellerdokumentation und die Auswirkungen einer möglichen Neuinstallation oder eines Werksresets prüfen.
{.is-warning}

Konsolenverbindung vor dem Einschalten öffnen. Den Switch neu starten bzw. bei ausgeschaltetem Gerät einschalten. Welche Variante zutrifft, ist am Boot-Hinweis und am angezeigten Menü zu erkennen.

## Variante mit Junos Main Menu

Diese Variante beschreibt Juniper für Junos mit aktualisiertem FreeBSD. Für den EX3400 ist diese Kernel-Variante laut Feature Explorer bereits ab Junos **15.1X53-D50** aufgeführt. Das ist keine allgemeine Grenze zwischen alten und neuen Bootmenüs: Modell und tatsächlich angezeigte Bootmeldungen sind entscheidend.

1. Wenn beim Start `Autoboot ... (press Ctrl-C to interrupt)` erscheint, **Strg+C** drücken. Das Junos Main Menu erscheint.
2. Im Hauptmenü **5** oder **M** für `[M]ore options` wählen.
3. Im folgenden Menü **2** oder **C** für `Recovery mode - [C]LI` wählen.

> Nicht `Recover [J]unos volume` auswählen: Das ist eine andere Wiederherstellungsfunktion und nicht der Passwort-Reset.
    {.is-warning}

4. Falls zum sofortigen Booten aufgefordert wird, **Enter** drücken. Warten, bis die Junos-CLI mit einem `>`-Prompt erscheint. Anschließend unter **Passwort setzen** fortfahren.

## Variante mit loader-Prompt

Juniper beschreibt für Switches auch einen anderen Ablauf mit `loader>`-Prompt:

1. Wenn der Boot-Hinweis zum Unterbrechen mit der **Leertaste** auffordert, diese drücken.
2. Am `loader>`-Prompt den Einzelbenutzermodus starten:

    ```
    boot -s
    ```

3. Bei der Abfrage nach dem Pfad zur Shell oder `recovery` Folgendes eingeben:

    ```
    recovery
    ```

    Warten, bis die Junos-CLI mit einem `>`-Prompt erscheint. Anschließend unter **Passwort setzen** fortfahren.

## Passwort setzen

1. In der Recovery-CLI in den Konfigurationsmodus wechseln und ein neues Root-Passwort setzen:

    ```
    configure
    set system root-authentication plain-text-password
    ```

    Das Passwort zweimal auf Aufforderung eingeben; es wird bei der Eingabe nicht angezeigt.
2. Die Änderung übernehmen:

    ```
    commit
    ```

    `commit complete` abwarten. Bei einem Fehler die Meldung prüfen und nicht davon ausgehen, dass das Passwort gespeichert wurde.
3. Bei der **loader-Variante** den Recovery-Modus mit zweimal `exit` verlassen und die Neustartfrage mit `y` bestätigen. Bei der **Main-Menu-Variante** mit `exit` zum `>`-Prompt zurückkehren und mit `request system reboot` normal neu starten; eine Rückfrage bestätigen.
4. Nach dem Neustart an der Konsole mit `root` und dem neuen Passwort anmelden. Bei einem Shell-Prompt `%` mit `cli` zur Junos-CLI wechseln.

# Managementzugang einrichten

Zunächst die Konsole verbunden lassen. Für die erste Einrichtung empfiehlt sich ein isoliertes Managementnetz oder eine direkte Verbindung zum PC. Keine unbekannte bestehende Konfiguration ungeprüft in ein produktives Netz einbinden.

## Vorhandene Konfiguration prüfen

In der Junos-CLI (`>`-Prompt):

```
show version
show interfaces terse | match "me0|vme"
show configuration interfaces me0 | display set
show configuration interfaces vme | display set
show configuration system services | display set
```

Beim EX3400 wird der rückseitige Managementport für Out-of-Band-Management genutzt. Das Managementinterface und eine eventuell bereits konfigurierte Adresse oder DHCP-Konfiguration prüfen. In der dokumentierten EX3400-Werkskonfiguration wird unter anderem `vme` mit DHCP verwendet; Konfiguration und Verhalten können je nach Version und Virtual-Chassis-Status abweichen.

Zusätzlich kann ein DHCP-Client auf dem VLAN-Interface `irb.0` aktiv sein. Eine statische Managementadresse schaltet diesen nicht automatisch ab. Unerwartete weitere DHCP-Adressen oder Anfragen deshalb anhand des Abschnitts **Zusätzliche DHCP-Adressen und ZTP** untersuchen.

## DHCP-Reservierung oder statische Adresse

* **Statisch:** Adresse und Netzmaske werden am Switch eingetragen. Der Zugang benötigt für die Adressvergabe keinen DHCP-Server. Bei Änderungen des Managementnetzes müssen die Einstellungen am Switch angepasst werden; die Adresse im Adressplan dokumentieren und aus dem DHCP-Pool ausschließen.
* **DHCP mit Reservierung:** Der DHCP-Server weist dem Switch anhand seiner Kennung dauerhaft dieselbe Adresse zu. Adressvergabe und Netzparameter lassen sich zentral verwalten; die Erreichbarkeit hängt jedoch unter anderem von der Verfügbarkeit und korrekten Konfiguration des DHCP-Dienstes und Managementnetzes ab. Die Kennung und Reservierung dokumentieren.

Für einen selten geänderten Managementzugang, insbesondere bei direkter PC-Verbindung oder für die Fehlersuche, ist eine **statische Adresse** eine einfache Wahl. DHCP mit Reservierung ist sinnvoll, wenn das Managementnetz und der DHCP-Dienst zuverlässig betrieben und zentral verwaltet werden. In beiden Fällen die Konsole als Rückfallmöglichkeit behalten. Das folgende Beispiel verwendet eine statische Adresse.

## Beispiel: Statische Managementadresse und SSH

Das folgende Beispiel ist für einen **einzelnen EX3400** gedacht, bei dem `vme` für den Managementport verwendet wird und noch keine widersprüchliche Adress- oder DHCP-Konfiguration vorhanden ist. Bei bestehender Konfiguration zunächst deren Bedeutung klären; nicht blind löschen oder überschreiben.

Beispiel: Switch `192.168.10.2/24`, direkt angeschlossener PC `192.168.10.10/24`. Beide Adressen müssen im verwendeten Netz frei sein. Für diese direkte Verbindung ist kein Gateway nötig.

```
configure exclusive
set interfaces vme unit 0 family inet address 192.168.10.2/24
set system services ssh
set system login user switchadmin class super-user
set system login user switchadmin authentication plain-text-password
```

Für `switchadmin` ein eigenes starkes Passwort zweimal eingeben. Danach vor dem Übernehmen die Änderungen kontrollieren:

```
show | compare
commit check
commit
exit
```

Bei Fehlern nicht fortfahren, sondern die angezeigte Ursache prüfen. Die Konsole offen halten, den PC mit dem **Managementport** verbinden und vom PC aus testen:

```
ping 192.168.10.2
ssh switchadmin@192.168.10.2
```

Beim ersten SSH-Zugriff den angezeigten Hostschlüssel über die Konsole überprüfen, bevor er akzeptiert wird. Für Zugriffe aus anderen Netzen ist zusätzlich eine passende Routing-Konfiguration erforderlich; dabei bestehende Routen und Management-Trennung beachten.

## Passwort eines lokalen Benutzers ändern

Mit einem berechtigten Administratorkonto an der Konsole oder per SSH anmelden. Für den oben angelegten Benutzer `switchadmin` in der Junos-CLI (`>`-Prompt) den Konfigurationsmodus öffnen:

```
configure exclusive
```

Wenn die Sitzung bereits im Konfigurationsmodus (`[edit]` und `#`) ist, entfällt dieser Schritt. Das Passwort setzen:

```
set system login user switchadmin authentication plain-text-password
```

Das neue Passwort auf Aufforderung zweimal eingeben. Anschließend die Änderungen prüfen und übernehmen:

```
show | compare
commit check
commit
exit
```

Der `commit` übernimmt alle ausstehenden Änderungen, nicht nur das Passwort. Das neue Passwort in einer zweiten Sitzung testen und die bestehende Verbindung oder Konsole bis dahin geöffnet lassen. Für einen anderen lokalen Benutzer den Namen entsprechend ersetzen.

### Konfigurationsdatenbank gesperrt

Meldet `configure exclusive`, dass eine andere Sitzung die Konfiguration gesperrt hat, bleibt die aktuelle Sitzung im Betriebsmodus (`>`). Dort funktioniert `set` nicht.

Wenn die sperrende Sitzung die eigene Administratorsitzung ist, kann die Passwortänderung direkt dort im bereits geöffneten Konfigurationsmodus durchgeführt werden. Vor `commit` alle ausstehenden Änderungen prüfen: Sie werden gemeinsam übernommen.

Alternativ die ausstehenden Änderungen in der sperrenden Sitzung zunächst prüfen und klären. Erst wenn keine Änderungen versehentlich verloren gehen, dort mit `exit` den Konfigurationsmodus verlassen und anschließend in der anderen Sitzung `configure exclusive` erneut ausführen. Die Sitzung eines anderen Administrators nicht ohne Absprache beenden.

## Doppelte Adresse oder DHCP-Konflikt

Eine ohne Präfix eingegebene IPv4-Adresse kann als `/32` erscheinen. Wird dieselbe Adresse danach mit `/24` gesetzt, ersetzt das den `/32`-Eintrag nicht automatisch. Beide Einträge können dann in der noch nicht übernommenen Konfiguration stehen.

Im Konfigurationsmodus (`[edit]`) zunächst nur die betreffende Schnittstelle prüfen:

```
show interfaces vme unit 0 family inet | display inheritance
```

Wird dort zusätzlich zur gewünschten `/24`-Adresse ein unbeabsichtigter `/32`-Eintrag angezeigt, kann dieser gezielt entfernt werden. Die Adresse im folgenden Beispiel durch die tatsächlich falsch eingetragene Adresse ersetzen:

```
delete interfaces vme unit 0 family inet address 192.168.10.2/32
```

Bei einem Wechsel von DHCP auf eine statische Adresse die vorhandene `dhcp`-Konfiguration am selben Interface prüfen. Wenn sie direkt unter `interfaces vme unit 0 family inet` steht und DHCP dort nicht mehr benötigt wird, nur diesen Eintrag entfernen:

```
delete interfaces vme unit 0 family inet dhcp
```

`show | compare` zeigt nur Änderungen gegenüber der aktiven Konfiguration; ein unveränderter DHCP-Eintrag erscheint dort nicht. Falls DHCP aus einer Konfigurationsgruppe geerbt wird oder an anderer Stelle steht, dessen Herkunft und Auswirkungen zunächst prüfen und nicht blind Konfigurationsgruppen löschen.

Danach mit `show | compare` und `commit check` erneut prüfen. Erst bei erfolgreicher Prüfung und nachdem alle angezeigten Änderungen verstanden wurden, mit `commit` übernehmen. Die Konsole bis zum erfolgreichen Zugriff verbunden lassen.

## Zusätzliche DHCP-Adressen und ZTP

### Warum der Switch trotz Managementanschluss DHCP verwendet

Eine DHCP-Lease-Liste allein beweist nicht, dass jeder physische Switchport eine eigene IP-Adresse besitzt. Zunächst unterscheiden:

* **Layer-2-Ports:** Ein Port mit `family ethernet-switching` leitet VLAN-Verkehr weiter und benötigt dafür keine eigene IP-Adresse. DHCP-Anfragen angeschlossener PCs, VMs oder anderer Geräte können über diesen Port zum DHCP-Server gelangen; deren Leases gehören nicht dem Switch.
* **Geroutete physische Ports:** Ist dagegen beispielsweise unter `ge-0/0/0 unit 0 family inet` ein DHCP-Client konfiguriert, kann dieses Interface tatsächlich eine eigene Adresse erhalten. Deshalb die aktuelle Interface-Konfiguration prüfen und nicht von einer allgemeinen Aussage über alle EX-Ports ausgehen.
* **VLAN-Interface:** `irb.0` ist ein logisches Layer-3-Interface. In der dokumentierten EX3400-Werkskonfiguration ist VLAN 1 (`default`) mit `irb.0` verbunden und dort `family inet dhcp` konfiguriert. Damit kann der Switch zusätzlich über das normale LAN eine Adresse beziehen. Die Adresse gehört zu `irb.0`, nicht einzeln zu jeder Buchse im VLAN. Bei älteren Plattformen kann das entsprechende Interface `vlan.0` heißen.
* **Managementinterface:** In derselben Werkskonfiguration besitzt auch `vme.0` einen DHCP-Client. `me0` beziehungsweise `vme` und das VLAN-Interface sind getrennt zu betrachten. Eine statische Adresse auf einem Interface entfernt keinen DHCP-Client auf einem anderen.
* **Zero Touch Provisioning (ZTP):** `chassis auto-image-upgrade` aktiviert den automatischen Softwarebezug über DHCP. Das ist eine zusätzliche Funktion, nicht bloß die Vergabe einer Managementadresse. ZTP und die gewöhnlichen Interface-DHCP-Clients getrennt prüfen; das Abschalten von ZTP entfernt nicht automatisch alle DHCP-Clients.

Ob ZTP aktiv ist, ergibt sich aus der tatsächlichen Konfiguration, nicht allein aus dem Modell oder einer Vermutung über den Auslieferungszustand. Juniper dokumentiert unterschiedliche Ergebnisse je nach Methode der Rückkehr zur Werkskonfiguration. Für diese Diagnose keinen Werksreset durchführen.

### 1. Aktuelle Adressen, DHCP-Clients und ZTP prüfen

Im **Betriebsmodus (`>`)**:

```
show interfaces terse | no-more
show configuration interfaces | display inheritance | no-more
show configuration vlans | display inheritance | no-more
show configuration chassis | display inheritance | no-more
show configuration | display set | match "dhcp|dhcp-client|auto-image-upgrade|l3-interface"
show route 0.0.0.0/0
show log messages | match "DHCP|dhcp|ZTP|ztp|AUTO_IMAGE|auto-image" | last 30
```

Die vollständige Interface-Konfiguration mit dem Kurzfilter vergleichen: Der Filter zeigt nur passende Zeilen und ist keine vollständige Diagnose. Insbesondere geerbte Einstellungen aus `apply-groups` oder Interface-Ranges anhand von `display inheritance` verfolgen. Auch prüfen, ob ein Client deaktiviert ist oder zu einer anderen Routing-Instanz gehört.

Für jede unerwartete Adresse festhalten:

* Auf welchem logischen Interface zeigt `show interfaces terse` die Adresse tatsächlich an?
* Ist dort ein DHCP-Client oder eine statische Adresse konfiguriert?
* Zu welchem VLAN gehört ein `irb`-/`vlan`-Interface über `l3-interface`?
* Stimmen MAC-Adresse beziehungsweise Client-Kennung und Zeitstempel der DHCP-Lease mit dem Switch überein, oder gehört der Eintrag zu einem angeschlossenen Gerät beziehungsweise einer alten Lease?

Bei Bedarf die MAC-Adresse einer konkreten Schnittstelle prüfen; den Beispielport durch den tatsächlich betroffenen Port ersetzen:

```
show interfaces ge-0/0/0 extensive | no-more
```

Sofern die Plattform und Junos-Version den Befehl bereitstellen, können zusätzlich die DHCP-Client-Bindings geprüft werden:

```
show dhcp client binding
```

Diese Befehlsfamilie ist nicht auf jeder EX-Version verfügbar. Eine unbekannte Kommandozeile oder eine leere Ausgabe beweist nicht, dass kein DHCP-Client aktiv ist. Dann die Interface-Konfiguration, tatsächlichen Adressen, Systemmeldungen und DHCP-Server-Protokolle verwenden. Vor dem Teilen von Ausgaben sensible Konfigurationsdaten und Log-Inhalte prüfen.

### 2. Managementzugang erhalten und nur unnötige Funktionen entfernen

Zuerst die Konfiguration extern sichern, wie unter [Junos über SSH/CLI upgraden – Konfiguration extern sichern](https://wiki.eidolf.de/de/Wiki-Seiten/Netzwerk/Hardware/Juniper/juniper-switch#h-2-konfiguration-extern-sichern) beschrieben. Die verwendete Managementadresse und den Zugriffsweg prüfen und eine zweite SSH-Verbindung zu dieser Adresse testen. Wenn der Zugang von DHCP abhängt, den betreffenden Client **beibehalten**, bis ein alternativer Zugang eingerichtet und erfolgreich getestet wurde.

> Nicht pauschal DHCP auf `irb`, `vme`, `me0` oder allen gefundenen Interfaces löschen. DHCP kann absichtlich für Management oder andere Layer-3-Netze benötigt werden. Auch DHCP-Server, Relay und DHCP-Snooping sind andere Funktionen: Sie dürfen nicht allein wegen eines Treffers im Suchfilter entfernt werden. Durch DHCP gelernte Routen oder andere Netzparameter können für den bisherigen Zugriff wichtig sein.
{.is-warning}

Für einen manuell verwalteten Switch, der ausschließlich über den separaten Managementanschluss administriert werden soll, sind folgende **bedingte** Änderungen möglich. Zunächst in den Konfigurationsmodus wechseln:

```
configure exclusive
show | compare
```

Bei ungeklärten ausstehenden Änderungen nicht fortfahren. Nur wenn `auto-image-upgrade` direkt unter `chassis` aktiv konfiguriert ist und ZTP nicht benötigt wird:

```
delete chassis auto-image-upgrade
```

Nur wenn auf `irb.0` direkt der folgende DHCP-Client konfiguriert ist und dieses Interface nicht für beabsichtigtes In-Band-Management oder einen benötigten Layer-3-Zugang verwendet wird:

```
delete interfaces irb unit 0 family inet dhcp
```

Bei einer anderen Unit, einem `vlan`-Interface oder einer abweichenden DHCP-Client-Syntax den exakt vorhandenen Eintrag verwenden, nicht zusätzlich alle denkbaren Varianten löschen. Ist die Einstellung geerbt, ihre Herkunft gezielt anpassen. Ein `delete` für einen nicht vorhandenen Eintrag ist keine erfolgreiche Ursachenbehebung.

Die bestehende funktionierende Managementkonfiguration auf `vme` beziehungsweise `me0` unverändert lassen. Soll **dieses** Interface bewusst von DHCP auf statisch umgestellt werden, zunächst Adresse, Präfix und erforderliche Routen planen und den vorhandenen Client nach dem Ablauf unter **Doppelte Adresse oder DHCP-Konflikt** gezielt ersetzen. Eine DHCP-Reservierung ist weiterhin DHCP und muss nicht entfernt werden.

VLAN 1, die Layer-2-Portzuweisungen und das gesamte `irb`-Interface nicht pauschal löschen. Das Entfernen eines unnötigen DHCP-Clients soll weder den normalen VLAN-Verkehr abschalten noch die DMZ-/LAG-Konfiguration verändern.

### 3. Kontrolliert übernehmen und Ergebnis nachweisen

Den vollständigen Diff prüfen. Er darf nur die beabsichtigte ZTP-/Client-Änderung enthalten, keine unerwartete Entfernung des Managementzugangs oder anderer Dienste:

```
show | compare
commit check
commit confirmed 10
exit
```

Bei einem Fehler nicht fortfahren. Für diese Konfigurationsänderungen ist normalerweise kein Neustart erforderlich. Während der zehnminütigen Testphase keinen weiteren `commit` oder `commit check` ausführen, bevor die Tests erfolgreich sind; damit könnte der bestätigungspflichtige Commit bereits bestätigt werden.

Eine neue SSH-Sitzung über die **unveränderte Managementadresse** öffnen und im Betriebsmodus (`>`) prüfen:

```
show interfaces terse | no-more
show configuration interfaces | display inheritance | no-more
show configuration chassis | display inheritance | no-more
show route 0.0.0.0/0
show log messages | match "DHCP|dhcp|ZTP|ztp|AUTO_IMAGE|auto-image" | last 30
```

Prüfen, dass die geplanten Clients beziehungsweise ZTP-Einstellungen nicht mehr aktiv sind, der Managementzugang funktioniert und der gewünschte LAN-/DMZ-Verkehr unverändert läuft. Die aktuell angezeigten IP-Adressen müssen zur geplanten Konfiguration passen; beabsichtigte weitere Layer-3-Adressen sind kein Fehler.

Im DHCP-Server kontrollieren, ob für den **entfernten Client** neue Anfragen oder Erneuerungen eintreffen. Alte Leases können bis zum Ablauf sichtbar bleiben. Das ist allein kein Beweis für weiterhin aktives DHCP am Switch. Keine komplette Lease-Datenbank löschen; nötigenfalls erst nach Prüfung gezielt alte Einträge serverseitig bereinigen. Gewolltes Management-DHCP und DHCP-Verkehr angeschlossener Endgeräte bleiben zulässig.

Erst nach erfolgreichen Tests bestätigen; beim erneuten Eintritt müssen keine neuen Änderungen ausstehen:

```
configure exclusive
show | compare
commit
exit
```

Scheitert ein Test oder geht der Zugang verloren, nicht bestätigen und den automatischen Rückrollvorgang abwarten. Danach erneut verbinden und die Ursache klären. Abschließend die funktionierende Konfiguration [extern sichern](#2-konfiguration-extern-sichern).

### Wenn weiterhin mehrere Leases erscheinen

Aktuelle DHCP-Server-Zeitstempel, Client-Kennungen und tatsächliche Interface-Adressen erneut vergleichen. Eine ältere Lease, eine Anfrage eines Endgeräts, ein weiterhin beabsichtigter Managementclient oder eine geerbte Konfiguration benötigen jeweils eine andere Behandlung. Erst wenn neue Anfragen eindeutig dem Switch zugeordnet sind, weitere gezielte Diagnose durchführen; weder einen Defekt noch „eine IP pro Port“ allein aus der Lease-Anzeige ableiten.

## Weboberfläche J-Web

J-Web ist abhängig von Modell, Junos-Version und installierten Paketen. Falls verfügbar, kann HTTPS über die Konsole aktiviert werden:

```
configure exclusive
set system services web-management https system-generated-certificate
show | compare
commit check
commit
exit
```

Danach im Browser `https://192.168.10.2` öffnen und mit dem angelegten Benutzer anmelden. Ein automatisch erzeugtes Zertifikat wird vom Browser nicht automatisch als vertrauenswürdig eingestuft. Den Zugriff auf ein vertrauenswürdiges Managementnetz beschränken und später ein geeignetes Zertifikat verwenden. Falls der Befehl oder die Oberfläche nicht verfügbar ist, Modell, Version und J-Web-Paket anhand der Herstellerdokumentation prüfen; SSH bleibt die Alternative.

### HTTPS-Verbindung wird abgewiesen

Im Betriebsmodus (`>`) die aktive Web-Konfiguration einschließlich geerbter Einstellungen und die lauschenden Verbindungen prüfen:

```
show configuration system services web-management | display inheritance | no-more
show system connections | match "LISTEN" | no-more
show version | no-more
show system uptime
show log messages | match "web-management|httpd" | last 30
```

HTTPS verwendet standardmäßig Port **443**, sofern kein anderer Port konfiguriert wurde. Fehlt für den verwendeten Port ein passender Listener, obwohl HTTPS konfiguriert ist, erklärt das eine abgewiesene Verbindung. Eine Browser-Zertifikatswarnung entsteht dagegen erst nach dem Verbindungsaufbau. Ein sichtbarer Prozess wie `httpd-gk` oder eine erfolgreiche Commit-Meldung allein bestätigt nicht, dass HTTPS erreichbar ist.

Modell, Junos-Version, installierte Pakete, Systemzeit und relevante Systemmeldungen prüfen. Eine korrekte Uhrzeit ist für Zertifikate wichtig; eine falsche Uhrzeit allein beweist jedoch nicht die Ursache eines fehlenden Listeners. Für den dauerhaften Betrieb eine geeignete Zeitsynchronisation einrichten.

Wenn ein gezielter Dienstneustart oder eine erneute Aktivierung keinen Listener erzeugt, nicht wiederholt auf Verdacht ändern. Die Diagnoseausgaben für den Herstellersupport sichern und den unterstützten Junos- und J-Web-Softwarestand für das konkrete Modell prüfen. Keine generierten Web-Konfigurationen von Hand anlegen, Paketdateien verändern oder private Schlüssel ausgeben. SSH beziehungsweise die Konsole verbunden lassen.

# SFP-Ports prüfen und aktivieren

Ein SFP-Modul wird normalerweise nicht durch einen allgemeinen „SFP einschalten“-Befehl aktiviert. Entscheidend sind das tatsächliche Junos-Interface, dessen administrative Konfiguration und ein kompatibler optischer Link. Die Interface-Namen und die Zuordnung zu den Buchsen unterscheiden sich nach Plattform und Modell; nicht allein aus der Position am Frontpanel ableiten.

Vor Änderungen die aktive Konfiguration sichern und den Zugriff über Konsole oder ein separates Managementnetz sicherstellen. Zuerst die tatsächlichen Interfaces und den Status ermitteln:

```
show chassis hardware | no-more
show interfaces terse | no-more
show interfaces descriptions | no-more
```

`Xcvr 0` ist ein **Inventareintrag für den Transceiver**, kein Interface-Name und kein eigener Befehl. Die darüber eingerückten `FPC`- und `PIC`-Zeilen sowie die `Xcvr`-Nummer beschreiben seine Position. Das Interface heißt üblicherweise `<Typ>-<FPC>/<PIC>/<Port>`; der Typ hängt von Plattform und Betriebsart ab. Die genaue Zuordnung und mögliche Ausnahmen in der Hardwaredokumentation prüfen. `show interfaces descriptions` zeigt nur vorhandene Beschreibungen und muss daher nicht alle Ports auflisten.

**Beispiel EX3400:** Steht ein Modul unter `FPC 0`, `PIC 2`, `Xcvr 0`, ist `0/2/0` die zu prüfende Position; bei `Xcvr 1` entsprechend `0/2/1`. Je nach erkanntem Ethernet-Modus nach `ge-0/2/0` oder `xe-0/2/0` beziehungsweise `ge-0/2/1` oder `xe-0/2/1` suchen. Im Virtual Chassis kann die FPC-/Mitgliedsnummer abweichen. Das sind mögliche Interface-Namen, **keine Garantie**, dass Junos sie bereits angelegt hat. Die Front-Uplinks sind beim EX3400 standardmäßig Netzwerkports, können aber als Virtual-Chassis-Ports eingerichtet worden sein.

Im Betriebsmodus (`>`) lässt sich die Position im Beispiel ohne Änderungen weiter eingrenzen:

```
show chassis pic fpc-slot 0 pic-slot 2
show interfaces terse | match "0/2/"
show virtual-chassis vc-port
show chassis alarms
show log messages | match "xcvr|transceiver|SFP|PIC" | last 50
```

Die FPC- und PIC-Nummern aus dem eigenen Inventar einsetzen. Ein leerer Interface-Filter bedeutet nur, dass gerade kein passender Name angezeigt wird. Eintrag im Inventar bedeutet, dass das Modul ausgelesen wurde, **nicht**, dass es unterstützt wird oder ein Ethernet-Interface bereitsteht. `NON-JNPR` allein beweist weder Funktionsfähigkeit noch einen Defekt. Wenn kein passendes Interface erscheint, PIC-Status und Meldungen prüfen, die Rolle als Virtual-Chassis-Port kontrollieren und Plattform-/Junos- sowie Transceiver-Kompatibilität anhand der Herstellerangaben prüfen. Eine Änderung an Virtual-Chassis-Ports kann die Verbindung zwischen Switches unterbrechen; nicht auf Verdacht umstellen. Falls möglich, einen für Switch und Gegenstelle freigegebenen Ethernet-Transceiver im gleichen Port testen. Keine Einstellungen für ein Interface ändern, das noch nicht eindeutig zugeordnet ist.

Insbesondere sind **Fibre Channel und Ethernet verschiedene Protokolle**: Ein als Fibre-Channel-Modul gekennzeichneter Transceiver ist nicht allein wegen seines SFP-Formfaktors oder einer passenden Glasfaser für einen Ethernet-Uplink geeignet. Protokoll und unterstützte Geschwindigkeiten beider Enden sowie die Freigabe für den konkreten Port prüfen; passende Ethernet-Module helfen nicht, wenn die Gegenstelle ausschließlich Fibre Channel spricht.

Sobald ein passendes physisches Interface in `show interfaces terse` erscheint, dessen Namen ohne logische Endung wie `.0` für die folgenden Befehle einsetzen; `<interface>` ist ein Platzhalter und wird nicht wörtlich eingegeben. Beispiel: `show interfaces xe-0/2/0 extensive | no-more`. Für jedes betroffene Interface einzeln prüfen:

```
show interfaces <interface> extensive | no-more
show configuration interfaces <interface> | display inheritance | no-more
show interfaces diagnostics optics <interface>
```

Der letzte Befehl zeigt nur auf unterstützten Plattformen und mit auslesbaren Modulen optische Diagnosewerte an. Prüfen, ob das Interface administrativ deaktiviert ist (Konfiguration `disable`). Nur wenn die direkte Konfiguration dieses Interface deaktiviert, im exklusiven Konfigurationsmodus gezielt entfernen:

```
configure exclusive
show | compare
delete interfaces <interface> disable
show | compare
commit confirmed 5
```

Ist `disable` geerbt, muss stattdessen die verantwortliche Gruppe oder Interface-Range nach Prüfung angepasst werden. Keine unbekannten Änderungen mit committen. Nach `commit confirmed 5` im Konfigurationsmodus mit `run show interfaces <interface> terse` den Link und den Zugriff prüfen; bei Erfolg mit `commit` bestätigen, andernfalls läuft die Änderung nach fünf Minuten zurück. Ist kein `disable` konfiguriert, nicht pauschal weitere Einstellungen ändern: ein SFP-Port ist nicht zwingend separat zu aktivieren.

Bleibt der physische Link unten, Modul-Unterstützung für Plattform und Junos-Version, unterstützte Geschwindigkeit und Formfaktor an beiden Enden sowie Fasertyp, Wellenlänge und Anschlussbelegung prüfen. Außerdem beide Enden, Kabel und Steckverbindungen kontrollieren; nicht jedes Modul liefert optische Diagnosewerte. Wenn der Link **up** ist, aber kein Verkehr ankommt, danach VLAN-Zuweisung, Access-/Trunk-Modus und gegebenenfalls LAG/LACP prüfen. Ein aktiver physischer Link allein bedeutet noch keine Layer-2-Konnektivität.

# VLANs und LAGs über die CLI konfigurieren

Die folgenden Beispiele verwenden die **ELS-Syntax des EX3400** (`interface-mode`, nicht `port-mode`) und benötigen kein J-Web. Ein **Access-Port** gehört zu einem VLAN und überträgt dessen Datenverkehr ungetaggt. Ein **Trunk** transportiert mehrere VLANs mit 802.1Q-Tags. Ein **LAG** bündelt physische Ports zu einem logischen Interface wie `ae0`; VLANs und Access-/Trunk-Modus werden dann auf `ae0.0`, nicht auf den einzelnen Mitgliedern, konfiguriert.

## Beispielaufteilung und Portnummern

Für einen einzelnen **EX3400-48T** wird folgende Aufteilung angenommen:

* **Erste Buchse:** `ge-0/0/0`, Access-VLAN 10 (`DMZ`), keine Mitgliedschaft in VLAN 1.
* **Normale LAN-Buchsen:** `ge-0/0/1` bis `ge-0/0/7` und `ge-0/0/10` bis `ge-0/0/47`, Access-VLAN 1 (`default`).
* **Neunte und zehnte Buchse:** `ge-0/0/8` und `ge-0/0/9`, Hyper-V-Uplinks; entweder ein LACP-LAG oder zwei unabhängige Trunks für SET.

Junos zählt Ports ab **0**. Die Zuordnung oben meint die erste, neunte und zehnte Buchse einer bisher ab 1 gezählten Belegung. Stehen auf dem Gerätepanel bereits die Nummern 9 und 10, sind das nicht automatisch `ge-0/0/8` und `ge-0/0/9`. Verkabelung und Interfaceanzeige vor Änderungen prüfen. Bei einem Virtual Chassis kann zudem die erste Zahl im Interfacenamen abweichen. Die SFP+-Uplinks und das separate Managementinterface `vme` sind nicht Teil der LAN-Portbereiche.

> VLAN 10 ist hier ein reines Layer-2-Netz für die DMZ-/Firewall-Verbindung. Es werden weder Routing noch NAT oder Internetzugang eingerichtet. VLANs ersetzen keine Firewall. „Alle VLANs“ am Hyper-V-Trunk umfasst auch die DMZ und später hinzugefügte VLANs; nur einem entsprechend vertrauenswürdigen Host diesen Zugang geben.
{.is-warning}

## Vorhandene Konfiguration und Hyper-V-Modus prüfen

Zuerst die aktive Konfiguration extern sichern, wie unter [Junos über SSH/CLI upgraden – Konfiguration extern sichern](https://wiki.eidolf.de/de/Wiki-Seiten/Netzwerk/Hardware/Juniper/juniper-switch#h-2-konfiguration-extern-sichern) beschrieben. Die SSH-Verbindung möglichst über das separate Managementinterface führen, nicht über einen umzubauenden Port. Im Betriebsmodus (`>`):

```
show interfaces terse | no-more
show configuration interfaces | display inheritance | no-more
show configuration vlans | display set | no-more
show configuration chassis aggregated-devices | display set
show configuration protocols rstp | display inheritance | no-more
show vlans | no-more
show lacp interfaces
```

VLAN-Namen, IDs, bestehende `ae`-Interfaces, Interface-Ranges und geerbte Einstellungen prüfen. Die Beispiele setzen voraus, dass VLAN 1 `default` heißt, VLAN 10 als `DMZ` angelegt werden darf und `ae0` noch frei ist. VLAN-Namen unterscheiden Groß- und Kleinschreibung: `Default` und `default` sind nicht identisch. Existieren diese IDs bereits unter anderen Namen, deren Namen verwenden; keine zweite VLAN-Definition mit derselben ID anlegen.

Auf dem **Hyper-V-Host**, in einer administrativen PowerShell, den vorhandenen Modus prüfen:

```
Get-VMSwitch | Format-List Name,SwitchType,EmbeddedTeamingEnabled
Get-NetLbfoTeam | Format-Table Name,TeamingMode,LoadBalancingAlgorithm
```

* **SET (Switch Embedded Teaming)** arbeitet switchunabhängig: **kein LAG und kein LACP am Switch**. Variante B verwenden. Das gilt auch für ein switchunabhängiges LBFO-Team.
* **LACP-Team:** Variante A nur verwenden, wenn die Gegenstelle tatsächlich LACP nutzt und die Windows-/Hyper-V-Version diesen Teaming-Aufbau unterstützt. LBFO unter einem Hyper-V-vSwitch ist veraltet und bei neueren Versionen eingeschränkt beziehungsweise nicht unterstützt; für einen Neuaufbau SET bevorzugen.
* Ein **statisches** Team ist nicht dasselbe wie LACP. Die LACP-Variante nicht ungeprüft für ein statisches Team verwenden.

## VLANs und Access-Ports einrichten

In den Konfigurationsmodus wechseln und zuerst auf ausstehende Änderungen prüfen:

```
configure exclusive
show | compare
```

Bei ungeklärten Änderungen nicht fortfahren: Ein Commit übernimmt die gesamte Kandidatenkonfiguration. Die folgenden Befehle bleiben zunächst uncommitted; die gemeinsame Prüfung erfolgt weiter unten.

```
set vlans default vlan-id 1
set vlans DMZ vlan-id 10
```

Am ersten Port **nur** VLAN 10 zuweisen. Ist dort bereits eine direkt konfigurierte VLAN-Mitgliedschaft vorhanden, diese nach Prüfung mit `delete interfaces ge-0/0/0 unit 0 family ethernet-switching vlan members` entfernen. Bei geerbter Mitgliedschaft zuerst die betreffende Range oder Gruppe so anpassen, dass dieser Port nicht weiterhin VLAN 1 erhält. Alte Trunk-/Native-VLAN-Einstellungen ebenfalls prüfen und bei der Umstellung gezielt entfernen.

```
set interfaces ge-0/0/0 description "DMZ-Firewall"
set interfaces ge-0/0/0 unit 0 family ethernet-switching interface-mode access
set interfaces ge-0/0/0 unit 0 family ethernet-switching vlan members DMZ
```

Das entspricht „nativ VLAN 10“ für ein Gerät, das ungetaggte Frames sendet; `native-vlan-id` ist dafür am Access-Port nicht erforderlich. Am anderen Ende muss ebenfalls ein ungetaggter Anschluss an dieses Netz verwendet werden.

Für normale LAN-Ports kann eine Interface-Range verwendet werden. **Nur anwenden, wenn diese Buchsen tatsächlich normale Access-Ports sein sollen**; vorhandene Server-Trunks, Uplinks und andere VLAN-Zuweisungen nicht überschreiben. Bestehende widersprüchliche direkte oder geerbte VLAN-Mitgliedschaften vorher gezielt bereinigen. Insbesondere eine bestehende Range für alle Ports muss die DMZ- und Hyper-V-Ports ausschließen.

```
set interfaces interface-range LAN-ACCESS member-range ge-0/0/1 to ge-0/0/7
set interfaces interface-range LAN-ACCESS member-range ge-0/0/10 to ge-0/0/47
set interfaces interface-range LAN-ACCESS unit 0 family ethernet-switching interface-mode access
set interfaces interface-range LAN-ACCESS unit 0 family ethernet-switching vlan members default
```

Für eine einzelne Buchse werden dieselben `unit 0 family ethernet-switching`-Einstellungen direkt unter ihrem Interfacenamen gesetzt. Ein Access-Port darf nicht zusätzlich `vlan members all` erhalten.

Meldet `commit check`, dass ein zugewiesenes VLAN nicht existiert, den Namen unter `show vlans | display inheritance` im Konfigurationsmodus mit der Mitgliedschaft vergleichen; so werden auch geerbte Definitionen sichtbar. Ist zum Beispiel versehentlich `Default` statt des vorhandenen `default` gesetzt, den falschen Eintrag gezielt entfernen und den richtigen setzen:

```
delete interfaces interface-range LAN-ACCESS unit 0 family ethernet-switching vlan members Default
set interfaces interface-range LAN-ACCESS unit 0 family ethernet-switching vlan members default
```

Entsprechend für andere betroffene Interfaces oder `ae`-Interfaces vorgehen. Bei geerbten Einträgen die verantwortliche Range oder Gruppe anpassen; ein zusätzliches `set` allein entfernt die falsche Mitgliedschaft nicht.

## Variante A: Neunte und zehnte Buchse als LACP-LAG

**Nicht zusammen mit Variante B anwenden.** Beide Kabel müssen zur selben logischen LACP-Gegenstelle führen. Geschwindigkeit und MTU müssen zusammenpassen.

Für `ae0` muss mindestens ein Aggregat verfügbar sein:

```
set chassis aggregated-devices ethernet device-count 1
```

Diesen Wert **nicht auf 1 reduzieren**, wenn bereits mehr Aggregat-Interfaces bereitgestellt sind. In diesem Fall den höheren bestehenden Wert beibehalten. Für ein anderes `aeN` muss der Wert mindestens `N + 1` betragen.

Vorhandene `unit 0`-Konfiguration der beiden Mitgliedsports nach Prüfung entfernen; sie darf nicht neben der AE-Zuordnung bestehen bleiben. Die beiden `delete`-Befehle nur für tatsächlich vorhandene Units ausführen. Geerbte Units ebenfalls aus der zuständigen Range oder Gruppe entfernen. Keine Managementadresse oder andere benötigte Konfiguration versehentlich löschen.

```
delete interfaces ge-0/0/8 unit 0
delete interfaces ge-0/0/9 unit 0
set interfaces ge-0/0/8 ether-options 802.3ad ae0
set interfaces ge-0/0/9 ether-options 802.3ad ae0
set interfaces ae0 description "Hyper-V-LACP"
set interfaces ae0 aggregated-ether-options minimum-links 1
set interfaces ae0 aggregated-ether-options lacp active
set interfaces ae0 unit 0 family ethernet-switching interface-mode trunk
set interfaces ae0 unit 0 family ethernet-switching vlan members all
```

Bestehende RSTP-Einträge für die physischen LAG-Mitglieder nach Prüfung entfernen und RSTP auf dem Aggregat konfigurieren, wenn es dort benötigt wird. Das folgende Beispiel setzt voraus, dass beide physischen Einträge direkt vorhanden sind und RSTP auf `ae0` explizit eingerichtet werden soll:

```
delete protocols rstp interface ge-0/0/8
delete protocols rstp interface ge-0/0/9
set protocols rstp interface ae0
```

Die `delete`-Befehle nur für vorhandene direkte Einträge ausführen. Bei geerbten Einträgen die verantwortliche Gruppe anpassen. Ist bereits `interface all` konfiguriert, dessen Wirkung auf `ae0` prüfen statt es pauschal zu ersetzen oder zusätzlich einen Eintrag anzunehmen. RSTP-Optionen und Auswirkungen auf die bestehende Topologie vor Änderungen prüfen. Für weitere LAGs entsprechend deren Mitglieder und `ae`-Interfaces verwenden.

`minimum-links 1` lässt das LAG bei Ausfall eines Mitglieds weiterlaufen. Der Partner muss LACP passend konfiguriert haben; ein aktiver Link allein beweist noch kein funktionierendes LAG. Eine einzelne Verbindung nutzt nicht automatisch die Summe beider Linkgeschwindigkeiten.

Für ein **anderes LAG als Access-Anschluss** werden Access-Modus und genau eine VLAN-Mitgliedschaft ebenfalls am `ae`-Interface gesetzt, analog zum DMZ-Port. Nicht die physischen LAG-Mitglieder als Access-Ports konfigurieren und nicht den Hyper-V-Trunk zusätzlich in Access-Modus setzen.

## Variante B: Hyper-V-SET mit zwei unabhängigen Trunks

Bei SET bleiben beide Switchports unabhängig. Sie dürfen keine `ether-options 802.3ad`-Bindung haben. Bei einem bewussten Wechsel von einem bestehenden LAG diese Bindungen nach Prüfung gezielt entfernen; eine bestehende AE-Konfiguration nicht pauschal löschen.

Vorhandene VLAN-Mitgliedschaften und widersprüchliche geerbte Access-Einstellungen der beiden Ports vorher bereinigen. Anschließend:

```
set interfaces ge-0/0/8 description "Hyper-V-SET-1"
set interfaces ge-0/0/8 unit 0 family ethernet-switching interface-mode trunk
set interfaces ge-0/0/8 unit 0 family ethernet-switching vlan members all
set interfaces ge-0/0/9 description "Hyper-V-SET-2"
set interfaces ge-0/0/9 unit 0 family ethernet-switching interface-mode trunk
set interfaces ge-0/0/9 unit 0 family ethernet-switching vlan members all
```

## VLAN-Tags zwischen Switch und Hyper-V abstimmen

Beide Trunk-Varianten sind zunächst **ohne natives VLAN** gedacht: VLAN 1, VLAN 10 und alle weiteren definierten VLANs werden getaggt transportiert; ungetaggter Datenverkehr wird ohne `native-vlan-id` am Trunk verworfen. Eine vorhandene Native-VLAN-Konfiguration ist daher vor Anwendung dieser Beispiele zu prüfen. Auch der Managementadapter des Hyper-V-Hosts muss zum gewählten Tagging passen, sonst kann dessen Erreichbarkeit verloren gehen.

Die VLAN-ID einer normalen VM wird am virtuellen Netzwerkadapter in Hyper-V gesetzt; nicht allein das Freigeben aller VLANs am physischen Switchport macht die VM zum Trunk. Nur für eine VM, die selbst mehrere VLANs verarbeiten soll, einen passenden virtuellen Trunk konfigurieren. Bei einer VM mit Hyper-V-Access-VLAN sendet das Gastbetriebssystem normalerweise ungetaggt; Hyper-V übernimmt das Tagging auf dem Uplink. Host- und VM-VLAN-Einstellungen auf dem **Hyper-V-Host** prüfen:

```
Get-VMNetworkAdapterVlan -ManagementOS
Get-VMNetworkAdapterVlan -VMName "VM-Name"
```

`VM-Name` durch den tatsächlichen Namen ersetzen. Bei `OperationMode: Untagged` sendet Hyper-V den Verkehr dieses Adapters ohne VLAN-Tag über den Uplink; ohne natives VLAN am Switch-Trunk kommt er dort nicht im gewünschten VLAN an. Alternativ kann am virtuellen Adapter das passende Hyper-V-Access-VLAN konfiguriert werden, sodass Hyper-V den Uplink-Verkehr taggt. Die Entscheidung muss zur bestehenden VLAN- und Firewall-Konfiguration passen.

Soll bei **Variante B** ungetaggter Verkehr bewusst in VLAN 1 (`default`) gelangen, das bereits am Trunk zugelassen sein muss, auf **beiden** unabhängigen SET-Ports im Konfigurationsmodus ergänzen:

```
set interfaces ge-0/0/8 native-vlan-id 1
set interfaces ge-0/0/9 native-vlan-id 1
```

Bei **Variante A** gehört die entsprechende Einstellung stattdessen direkt auf `ae0` (`set interfaces ae0 native-vlan-id 1`), nicht auf die LAG-Mitglieder. Nur die zur gewählten Variante passende Einstellung verwenden. Bei ELS steht `native-vlan-id` direkt unter dem Interface, nicht unter `family ethernet-switching`. Native VLAN und erlaubte VLANs an beiden Enden abstimmen; Eingangszuordnung und ausgehendes Tagging anhand der Herstellerdokumentation und eines Verbindungstests prüfen.

Ein erfolgreicher Ping zwischen zwei VMs auf demselben Host belegt noch keine Verbindung über den physischen Uplink. Nach der Änderung auch Verkehr zwischen VM und physischem LAN sowie benötigte getaggte VLANs testen und wie unten beschrieben erst bei Erfolg bestätigen.

`vlan members all` umfasst **die am Switch definierten VLANs**, nicht automatisch alle IDs von 1 bis 4094. Weitere VLANs müssen zuerst angelegt werden. Beispiel für ein zusätzlich benötigtes VLAN:

```
set vlans SERVER vlan-id 20
```

Die beiden Trunk-Varianten nehmen dieses VLAN dann automatisch auf. Für eine begrenzte Freigabe am LAG zuerst die vorhandene `all`-Mitgliedschaft entfernen und eine explizite Liste setzen; bei unabhängigen Trunks dieselbe Änderung an beiden Ports vornehmen:

```
delete interfaces ae0 unit 0 family ethernet-switching vlan members
set interfaces ae0 unit 0 family ethernet-switching vlan members [ default DMZ SERVER ]
```

Diese Liste ist ein separates Beispiel und setzt die drei genannten VLANs voraus; nur die tatsächlich benötigten VLANs aufnehmen.

## Kontrolliert übernehmen und testen

Im Konfigurationsmodus (`#`) die resultierende Interface-Konfiguration einschließlich geerbter Portzuweisungen und anschließend den vollständigen Diff prüfen. `show | compare` allein zeigt keine unveränderten geerbten Mitgliedschaften. Erst wenn keine unerwarteten Änderungen oder Mitgliedschaften verbleiben:

```
show interfaces | display inheritance | no-more
show protocols rstp | display inheritance | no-more
show | compare
commit check
commit confirmed 10
exit
```

Der Switch rollt nach zehn Minuten automatisch zurück, wenn die Änderung nicht bestätigt wird. Während der Testphase keinen weiteren `commit` oder `commit check` ausführen, da dies den bestätigungspflichtigen Commit bestätigen kann. Innerhalb dieser Zeit im Betriebsmodus (`>`) prüfen:

```
show vlans | no-more
show ethernet-switching table | no-more
```

Für **Variante A** zusätzlich:

```
show interfaces ae0 terse
show lacp interfaces ae0
```

Beide Mitglieder sollen über LACP synchronisiert sein und Daten sammeln/verteilen (`Collecting`/`Distributing`). Für **Variante B** stattdessen die beiden physischen Links prüfen; ein LACP-Partner wird dort nicht erwartet.

Nicht nur Linkstatus prüfen: Die erste Buchse muss ausschließlich VLAN 10 zugeordnet sein, normale LAN-Ports VLAN 1. Managementzugang, gewünschten DMZ-/LAN-Verkehr und jede benötigte Hyper-V-VLAN-Verbindung testen. Bei einem Redundanztest ein Kabel nach dem anderen trennen und wieder verbinden, niemals beide gleichzeitig. Bleibt ein Test erfolglos, nicht bestätigen und den Rückrollvorgang abwarten beziehungsweise die Ursache klären.

Erst nach erfolgreichen Tests erneut in den Konfigurationsmodus wechseln, sicherstellen, dass keine neuen Änderungen ausstehen, und bestätigen:

```
configure exclusive
show | compare
commit
exit
```

Danach die funktionierende Konfiguration [extern sichern](#2-konfiguration-extern-sichern). Einen Timer-Rückrollvorgang nicht mit einem erfolgreichen Commit verwechseln.

# Junos über SSH/CLI upgraden

Für diesen Ablauf werden weder J-Web noch ein USB-Stick oder ein serielles Konsolenkabel benötigt. Das passende Installationspaket wird zunächst auf dem PC bereitgestellt und anschließend per SCP über die bestehende SSH-Verbindung übertragen. Der Switch selbst benötigt dafür keinen Internetzugang.

> Der folgende Ablauf gilt für einen einzelnen EX-Switch mit einer Routing Engine. Ein Virtual Chassis mit mehreren Mitgliedern oder ein System mit zwei Routing Engines benötigt einen passenden eigenen Upgradeablauf. Ein Neustart unterbricht Netzwerkverkehr und SSH. Wartungsfenster, zuverlässige Stromversorgung und eine Rückfallmöglichkeit einplanen: Startet der Switch nicht mehr oder bleibt das Management unerreichbar, kann Zugriff vor Ort beziehungsweise über eine Konsole erforderlich sein.
{.is-warning}

## 1. Softwarestand und Voraussetzungen prüfen

Mit einem berechtigten Administratorkonto per SSH anmelden. In den folgenden Beispielen die bereits verwendete Beispieladresse `192.168.10.2` und den Benutzer an die eigene Umgebung anpassen. Die Switch-Befehle werden im **Junos-Betriebsmodus (`>`)**, nicht in der Shell (`%`) oder im Konfigurationsmodus (`#`), ausgeführt:

```
show version | no-more
show virtual-chassis | no-more
show chassis routing-engine | no-more
show system storage
show system alarms
show chassis alarms
```

Modell und aktuellen Junos-Stand notieren. Für das Zielrelease die Herstellerempfehlung, Release Notes, unterstützten Upgradepfad und modellspezifischen Voraussetzungen prüfen. Nicht beliebig viele Releases überspringen; benötigte Zwischenstände vorab festlegen und den Ablauf für jeden Schritt einschließlich Neustart und Prüfung wiederholen.

### Installationspakete, J-Web und Downloadzugang

Im Downloadportal sind unter anderem **Junos**, **Junos SR** und **J-Web** auswählbar:

* **Junos** und **Junos SR** sind Junos-OS-Installationsabbilder. `SR` steht für *Service Release* (zum Beispiel `22.4R3-S9`); es ist kein zusätzlich zum normalen Junos-Paket zu installierendes Paket. Für das Upgrade genau **ein** passendes **Install Package** auswählen: passend zum Switchmodell beziehungsweise zur Plattform und zum geplanten, unterstützten Zielrelease. Junos SR wird also anstelle eines anderen Junos-Zielstands gewählt, nicht zusätzlich dazu. Das USB-/Install-Media-Abbild ist nicht das Paket für den hier beschriebenen SCP-/CLI-Ablauf.
* **J-Web** ist optional. Bei EX-Switches ab Junos `14.1X53-D10` ist das J-Web-Platform-Paket mit Junos enthalten und bietet grundlegende Funktionen. Nur wenn die vollständige J-Web-Oberfläche benötigt wird, zusätzlich das separate **J-Web Application Package** installieren. Ohne Bedarf an der vollständigen Weboberfläche ist dieses Paket nicht erforderlich.

Bei einem Junos-Upgrade zuerst das Junos-Installationspaket installieren, neu starten und den neuen Stand prüfen. Das separat installierte J-Web Application Package wird dabei entfernt; falls benötigt, danach die zum neuen Junos-Hauptrelease passende Anwendung installieren. Für die Installation des J-Web-Pakets ist laut Juniper kein zusätzlicher Neustart nötig. Nicht jede J-Web-Zwischenversion muss installiert werden: Eine neuere Application-Version desselben Junos-Releases ersetzt die ältere. Vorher aber die Kompatibilitätstabelle und Release Notes prüfen; einzelne J-Web-Versionen können einen bestimmten Junos-Service-Release als Mindeststand voraussetzen. Das ist unabhängig vom Junos-Upgradepfad: Für Junos selbst weiterhin nur gemäß dem unterstützten Upgradepfad vorgehen und notwendige Zwischen-Releases nicht überspringen.

**Downloadzugang:** Die Anzeige eines Pakets bedeutet nicht zwingend, dass es ohne Anmeldung beziehungsweise passende Berechtigung heruntergeladen werden kann. Juniper kann den Download an ein Supportkonto und eine Berechtigung für das registrierte Produkt beziehungsweise den Vertrag knüpfen; welche Voraussetzung gilt, hängt vom konkreten Produkt und Download ab. Wenn der Zugriff fehlt, den Juniper-Kontoadministrator beziehungsweise den Besitzer des Supportvertrags bitten, das Gerät/Konto zuzuordnen, oder mit Seriennummer und Kauf-/Vertragsnachweis beim Verkäufer, autorisierten Juniper-Partner oder Juniper Support die Berechtigung klären. Bei Bedarf dort erfragen, ob ein Supportvertrag erforderlich ist. Keine inoffiziellen Firmware-Spiegel oder fremde Konten verwenden; so lassen sich Herkunft, Integrität und Nutzungsberechtigung nicht zuverlässig sicherstellen.

`junos-paket.tgz` ist unten nur ein Platzhalter: In allen Befehlen den tatsächlichen heruntergeladenen Dateinamen verwenden.

Beim **EX2300, EX3400 und EX4100** verlangt Juniper mindestens **620 MB freien Speicher vor dem Übertragen des Pakets nach `/var/tmp`**. Das betreffende Dateisystem mit `show system storage` prüfen. Bei Platzmangel zuerst benötigte Dateien und Logs extern sichern; `request system storage cleanup` nur nach Prüfung der zur Löschung vorgeschlagenen Dateien bestätigen. Nicht pauschal Verzeichnisse löschen. Vorhandene Alarme und ungeklärte Konfigurationsänderungen vor dem Upgrade klären.

## 2. Konfiguration extern sichern

Die Sicherung erfolgt in zwei Schritten: Zuerst wird die aktive Konfiguration auf dem Switch in eine Datei geschrieben, anschließend wird diese Datei auf den PC kopiert. Erst wenn die lokale Datei erfolgreich übertragen und geprüft wurde, liegt eine externe Sicherung vor.

Auf dem **Switch (`>`)** die aktive Konfiguration in eine Datei schreiben:

```
show configuration | save /var/tmp/config-before-upgrade.conf
```

Erfolg der Speicherung prüfen. Anschließend in einem **zweiten Terminal auf dem PC**, nicht innerhalb der SSH-Sitzung, die Datei herunterladen. Das Beispiel verwendet PowerShell mit OpenSSH:

```
scp -O switchadmin@192.168.10.2:/var/tmp/config-before-upgrade.conf ".\config-before-upgrade.conf"
```

Die lokale Sicherungsdatei auf Vollständigkeit prüfen und geschützt aufbewahren; sie kann sensible Konfigurationsdaten enthalten. Eine Sicherung nur auf dem Switch reicht nicht: Bei einem Upgrade kann `/var/tmp` geleert werden.

`-O` ist ein großes O und erzwingt das klassische SCP-Protokoll. Aktuelle OpenSSH-Clients verwenden sonst standardmäßig SFTP, das am Switch möglicherweise nicht aktiviert ist. Meldet ein älterer Client eine unbekannte Option `-O`, denselben Befehl ohne diese Option verwenden. Passwörter nur auf Aufforderung eingeben, nicht in Befehle schreiben. SSH-Hostschlüssel prüfen; bei einer unerwarteten Änderung nicht die Prüfung deaktivieren oder den gespeicherten Schlüssel ungeprüft entfernen.

## 3. Installationspaket übertragen und prüfen

Im **PC-Terminal** in das Verzeichnis mit dem heruntergeladenen Paket wechseln und die Datei übertragen:

```
scp -O ".\junos-paket.tgz" switchadmin@192.168.10.2:/var/tmp/
```

Nur nach erfolgreicher Übertragung fortfahren. Auf dem **Switch (`>`)** Datei und SHA-256-Prüfsumme prüfen:

```
file list /var/tmp/junos-paket.tgz detail
file checksum sha-256 /var/tmp/junos-paket.tgz
```

Die Prüfsumme muss mit der für genau dieses Paket im Herstellerportal veröffentlichten SHA-256-Prüfsumme übereinstimmen. Bei einer Abweichung nicht installieren, sondern die Datei erneut aus der vertrauenswürdigen Quelle beziehen und übertragen.

## 4. Paket installieren

Auf dem **Switch (`>`)**:

```
request system software add /var/tmp/junos-paket.tgz
```

Die Installation vollständig abwarten und die Ausgabe auf erfolgreiche Paket- und Konfigurationsprüfung sowie abgeschlossene Installation kontrollieren. Bei einer Fehlermeldung nicht mit einem Neustart fortfahren. Optionen wie `no-validate` oder `force-host` nicht pauschal hinzufügen; sie sind nur bei einer ausdrücklich dokumentierten Voraussetzung für das konkrete Modell und den Upgradepfad zu verwenden.

Während der Installation nicht ausschalten, den Prozess nicht abbrechen und nicht parallel die Konfiguration verändern. Bricht SSH unerwartet ab, erneut verbinden und zunächst den Installationsstatus klären; den Installationsbefehl nicht blind wiederholen.

## 5. Neustarten und Ergebnis prüfen

Erst nach erfolgreich abgeschlossener Installation auf dem **Switch (`>`)**:

```
request system reboot
```

Eine Rückfrage bestätigen. Die SSH-Verbindung wird getrennt; mehrere Minuten für den vollständigen Start einplanen. Danach vom **PC-Terminal** erneut anmelden:

```
ssh switchadmin@192.168.10.2
```

Auf dem **Switch (`>`)**:

```
show version | no-more
show system uptime
show interfaces terse | no-more
show system alarms
show chassis alarms
```

Die angezeigte Junos-Version muss dem geplanten Ziel dieses Schritts entsprechen. Zusätzlich Managementzugang, wichtige Schnittstellen und tatsächlichen Netzwerkverkehr prüfen. Bei Abweichungen keinen weiteren Versionssprung durchführen; Meldungen sichern und Wiederherstellung beziehungsweise Downgrade anhand der modellspezifischen Herstelleranleitung planen. Nach erfolgreichem Abschluss die Konfiguration erneut [extern sichern](#2-konfiguration-extern-sichern).

Ein Junos-Upgrade garantiert keine Behebung eines J-Web-Fehlers. Die optionale J-Web-Installation und Versionskompatibilität sind oben unter **Installationspakete, J-Web und Downloadzugang** beschrieben.

# Quellen

* [Juniper: Root-Passwort auf Switches wiederherstellen](https://networkingdocs.hpe.com/documentation/us/en/software/junos/user-access/topics/topic-map/recovering-root-password.html#id-troubleshooting-loss-of-the-root-password)
* [Juniper: Root-Passwort bei aktualisiertem FreeBSD wiederherstellen](https://networkingdocs.hpe.com/documentation/us/en/software/junos/user-access/topics/topic-map/recovering-root-password.html#id-recovering-the-root-password-on-junos-os-with-upgraded-freebsd)
* [Juniper Feature Explorer: Junos mit aktualisiertem FreeBSD](https://apps.juniper.net/feature-explorer/feature/6774)
* [Juniper: EX3400 an Konsole und Managementnetz anschließen](https://networkingdocs.hpe.com/documentation/us/en/hardware/ex3400/topics/topic-map/ex3400-connecting-to-management-device.html)
* [Juniper: EX3400-Gehäuse und Anschlüsse](https://networkingdocs.hpe.com/documentation/us/en/hardware/ex3400/topics/topic-map/ex3400-chassis.html)
* [Juniper: EX3400-Transceiver und Hardware-Kompatibilität](https://networkingdocs.hpe.com/documentation/us/en/hardware/ex3400/topics/topic-map/ex3400-network-cable-transceiver-planning.html)
* [Juniper: PIC-Status anzeigen](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/command/show-chassis-pic.html)
* [Juniper: Virtual-Chassis-Ports anzeigen](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/command/show-virtual-chassis-vc-port.html)
* [Juniper: EX3400-Werkskonfiguration und Ersteinrichtung](https://networkingdocs.hpe.com/documentation/us/en/hardware/ex3400/topics/topic-map/ex3400-configuring-junos-os.html)
* [Juniper: HTTPS-Web-Management konfigurieren](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/statement/https-edit-system.html)
* [Juniper: Junos-Prozesse gezielt neu starten](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/command/restart.html)
* [Juniper: Software auf EX-Switches installieren und upgraden](https://networkingdocs.hpe.com/documentation/us/en/software/junos/junos-install-upgrade/topics/topic-map/install-software-on-ex.html)
* [Juniper: Namen von Junos-OS-Installationspaketen](https://networkingdocs.hpe.com/documentation/us/en/software/junos/junos-install-upgrade/topics/topic-map/software-install-and-upgrade-overview.html#id-junos-os-installation-package-names)
* [Juniper: Empfohlene Junos-Releases prüfen (KB21476)](https://supportportal.juniper.net/s/article/Junos-Software-Versions-Suggested-Releases-to-Consider-and-Evaluate)
* [Juniper: SHA-256-Prüfsumme einer Datei berechnen](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/command/file-checksum-sha-256.html)
* [OpenSSH: SCP und die Option -O](https://man.openbsd.org/scp)
* [Juniper: J-Web-Pakete und Release-Kompatibilität](https://networkingdocs.hpe.com/documentation/us/en/software/jweb-ex/jweb-ex-app-package-faq/jweb-ex-application-package/topics/concept/jweb-ex-app-package-faq.html)
* [Juniper: Software-Downloads](https://support.juniper.net/support/downloads/)
* [Juniper: Support kontaktieren](https://support.juniper.net/support/requesting-support/)
* [Juniper: Layer-2-Konfiguration mit ELS, Access- und Trunk-Ports](https://networkingdocs.hpe.com/documentation/us/en/software/junos/multicast-l2/topics/topic-map/layer-2-understanding.html)
* [Juniper: Aggregated-Ethernet-Interfaces konfigurieren](https://networkingdocs.hpe.com/documentation/us/en/software/junos/interfaces-ethernet-switches/topics/topic-map/switches-interface-aggregated.html)
* [Juniper: LACP für Switches](https://networkingdocs.hpe.com/documentation/us/en/software/junos/interfaces-ethernet-switches/topics/topic-map/aggregated-ethernet-lacp-switches.html)
* [Juniper: Native-VLAN-ID und ELS-Hierarchie](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/statement/native-vlan-id-edit-interfaces-qfx-series.html)
* [Microsoft: Host-Netzwerkanforderungen und switchunabhängiges SET](https://learn.microsoft.com/en-us/azure/azure-local/concepts/host-network-requirements)
* [Microsoft: SET und Ablösung von LBFO unter Hyper-V](https://techcommunity.microsoft.com/blog/networkingblog/teaming-in-azure-stack-hci/1070642)
* [Microsoft: VLAN-Einstellungen virtueller Hyper-V-Netzwerkadapter](https://learn.microsoft.com/en-us/powershell/module/hyper-v/set-vmnetworkadaptervlan)
* [Juniper: Commit und automatische Rücknahme mit commit confirmed](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/command/commit.html)
* [Juniper: Automatischen Softwarebezug mit ZTP konfigurieren](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/statement/auto-image-upgrade-edit-chassis.html)
* [Juniper: DHCP-Client-Bindings anzeigen (plattformabhängige Befehlsreferenz)](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/command/show-dhcp-client-binding-srx.html)
