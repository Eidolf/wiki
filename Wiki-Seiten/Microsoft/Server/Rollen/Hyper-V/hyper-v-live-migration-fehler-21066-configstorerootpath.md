---
title: Hyper-V Live-Migration Fehler 21066 / 0x80070002 (ConfigStoreRootPath)
description: Analyse, Ursache, erprobter Workaround und Prävention bei fehlgeschlagenen Hyper-V-Live-Migrationen nach einer Storage-Migration durch einen veralteten ConfigStoreRootPath / SharedStoragePath (Windows Server 2025, Cluster HV-CLUSTER01).
published: true
date: 2026-12-14T01:04:00.000Z
tags: hyper-v, failover-cluster, live-migration, configstorerootpath, sharedstoragepath, 21066, 21024, 0x80070002, 0x80070032, windows-server-2025, netapp, veeam, csv, storage-migration, kb4488568
editor: markdown
dateCreated: 2026-12-14T01:04:00.000Z
---

# Hyper-V Live-Migration Fehler 21066 / 0x80070002 nach Storage-Migration (`ConfigStoreRootPath` / `SharedStoragePath`)

> **Suchhinweis:** *Hyper-V Live Migration Error 21066 / 0x80070002 after Storage Migration* — *Failed to verify collection registry* — `ConfigStoreRootPath` — `SharedStoragePath` — `KB 4488568`
> {.is-info}

> **Zentrale Erkenntnis:** Ein einmal gesetzter `ConfigStoreRootPath` auf der Clusterressource `Virtual Machine Cluster WMI` kann zur **dauerhaften Abhängigkeit von einem bestimmten CSV-Pfad** werden. Nach Entfernung des alten Cluster Shared Volumes (CSV) können Live-Migrationen im gesamten Cluster fehlschlagen, obwohl alle VM-Dateien und virtuellen Festplatten korrekt auf dem neuen Speicher liegen.
> {.is-warning}

---

## Zusammenfassung

Nach einer NetApp-Storage-Migration im produktiven Windows-Server-2025-Hyper-V-Cluster **HV-CLUSTER01** schlugen Live-Migrationen zwischen den Knoten **HV-NODE01** und **HV-NODE02** für sämtliche virtuellen Maschinen fehl — inklusive neu angelegter Test-VMs (`LM-Test`, `TempTestServer`). Der laufende VM-Betrieb blieb hingegen unbeeinträchtigt.

Als Ursache wurde eine veraltete, nicht mehr existierende Speicherreferenz identifiziert:

- `ConfigStoreRootPath` (Parameter der Clusterressource `Virtual Machine Cluster WMI`): `C:\ClusterStorage\Volume3\Shared`
- `SharedStoragePath` (Eigenschaft des Hyper-V-Hostclusters): `C:\ClusterStorage\Volume3\Shared`

Da das ursprüngliche CSV `C:\ClusterStorage\Volume3` nach der Migration auf `C:\ClusterStorage\Volume2` entfernt worden war, konnte Hyper-V die Sammlungsregistrierung bei Live-Migrationen nicht mehr verifizieren (`0x80070002`). Eine direkte Änderung über `Set-VMHostCluster` oder `Set-ClusterParameter` wird von Windows Server nicht unterstützt (`0x80070032` / **Microsoft KB 4488568**).

Als **in dieser Umgebung erfolgreich getesteter Workaround** wurde eine neue **10-GB-LUN (NTFS)** auf der aktuellen NetApp bereitgestellt, als CSV wieder unter `C:\ClusterStorage\Volume3` eingebunden und der Unterordner `C:\ClusterStorage\Volume3\Shared` angelegt. Anschließend funktionierten Live-Migrationen wieder ohne Umbau des Clusters, ohne Verschiebung der produktiven VMs und ohne manuelle Eingriffe in die Clusterdatenbank (`CLUSDB`).

---

## Schnellübersicht (Fehlercodes, Ereignis-IDs, Komponenten, Suchbegriffe)

