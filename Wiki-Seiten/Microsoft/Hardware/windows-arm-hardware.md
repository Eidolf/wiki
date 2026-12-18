---
title: Windows ARM Hardware
description: Praxiswissen zu Windows on ARM – x86/x64-Emulation (Prism), Erkennung nativer ARM64-Apps, lokale KI auf der NPU mit Microsoft-Tools sowie Datenschutz bei lokalen Modellen.
published: true
date: 2026-12-18T17:38:26.878Z
tags: datenschutz, windows, arm, arm64, snapdragon, npu, foundry-local, ki
editor: markdown
dateCreated: 2026-12-18T17:35:50.945Z
---

# Windows ARM Hardware

Diese Seite sammelt Praxiswissen, Hinweise und Anleitungen rund um **Windows-auf-ARM-Geräte** (z. B. Notebooks mit Qualcomm Snapdragon X / Hexagon NPU) – von App-Kompatibilität über die Prüfung nativer ARM64-Anwendungen bis hin zu lokalen KI-Modellen auf der NPU.

---

## Inhaltsverzeichnis

1. [Orientierung: RAM- & NPU-Klassen für lokale KI](#orientierung-ram--&-npu-klassen-fur-lokale-ki)
2. [Welche x86/x64-Apps laufen auf Windows ARM?](#welche-x86x64-apps-laufen-auf-windows-arm)
3. [Native ARM64-Apps vs. emulierte Apps erkennen](#native-arm64-apps-vs-emulierte-apps-erkennen)
4. [Lokale KI auf der NPU mit offiziellen Microsoft-Tools](#lokale-ki-auf-der-npu-mit-offiziellen-microsoft-tools)
5. [Datenschutz & Modellauswahl bei lokalen KI-Modellen](#datenschutz-&-modellauswahl-bei-lokalen-ki-modellen)

---

## Orientierung: RAM- & NPU-Klassen für lokale KI

| Arbeitsspeicher | Empfohlene Modellgröße (lokal / quantisiert) | Typischer Einsatzzweck |
| --- | --- | --- |
| 16 GB RAM | 1B – 4B (z. B. kompakte Small Language Models) | Kurze Texte, Zusammenfassungen, einfache Assistenz |
| 32 GB RAM | 7B – 8B (komfortabel auf NPU mit QNN) | Chat, Coding-Assistenz, längere Kontexte, mehrere parallele Apps |
| 64 GB+ RAM | 14B+ (je nach Verfügbarkeit optimierter QNN-Builds) | Komplexere lokale Aufgaben, größere Kontextfenster |

---

## Welche x86/x64-Apps laufen auf Windows ARM?

Auf einem Windows-ARM-Rechner (z. B. mit Qualcomm Snapdragon X) gibt es **keine feste Whitelist** einzelner x86-Apps – entscheidend ist, was die Emulationsschicht unterstützt. Unter **Windows 11 (ab 24H2 / 25H2)** übernimmt die integrierte **Prism-Emulation** im Hintergrund die Übersetzung von 32-Bit- (`x86`) und 64-Bit-Programmen (`x64`).

### Was in der Praxis gut funktioniert

- **Klassische Desktop- und Office-Programme (Win32):** Viele x86/x64-Tools lassen sich installieren und starten, solange sie keine tiefen Systemeingriffe benötigen.
- **Kreativ- und Audio-Software (teilweise):** Neuere Prism-Updates unterstützen zusätzliche Befehlssatzerweiterungen wie `AVX`/`AVX2`, wodurch auch anspruchsvollere x86-Anwendungen deutlich besser laufen als früher (z. B. Ableton Live 12).
- **Spiele über Launcher:** Über die Xbox-App und emulierte PC-Spiele funktioniert inzwischen ein großer Teil des Katalogs, einzelne Titel können jedoch weiterhin Probleme machen.

### Was meist scheitert oder blockiert wird

- **Treiber und Kernel-nahe Software:** Die Emulation deckt nur **Benutzermodus-Code** ab – keine Kernel-Treiber. Typische Stolpersteine sind:
  - bestimmte Anti-Cheat-Systeme,
  - VPN- und Netzwerktreiber ohne ARM64-Version,
  - Virtualisierungs-Software wie VirtualBox (sofern keine ARM-Variante verfügbar ist).
- **Künstlich blockierte Installer:** Einige Hersteller (z. B. bei bestimmten Creative-Cloud-Komponenten) sperren die Installation auf ARM-Systemen, auch wenn sie technisch möglich wäre.

### Wann man besser zur nativen ARM64-Version greift

Selbst wenn eine x86-App installierbar ist, kostet Emulation **Akkulaufzeit und Leistung**. Wo verfügbar, sollte daher immer die native ARM64-Fassung genutzt werden – etwa bei Browsern, Kommunikationstools oder Kreativ-Apps wie:

- Photoshop, Lightroom
- Blender, Affinity, DaVinci Resolve

Weiterführende Informationen:
- Microsoft FAQ zu Windows-ARM-PCs
- Microsoft Learn Dokumentation zur Emulation auf ARM

---

## Native ARM64-Apps vs. emulierte Apps erkennen

Am schnellsten lässt sich das direkt im **Windows Task-Manager** über die Spalte **Architektur** prüfen.

### Schritt-für-Schritt im Task-Manager

1. Gewünschte App starten.
2. Task-Manager mit `Strg + Umschalt + Esc` öffnen.
3. Links auf **Details** wechseln.
4. Rechtsklick auf eine Spaltenüberschrift (z. B. *Name* oder *Status*) → **Spalten auswählen**.
5. Haken bei **Architektur** setzen *(wichtig: nicht „Plattform“, dort steht meist nur pauschal „64 Bit“ oder „32 Bit“)*.

### Bedeutung der Anzeige

| Wert in „Architektur“ | Bedeutung |
| --- | --- |
| `ARM64` | Die App läuft vollständig **nativ** auf dem ARM-Chip. |
| `ARM64 (x64-kompatibel)` | **Hybrid-Modus (Arm64EC):** Haupt-App läuft nativ, kann aber x64-Plugins oder -Erweiterungen emuliert nachladen. |
| `x64` oder `x86` | Die App wird über die **Prism-Emulation** ausgeführt. |

### Vorab-Check ohne Installation

Vor dem Download lässt sich über die Kompatibilitätsdatenbank **Works on WoA** (Linaro/Arm) prüfen, ob eine native ARM64-Version existiert oder Emulation nötig ist.

---

## Lokale KI auf der NPU mit offiziellen Microsoft-Tools

Für den Einstieg mit offiziellen Microsoft-Tools auf Windows-ARM-Geräten mit **Qualcomm Hexagon NPU** ist **Microsoft Foundry Local** in Kombination mit dem **AI Toolkit für Visual Studio Code** der empfohlene Weg.

Während viele Standard-Tools (z. B. Ollama) unter Windows on ARM häufig nur CPU oder iGPU nutzen, routet **Microsoft Foundry Local** speziell vorkompilierte **QNN-Modelle** (Qualcomm Neural Network) direkt auf die NPU.

### 1. Vorbereitung: System & Treiber prüfen

- **Windows-Version:** Mindestens Windows 11 **24H2** (oder neuer) inkl. aktueller Windows-Updates, über die auch die Qualcomm Hexagon NPU-Treiber ausgeliefert werden.
- **Task-Manager-Check:** `Strg + Umschalt + Esc` → Tab **Leistung** → prüfen, ob die **NPU** separat aufgeführt wird. So lässt sich später live kontrollieren, ob ein Modell tatsächlich auf der NPU rechnet.

### 2. Schnellster Einstieg über das Terminal (Microsoft Foundry Local)

1. **Foundry Local installieren** (Windows Terminal / PowerShell):
   ```powershell
   winget install Microsoft.FoundryLocal
   ```
2. **Verfügbare NPU-Modelle auflisten:**
   ```powershell
   foundry model list
   ```
   *Tipp:* Mit 32 GB RAM laufen 7B- bis 8B-Modelle (z. B. `phi-4-mini`, `qwen2.5-7b`, `qwen2.5-coder-7b` oder `deepseek-r1-distill-qwen-7b`) flüssig auf der NPU. Zur Auswahl unter Datenschutz-Gesichtspunkten siehe den Abschnitt [Datenschutz & Modellauswahl](#datenschutz--modellauswahl-bei-lokalen-ki-modellen).
3. **Modell direkt auf der NPU starten:**
   ```powershell
   foundry model run phi-4-mini
   ```
   *(Im Task-Manager unter „NPU“ ist beim Generieren der Antworten direkt die Auslastung sichtbar.)*
4. **Lokalen OpenAI-kompatiblen Server nutzen:**
   ```powershell
   foundry service status
   ```
   Die angezeigte lokale Adresse (z. B. `http://127.0.0.1:5273/v1`) lässt sich in Tools wie **Continue** (für VS Code) oder **AnythingLLM** als lokaler Endpunkt eintragen.

### 3. Grafische Oberfläche: AI Toolkit für VS Code

1. **Visual Studio Code** in der nativen **ARM64-Version** installieren.
2. Im Erweiterungs-Tab **AI Toolkit for Visual Studio Code** (von Microsoft) installieren.
3. Das Toolkit in der linken Seitenleiste öffnen → **Models > Catalogs**.
4. Bei **Model type** den Filter auf **`Local run w/ NPU`** setzen.
5. Gewünschtes Modell herunterladen und über **Try in Playground** direkt lokal auf der NPU testen.

### 4. Für eigene Apps: Windows ML & ONNX Runtime (QNN)

- **Windows ML (Windows App SDK):** Offizielle Windows-API, die KI-Workloads herstellerunabhängig auf die NPU verteilt (unter Qualcomm über den QNN Execution Provider).
- **Python (ARM64):** Mit einer nativen ARM64-Installation von Python (`3.11` bis `3.13`) sowie den Paketen `onnxruntime-qnn` und `foundry-local-sdk` lassen sich Modelle direkt aus Skripten heraus auf der Hexagon NPU ausführen.

---

## Datenschutz & Modellauswahl bei lokalen KI-Modellen

Ein häufiger Punkt bei der Auswahl lokaler Modelle ist die Frage, ob Daten an bestimmte Hersteller oder Länder abfließen können.

### Grundprinzip: Lokal ≠ Cloud

- Bei **rein lokaler Ausführung** (z. B. über **Foundry Local** oder **ONNX Runtime** auf der NPU) sind die Modelle reine Gewichtsdateien auf dem lokalen Datenträger. **Prompts und Antworten verlassen das Gerät technisch nicht** – ein lokales Modell kann von sich aus keine Daten nach Hause senden.
- **Wichtiger ist die Software drumherum:** Nicht das Modell selbst, sondern Werkzeuge wie CLI-Clients, Editoren (z. B. VS Code + Erweiterungen) oder Cloud-Fallback-Funktionen können **Telemetrie** senden. In sensiblen Umgebungen sollten daher:
  - Telemetrie-Einstellungen der genutzten Tools geprüft/deaktiviert werden,
  - sichergestellt werden, dass wirklich ein lokaler Endpunkt (`127.0.0.1`) statt einer Cloud-API genutzt wird,
  - bei Bedarf Offline-Tests oder Firewall-Regeln eingesetzt werden.

### Modellfamilien nach Herkunft & Compliance

Auch wenn lokal keine Daten übertragen werden, bevorzugen viele Unternehmen und Behörden aus Compliance- oder Vertrauensgründen Modelle aus der **EU** oder von etablierten **US-Anbietern** mit offenen Lizenzen:

| Modellfamilie | Hersteller / Herkunft | Lizenz (Open Weights) | Hinweis für Datenschutz / Compliance |
| --- | --- | --- | --- |
| **Mistral** (z. B. Mistral 7B / Small) | Mistral AI (**Frankreich / EU**) | Apache-2.0 *(Basismodelle)* | Häufig bevorzugte Wahl bei EU-/DSGVO-Sensibilität |
| **Phi** (z. B. `Phi-4`, `Phi-4-mini`) | Microsoft (**USA**) | MIT | Sehr kompakt, speziell für Windows/NPU gut optimiert, freizügige Lizenz |
| **Gemma** | Google (**USA**) | Gemma-Lizenz | Gute kompakte Modelle für lokale Nutzung |
| **Llama** | Meta (**USA**) | Llama Community License | Weit verbreitet, große Community, eigene Lizenzbedingungen beachten |
| **Qwen / DeepSeek** | Alibaba / DeepSeek (**China**) | Apache-2.0 / MIT *(modellabhängig)* | Technisch oft sehr stark (insb. Coding), in manchen Organisationen aber per Richtlinie ausgeschlossen |

> **Praxis-Tipp:** Wer sowohl starke NPU-Unterstützung in Microsoft-Tools als auch eine unkomplizierte Lizenz und klare Herkunft sucht, fährt lokal oft am besten mit **Microsoft Phi** (z. B. `Phi-4-mini`) oder **Mistral** (sofern im jeweiligen Katalog als QNN-/NPU-Build verfügbar).
