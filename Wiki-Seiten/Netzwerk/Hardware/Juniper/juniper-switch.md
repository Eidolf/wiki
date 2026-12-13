---
title: Juniper-Switch
description: Erstzugriff und Passwortwiederherstellung bei Juniper-Switches mit Junos OS
published: true
date: 2026-12-12T11:34:25.060Z
tags: juniper, switch, junos, ex3400
editor: markdown
dateCreated: 2026-12-11T19:23:48.942Z
---

# Juniper-Switch

Diese Seite beschreibt den Erstzugriff auf einen Juniper-EX-Switch mit Junos OS. Einzelheiten zum Bootmenü und zu den Schnittstellen können je nach Modell und Junos-Version abweichen; Besonderheiten des EX3400 sind entsprechend gekennzeichnet.

> Nur an Geräten durchführen, für die eine Berechtigung vorliegt. Der Neustart unterbricht den Netzwerkverkehr. Bei einem Virtual Chassis oder einem produktiven Switch vorher Auswirkungen und Wartungsfenster prüfen.
{.is-warning}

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

# Quellen

* [Juniper: Root-Passwort auf Switches wiederherstellen](https://networkingdocs.hpe.com/documentation/us/en/software/junos/user-access/topics/topic-map/recovering-root-password.html#id-troubleshooting-loss-of-the-root-password)
* [Juniper: Root-Passwort bei aktualisiertem FreeBSD wiederherstellen](https://networkingdocs.hpe.com/documentation/us/en/software/junos/user-access/topics/topic-map/recovering-root-password.html#id-recovering-the-root-password-on-junos-os-with-upgraded-freebsd)
* [Juniper Feature Explorer: Junos mit aktualisiertem FreeBSD](https://apps.juniper.net/feature-explorer/feature/6774)
* [Juniper: EX3400 an Konsole und Managementnetz anschließen](https://networkingdocs.hpe.com/documentation/us/en/hardware/ex3400/topics/topic-map/ex3400-connecting-to-management-device.html)
* [Juniper: EX3400-Gehäuse und Anschlüsse](https://networkingdocs.hpe.com/documentation/us/en/hardware/ex3400/topics/topic-map/ex3400-chassis.html)
* [Juniper: EX3400-Werkskonfiguration und Ersteinrichtung](https://networkingdocs.hpe.com/documentation/us/en/hardware/ex3400/topics/topic-map/ex3400-configuring-junos-os.html)
* [Juniper: HTTPS-Web-Management konfigurieren](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/statement/https-edit-system.html)
* [Juniper: Junos-Prozesse gezielt neu starten](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/command/restart.html)