| Kategorie | Wert / Begriff |
|-----------|----------------|
| **Ereignis-IDs** | `21066` (VMMS-Admin), `21024` (VMMS-Admin), `1106` (VMMS-Operational) |
| **Fehlercodes** | `0x80070002` (*Das System kann die angegebene Datei nicht finden* / *The system cannot find the file specified*), `0x80070032` (*Die Anforderung wird nicht unterstützt* / *The request is not supported*) |
| **Betroffene Komponenten** | Microsoft Hyper-V, Windows Server Failover Clustering, `Virtual Machine Cluster WMI`, VMMS (`vmmsvmmigrationsourcetask.cpp`), Cluster Shared Volume (CSV), Hyper-V-Sammlungsregistrierung |
| **Relevante Parameter** | `ConfigStoreRootPath`, `SharedStoragePath` |
| **Wichtige PowerShell-Cmdlets** | `Get-ClusterSharedVolume`, `Get-ClusterResource`, `Get-ClusterParameter`, `Set-ClusterParameter`, `Get-VMHostCluster`, `Set-VMHostCluster`, `Get-VM`, `Get-VMHardDiskDrive`, `Get-ClusterQuorum`, `Invoke-Command` |
| **Microsoft KB** | KB 4488568 (*Can't change the ConfigStoreRootPath value of a Hyper-V cluster*) |
| **Wiki-Suchbegriffe** | `Hyper-V Live Migration Error 21066 / 0x80070002 after Storage Migration`, `ConfigStoreRootPath`, `SharedStoragePath`, `Virtual Machine Cluster WMI`, `Failed to verify collection registry`, `Fehler beim Überprüfen der Sammlungsregistrierung`, `0x80070032`, `HV-CLUSTER01`, `NetApp CSV` |

---

## Betroffene Umgebung

| Komponente | Konfiguration |
|------------|---------------|
| Clustername | `HV-CLUSTER01` |
| Clusterknoten 1 | `HV-NODE01` |
| Clusterknoten 2 | `HV-NODE02` |
| Betriebssystem | Windows Server 2025 Datacenter |
| Windows-Build | `26100` |
| Virtualisierung | Microsoft Hyper-V |
| Hochverfügbarkeit | Windows Server Failover Clustering |
| Storage | NetApp |
| Backupsoftware | Veeam Backup & Replication |
| Produktives CSV | `C:\ClusterStorage\Volume2` |
| Quorum | Separater 1-GB-Datenträger (`Clusterdatenträger <N>`, `Majority`) |
| Fehlerhafter Pfad | `C:\ClusterStorage\Volume3\Shared` |
| Wiederhergestelltes CSV | `C:\ClusterStorage\Volume3` |
| Größe des neuen CSV | `10 GB` |
| Dateisystem | `NTFS` |

### Vorgeschichte

Im Rahmen einer Storage-Migration wurde eine ältere NetApp durch eine neue Storage-Umgebung ersetzt. Dazu wurden neue LUNs bereitgestellt und sämtliche produktiven VMs (Konfigurationsdateien und virtuelle Festplatten) auf das neue CSV `C:\ClusterStorage\Volume2` verschoben. Das ursprüngliche CSV `C:\ClusterStorage\Volume3` lag auf der alten NetApp und wurde nach Abschluss der Migration entfernt.

Eine interne Referenz auf `C:\ClusterStorage\Volume3\Shared` verblieb jedoch in der Hyper-V-Clusterkonfiguration.

---

## Symptome

Nach Abschluss der Storage-Migration funktionierten Live-Migrationen zwischen `HV-NODE01` und `HV-NODE02` nicht mehr. Betroffen waren:

- seit Jahren bestehende produktive virtuelle Maschinen,
- virtuelle Maschinen, die zuvor problemlos migriert werden konnten,
- neu erstellte virtuelle Maschinen,
- eigens angelegte Test-VMs wie `LM-Test` und `TempTestServer`.

Der Fehler war somit **nicht** auf eine einzelne VM beschränkt. Der reguläre VM-Betrieb auf dem jeweiligen Host funktionierte weiterhin; lediglich die Live-Migration auf den anderen Clusterknoten schlug fehl.

---

## Fehlermeldungen

### Ereignisprotokoll `Microsoft-Windows-Hyper-V-VMMS-Admin`

#### Ereignis-ID `21066`

Deutsche Meldung:

```text
Fehler beim Überprüfen der Sammlungsregistrierung
für den virtuellen Computer "LM-Test":

Das System kann die angegebene Datei nicht finden.

0x80070002
```

Englische Meldung:

```text
Failed to verify collection registry
for virtual machine 'LM-Test':

The system cannot find the file specified.

0x80070002
```

#### Ereignis-ID `21024`

```text
Fehler beim Migrationsvorgang für den
virtuellen Computer "LM-Test"
an der Migrationsquelle "HV-NODE02".
```

### Ereignisprotokoll `Microsoft-Windows-Hyper-V-VMMS-Operational`

#### Ereignis-ID `1106`

```text
vmmsvmmigrationsourcetask.cpp

Exception(2205)

80070002

Das System kann die angegebene Datei nicht finden.
```

### Einordnung und Bedeutung der Ereignisse

- **Ereignis-ID `21066` (`0x80070002`)** ist der entscheidende Hinweis: Vor der eigentlichen Übertragung prüft der Hyper-V Virtual Machine Management Service (VMMS) die **Sammlungsregistrierung** (*collection registry*). Diese Referenzierung hängt im Failovercluster mit dem konfigurierten `ConfigStoreRootPath` / `SharedStoragePath` zusammen. Da der erwartete Pfad `C:\ClusterStorage\Volume3\Shared` nicht mehr existiert, bricht Windows mit `ERROR_FILE_NOT_FOUND` (`0x80070002`) ab.
- **Ereignis-ID `1106` (Operational-Log)** dokumentiert denselben Fehlercode `80070002` innerhalb der Migrationsquellaufgabe (`vmmsvmmigrationsourcetask.cpp`, `Exception(2205)`).
- **Ereignis-ID `21024`** ist die übergeordnete Folgemeldung, dass der Migrationsvorgang für die betroffene VM am Quellknoten fehlgeschlagen ist.

---

## Fehleranalyse

### 1. Cluster Shared Volume (CSV)

```powershell
Get-ClusterSharedVolume |
    ForEach-Object {
        $_.SharedVolumeInfo.FriendlyVolumeName
    }
```

Ergebnis:

```text
C:\ClusterStorage\Volume2
```

Das produktive CSV `Volume2` war online und auf beiden Clusterknoten erreichbar. Es befand sich weder im Wartungsmodus noch im umgeleiteten Zugriffsmodus (*Redirected Access*).

### 2. VM-Konfigurationsdateien und virtuelle Festplatten

```powershell
Get-VM |
    Select-Object Name, State,
        ConfigurationLocation,
        SnapshotFileLocation,
        SmartPagingFilePath
```

```powershell
Get-VM | Get-VMHardDiskDrive |
    Select-Object VMName, Path
```

Alle überprüften Pfade (Konfiguration, Snapshots, Smart Paging, VHDX) verwiesen korrekt auf `C:\ClusterStorage\Volume2`. Es wurden keine veralteten `Volume3`-Pfade in den überprüften VM-Konfigurationen gefunden.

### 3. Checkpoints / AVHDX

Es lagen keine relevanten Hyper-V-Checkpoints vor. Auch eine Suche nach `.avhdx`-Dateien lieferte keine Treffer. Verwaiste Recovery-Checkpoints wurden daher als wahrscheinliche Fehlerursache verworfen.

### 4. Hyper-V-Migrationseinstellungen

Beide Hosts (`HV-NODE01`, `HV-NODE02`) verwendeten folgende Konfiguration:

```text
VirtualMachineMigrationEnabled            : True
VirtualMachineMigrationAuthenticationType : CredSSP
VirtualMachineMigrationPerformanceOption  : Compression
MaximumVirtualMachineMigrations           : 1
UseAnyNetworkForMigration                 : False
```

Credential Guard war auf beiden Hosts deaktiviert.

### 5. Cluster-Netzwerke

| Netzwerk | Subnetz | Funktion |
|----------|---------|----------|
| Clusternetzwerk 1 | `10.0.10.0/24` *(Beispiel)* | `ClusterAndClient` |
| Clusternetzwerk 3 | `10.0.20.0/24` *(Beispiel)* | `None` |

Die Live-Migration war für `Clusternetzwerk 1` freigegeben. Die Clusterparameter `MigrationNetworkOrder` und `MigrationExcludeNetworks` verwiesen korrekt auf die vorhandenen Netzwerke; verwaiste Netzwerk-GUIDs waren nicht vorhanden.

### 6. Quorum

```powershell
Get-ClusterQuorum |
    Format-List *
```

Ergebnis:

```text
Cluster         : HV-CLUSTER01
QuorumResource  : Clusterdatenträger <N>
QuorumType      : Majority
```

Das Quorum lag auf einem separaten 1-GB-Datenträger (kein CSV) und wurde nicht verändert.

### 7. Prüfung der Clusterressource `Virtual Machine Cluster WMI` und `SharedStoragePath`

```powershell
Get-ClusterResource |
    Where-Object {
        $_.ResourceType -like "*WMI*"
    } |
    Format-List Name, ResourceType, State, OwnerNode
```

Ergebnis:

```text
Name         : Virtual Machine Cluster WMI
ResourceType : Virtual Machine Cluster WMI
State        : Online
OwnerNode    : HV-NODE02
```

Parameterabfrage:

```powershell
Get-ClusterResource "Virtual Machine Cluster WMI" |
    Get-ClusterParameter |
    Format-Table Name, Value -AutoSize
```

Relevantes Ergebnis:

```text
ConfigStoreRootPath    C:\ClusterStorage\Volume3\Shared
```

Zusätzliche Prüfung auf Hostcluster-Ebene:

```powershell
Get-VMHostCluster -ClusterName HV-CLUSTER01 |
    Format-List ClusterName, SharedStoragePath
```

Ergebnis:

```text
ClusterName       : HV-CLUSTER01
SharedStoragePath : C:\ClusterStorage\Volume3\Shared
```

Damit war eindeutig nachgewiesen, dass die Hyper-V-Clusterkonfiguration weiterhin auf das entfernte CSV `C:\ClusterStorage\Volume3\Shared` verwies.

---

## Ursache

### Dokumentierte technische Fakten vs. Schlussfolgerung aus diesem Fehlerfall

**Dokumentierte technische Fakten (Microsoft / Veeam / Community-Quellen):**

- **`ConfigStoreRootPath`** ist ein Parameter der Clusterressource `Virtual Machine Cluster WMI` und dient als zentraler Ablagepfad für clusterweite Konfigurations- und Metadaten (u. a. genutzt von Backup-Software wie **Veeam Backup & Replication** bei VHD-Sets / Shared Virtual Disks bzw. VM-Gruppen- und Sammlungsmetadaten).
- **`SharedStoragePath`** auf `Get-VMHostCluster` spiegelt denselben clusterweiten Speicherpfad für die Hyper-V-Hostcluster-Verwaltung wider.
- Laut **Microsoft KB 4488568** (*Can't change the ConfigStoreRootPath value of a Hyper-V cluster*) kann ein einmal gesetzter `ConfigStoreRootPath` **nicht** nachträglich über die reguläre Schnittstelle (`Set-ClusterParameter` / `Set-VMHostCluster`) geändert werden, da interne Komponenten diesen Pfad zwischenspeichern bzw. voraussetzen. Auch die direkte Bearbeitung der Clusterregistrierung wird von Microsoft **nicht unterstützt**.

**Schlussfolgerungen aus dem konkreten Fehlerfall `HV-CLUSTER01`:**

- **Zusammenhang mit der Sammlungsregistrierung:** Während der Live-Migration prüft VMMS den Zugriff auf die Sammlungsregistrierung im Kontext dieses globalen Konfigurationsspeichers (`C:\ClusterStorage\Volume3\Shared`). Fehlt der zugrunde liegende CSV-Pfad, scheitert diese Prüfung mit `0x80070002` (Ereignis-ID `21066`).
- **Warum die eigentlichen VM-Dateien trotzdem erreichbar bleiben:** Die laufenden VMs referenzieren für ihre `.vmcx`-/`vhdx`-Dateien direkt das produktive CSV `C:\ClusterStorage\Volume2`. Deshalb liefen alle VMs auf ihren Hosts weiter stabil.
- **Warum alle VMs (auch neue Test-VMs) betroffen waren:** `ConfigStoreRootPath` bzw. `SharedStoragePath` ist eine **clusterweite** Einstellung und nicht an einzelne VMs gebunden. Daher schlug die Prüfung selbst für frisch angelegte Test-VMs (`LM-Test`, `TempTestServer`) fehl.

### Warum die direkte Korrektur fehlschlug

Versuch 1 über `Set-VMHostCluster`:

```powershell
Set-VMHostCluster -ClusterName HV-CLUSTER01 `
    -SharedStoragePath "C:\ClusterStorage\Volume2\Shared"
```

Fehlermeldung:

```text
HRESULT 0x80070032
Die Anforderung wird nicht unterstützt.
```

Versuch 2 über `Set-ClusterParameter`:

```powershell
$Resource = Get-ClusterResource "Virtual Machine Cluster WMI"

$Resource | Set-ClusterParameter `
    -Name ConfigStoreRootPath `
    -Value "C:\ClusterStorage\Volume2\Shared"
```

Fehlermeldung:

```text
Geänderte Eigenschaften für
"Virtual Machine Cluster WMI"
können nicht gespeichert werden.

Die Anforderung wird nicht unterstützt.
```

Beide Versuche bestätigen das von Microsoft in **KB 4488568** dokumentierte Verhalten.

---

## Erfolgreicher Workaround (Praxiserfahrung aus `HV-CLUSTER01`)

> **Einordnung:** Dieser Lösungsweg ist ein **in der Produktivumgebung `HV-CLUSTER01` erfolgreich getesteter Workaround**, der das Fehlen des erwarteten Speicherpfads minimalinvasiv behebt. Er stellt **keine** pauschale offizielle Microsoft-Standardlösung zur Umstellung des `ConfigStoreRootPath` dar, verbleibt jedoch vollständig innerhalb unterstützter Standardfunktionen (Bereitstellung einer LUN und Einbindung als CSV).
> {.is-warning}

Da `ConfigStoreRootPath` nicht auf `Volume2` umgestellt werden konnte, wurde der fehlende Speicherpfad wiederhergestellt:

1. Auf der aktuellen **NetApp** wurde eine zusätzliche LUN bereitgestellt:
   - **Größe:** `10 GB`
   - **Dateisystem:** `NTFS`
   - **Verwendung:** Cluster Shared Volume (CSV)
2. Die LUN wurde beiden Clusterknoten (`HV-NODE01`, `HV-NODE02`) zugewiesen und als zusätzliches CSV in den Failovercluster aufgenommen.
3. Das CSV wurde exakt unter dem ursprünglich erwarteten Pfad eingebunden:
   ```text
   C:\ClusterStorage\Volume3
   ```
4. Anschließend wurde das benötigte Verzeichnis erstellt:
   ```text
   C:\ClusterStorage\Volume3\Shared
   ```

**Was dabei ausdrücklich nicht erforderlich war:**

- kein Umbenennen des produktiven `Volume2`,
- kein erneutes Verschieben der produktiven VM-Dateien,
- keine manuelle Bearbeitung der Clusterdatenbank (`CLUSDB`),
- keine Änderung am Quorum-Datenträger (`Clusterdatenträger <N>`),
- kein Neuaufbau des gesamten Clusters.

---

## Überprüfung der Lösung

### Pfadzugriff auf beiden Clusterknoten prüfen

```powershell
Invoke-Command -ComputerName HV-NODE01,HV-NODE02 -ScriptBlock {
    Test-Path "C:\ClusterStorage\Volume3\Shared"
}
```

Erwartetes Ergebnis:

```text
True
True
```

### Funktionstest

- Live-Migrationen von Test- und Produktiv-VMs zwischen `HV-NODE01` und `HV-NODE02` in **beide Richtungen** durchführen.
- Ereignisprotokolle `Microsoft-Windows-Hyper-V-VMMS-Admin` und `Microsoft-Windows-Hyper-V-VMMS-Operational` auf erneute Ereignisse `21066`, `21024` oder `1106` prüfen.
- Status der Clusterressource `Virtual Machine Cluster WMI` und aller CSVs kontrollieren.

**Ergebnis in `HV-CLUSTER01`:** Nach Wiederherstellung von `C:\ClusterStorage\Volume3\Shared` funktionierten Live-Migrationen wieder fehlerfrei.

---

## Dauerhafte und unterstützte Alternativen (Stand Windows Server 2025)

Eine Recherche anhand aktueller Microsoft-Dokumentation und bekannter Fachquellen ergibt für **Windows Server 2025** folgendes Bild:

### Einordnung der Lösungswege

| Vorgehensweise | Status / Support | Bewertung |
|----------------|------------------|-----------|
| **Neuer Clusteraufbau / Migration in neuen Cluster** (ohne Übernahme des alten `ConfigStoreRootPath`) | **Offiziell unterstützt** | Einziger vollständig sauberer Weg, um eine dauerhafte Alt-Abhängigkeit ohne Workaround loszuwerden |
| **Kleines Platzhalter-CSV unter dem alten Pfad bereitstellen** (wie in `HV-CLUSTER01` umgesetzt) | **Dokumentierter Praxis-Workaround** (nutzt ausschließlich unterstützte CSV-/Speicherfunktionen) | Sehr geringes Risiko, keine Downtime für VMs, keine Manipulation von `CLUSDB` |
| **Direktes Ändern/Löschen von `ConfigStoreRootPath` über PowerShell** (`Set-ClusterParameter` / `Set-VMHostCluster`) | **Technisch blockiert** (nicht möglich, `0x80070032` / KB 4488568) | Schlägt erwartungsgemäß fehl |
| **Manuelles Bearbeiten von `CLUSDB` / Cluster-Registry** | **Nicht von Microsoft unterstützt** (nur als Community-Hack beschrieben) | **Nicht** als reguläre Reparaturanleitung empfohlen; Risiko für Clusterkonsistenz und Supportverlust |

### Bewertung einzelner Fragen für Windows Server 2025

- **Gilt Microsoft KB 4488568 weiterhin für Windows Server 2025?**
  **Ja.** Der konkrete Fehlerfall trat auf **Windows Server 2025 Datacenter (Build 26100)** mit exakt demselben Fehlerbild (`0x80070032` beim Änderungsversuch) auf. Es ist **kein** offizielles Microsoft-Cmdlet oder unterstütztes Verfahren dokumentiert, mit dem sich ein einmal gesetzter `ConfigStoreRootPath` in Windows Server 2025 nachträglich ändern, leeren oder neu initialisieren lässt.
- **Ist eine unterstützte Neuerstellung der Ressource `Virtual Machine Cluster WMI` dokumentiert?**
  Microsoft dokumentiert **kein** unterstütztes Verfahren, um allein die Ressource `Virtual Machine Cluster WMI` zu löschen und neu zu erzeugen, um den `ConfigStoreRootPath` zurückzusetzen.
- **Gibt es ein offizielles Reparaturverfahren ohne Cluster-Neuaufbau?**
  **Nein.** Soweit öffentlich dokumentiert, bietet Microsoft kein unterstütztes In-Place-Reset-Verfahren für einen gesetzten `ConfigStoreRootPath` an. In kritischen Sonderfällen bleibt allenfalls die Rücksprache mit dem Microsoft-Support vor Eingriffen.
- **Cluster-Neuaufbau als langfristige Alternative:**
  - *Voraussetzungen & Schritte:* Neuer Cluster (oder geplante Wartungsphase), vollständige Sicherung/Dokumentation von Clusterrollen, Netzwerken, CSVs, VM-Konfigurationen und Veeam-Jobzuordnungen; anschließendes geplantes Evakuieren/Neuaufbauen bzw. Migrieren der VMs in den neuen Cluster. Ein etwaiger `ConfigStoreRootPath` sollte erst auf dem **endgültigen** Ziel-CSV gesetzt werden.
  - *Auswirkungen:* Hoher Planungsaufwand, potenzielle Downtime bzw. temporäre Verlustphase der Hochverfügbarkeit während der Umstellung sowie Anpassungsbedarf in Backup-Software (z. B. Veeam-Job-Mapping/Rescan).
- **Empfehlung für `HV-CLUSTER01`:**
  Angesichts des stabil funktionierenden **10-GB-CSV-Workarounds** auf der neuen NetApp ist ein sofortiger Neuaufbau des Clusters in der Regel **nicht verhältnismäßig**. Die sauberere Option wäre, den Pfad erst beim nächsten ohnehin geplanten **Cluster-Neuaufbau oder Betriebssystem-Generationswechsel** aufzugeben.

---

## Risiken und Einschränkungen

- **Dauerhafte Pfadbindung:** Solange `C:\ClusterStorage\Volume3` existiert, darf diese 10-GB-LUN nicht versehentlich entfernt oder umbenannt werden — andernfalls tritt Fehler `21066` / `0x80070002` sofort wieder auf.
- **Dokumentationspflicht:** Die kleine `Volume3`-LUN kann von anderen Administratoren leicht als „leer“ oder „ungenutzt“ fehlinterpretiert werden. Sie sollte in der NetApp-, CSV- und Cluster-Dokumentation klar als **Pfad-Abhängigkeit für `ConfigStoreRootPath`** gekennzeichnet werden.
- **Backup-Integration (Veeam):** Falls Backup-Software `ConfigStoreRootPath` nutzt (z. B. bei Shared Virtual Disks / VHD-Sets), müssen Änderungen am CSV oder ein späterer Cluster-Neuaufbau immer gemeinsam mit dem Backup-System geprüft werden.
- **Keine CLUSDB-Eingriffe:** Eine direkte Bearbeitung von `C:\Windows\Cluster\CLUSDB` (im Netz teilweise als Community-Verfahren beschrieben) ist von Microsoft **nicht unterstützt** und sollte in produktiven Clustern vermieden werden.

---

## Prävention bei zukünftigen NetApp-Migrationen

### Vor der Migration

Den aktuellen Zustand der Cluster-Speicherreferenzen vollständig auslesen und dokumentieren:

```powershell
Get-VMHostCluster -ClusterName HV-CLUSTER01 |
    Format-List *

Get-ClusterResource "Virtual Machine Cluster WMI" |
    Get-ClusterParameter

Get-ClusterSharedVolume
```

### Während der Migration

- Prüfen, ob interne Clusterreferenzen (`ConfigStoreRootPath`, `SharedStoragePath`) auf **alte CSVs** zeigen.
- Den `ConfigStoreRootPath` **zwingend kontrollieren**, bevor alte NetApp-LUNs getrennt oder gelöscht werden.
- Falls das alte CSV entfernt werden soll und `ConfigStoreRootPath` darauf verweist: bereits vor der Abschaltung klären, ob ein gleichnamiges Ziel-CSV (z. B. kleine 10-GB-LUN) bereitgestellt oder ein Cluster-Neuaufbau eingeplant wird.
- Live-Migrationen zwischen den Clusterknoten testen.
- Abhängigkeiten von **Veeam Backup & Replication** und anderer Backup-Software berücksichtigen.
- **Quorum-Datenträger** und **CSVs** strikt getrennt betrachten und dokumentieren.

### Nach der Migration

- CSV-Pfade (`C:\ClusterStorage\...`) auf **allen** Clusterknoten überprüfen.
- Live-Migrationen in **beide Richtungen** testen.
- Ereignisprotokolle (`Microsoft-Windows-Hyper-V-VMMS-Admin` und `...-Operational`) auf Fehler prüfen.
- Die aktualisierte Clusterkonfiguration dokumentieren.
- Alte LUNs erst **nach** erfolgreicher vollständiger Validierung entfernen.

---

## Quellen

- **Microsoft Learn (KB 4488568):** *Can't change the ConfigStoreRootPath value of a Hyper-V cluster* — [https://learn.microsoft.com/en-us/troubleshoot/windows-server/virtualization/cannot-change-configstorerootpath-value-hyperv-cluster](https://learn.microsoft.com/en-us/troubleshoot/windows-server/virtualization/cannot-change-configstorerootpath-value-hyperv-cluster)
- **Microsoft Learn:** *Hyper-V Live Migration Troubleshooting* — [https://learn.microsoft.com/en-us/troubleshoot/windows-server/virtualization/hyper-v-virtual-machine-live-migration](https://learn.microsoft.com/en-us/troubleshoot/windows-server/virtualization/hyper-v-virtual-machine-live-migration)
- **Praxisbericht (Community):** *Live Migration Fails due to non-existent SharedStoragePath or ConfigStoreRootPath* — [https://blog.workinghardinit.work/2018/09/27/live-migration-fails-due-to-non-existent-sharedstoragepath-or-configstorerootpath/](https://blog.workinghardinit.work/2018/09/27/live-migration-fails-due-to-non-existent-sharedstoragepath-or-configstorerootpath/)
- **Praxisbericht (Community):** *Unable to live migrate VMs, ConfigStoreRootPath* — [https://www.em-soft.si/myblog/elvis/?p=961](https://www.em-soft.si/myblog/elvis/?p=961)
