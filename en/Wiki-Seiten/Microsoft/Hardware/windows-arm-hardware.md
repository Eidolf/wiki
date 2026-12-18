---
title: Windows ARM Hardware
description: Practical guide to Windows on ARM – x86/x64 emulation (Prism), identifying native ARM64 apps, local AI on the NPU with Microsoft tools, and privacy considerations for local models.
published: true
date: 2026-12-18T17:31:28.000Z
tags: windows, arm, arm64, snapdragon, npu, foundry-local, ai, privacy
editor: markdown
dateCreated: 2026-12-18T17:31:28.000Z
---

# Windows ARM Hardware

This page collects practical knowledge, notes, and guides for **Windows on ARM devices** (e.g., laptops with Qualcomm Snapdragon X / Hexagon NPU) – from app compatibility and checking native ARM64 binaries to running local AI models on the NPU.

---

## Table of Contents

1. [Overview: RAM & NPU Classes for Local AI](#overview-ram--npu-classes-for-local-ai)
2. [Which x86/x64 Apps Run on Windows ARM?](#which-x86x64-apps-run-on-windows-arm)
3. [How to Identify Native ARM64 vs. Emulated Apps](#how-to-identify-native-arm64-vs-emulated-apps)
4. [Local AI on the NPU with Official Microsoft Tools](#local-ai-on-the-npu-with-official-microsoft-tools)
5. [Privacy & Model Selection for Local AI Models](#privacy--model-selection-for-local-ai-models)

---

## Overview: RAM & NPU Classes for Local AI

| Memory (RAM) | Recommended Model Size (local / quantized) | Typical Use Case |
| --- | --- | --- |
| 16 GB RAM | 1B – 4B (e.g., compact Small Language Models) | Short texts, summaries, basic assistance |
| 32 GB RAM | 7B – 8B (smooth on NPU via QNN) | Chat, coding assistance, longer contexts, parallel apps |
| 64 GB+ RAM | 14B+ (depending on available QNN-optimized builds) | More complex local workloads, larger context windows |

---

## Which x86/x64 Apps Run on Windows ARM?

On a Windows ARM PC (e.g., with Qualcomm Snapdragon X), there is **no fixed whitelist** of supported x86 apps – compatibility depends on what the emulation layer supports. On **Windows 11 (24H2 / 25H2 and newer)**, the built-in **Prism emulation** translates 32-bit (`x86`) and 64-bit (`x64`) programs transparently in the background.

### What Works Well in Practice

- **Classic desktop and office apps (Win32):** Most x86/x64 tools install and run fine as long as they do not require deep system-level access.
- **Creative and audio software (partially):** Newer Prism updates support instruction set extensions like `AVX`/`AVX2`, allowing more demanding x86 applications to run than before (e.g., Ableton Live 12).
- **Games via launchers:** Through the Xbox app and emulated PC games, a large portion of the catalog now works, although individual titles may still run into issues.

### What Usually Fails or Gets Blocked

- **Drivers and kernel-level software:** Emulation only covers **user-mode code** – not kernel drivers. Common blockers include:
  - certain anti-cheat systems,
  - VPN and network drivers without an ARM64 build,
  - virtualization software such as VirtualBox (when no ARM version is available).
- **Artificially blocked installers:** Some vendors (e.g., certain Creative Cloud components) block installation on ARM systems even if running them would be technically feasible.

### When to Prefer Native ARM64 Versions

Even when an x86 app installs and runs, emulation costs **battery life and performance**. Whenever available, prefer the native ARM64 version – for example, for browsers, communication apps, or creative tools such as:

- Photoshop, Lightroom
- Blender, Affinity, DaVinci Resolve

Further reading:
- Microsoft FAQ for Windows ARM PCs
- Microsoft Learn documentation on emulation on ARM

---

## How to Identify Native ARM64 vs. Emulated Apps

The fastest way to check is directly in the **Windows Task Manager** using the **Architecture** column.

### Step-by-Step in Task Manager

1. Launch the app you want to check.
2. Open Task Manager with `Ctrl + Shift + Esc`.
3. Switch to the **Details** tab on the left.
4. Right-click any column header (e.g., *Name* or *Status*) → **Select columns**.
5. Check **Architecture** *(important: do not use "Platform", as it usually only shows "64-bit" or "32-bit")*.

### How to Read the Value

| Value in "Architecture" | Meaning |
| --- | --- |
| `ARM64` | The app runs fully **natively** on the ARM chip. |
| `ARM64 (x64-compatible)` | **Hybrid mode (Arm64EC):** the main app runs natively, but can load x64 plugins or extensions via emulation. |
| `x64` or `x86` | The app runs via **Prism emulation**. |

### Pre-Check Without Installing

Before downloading an app, you can check the **Works on WoA** compatibility database (by Linaro/Arm) to see whether a native ARM64 build exists or emulation is required.

---

## Local AI on the NPU with Official Microsoft Tools

For getting started with official Microsoft tools on Windows ARM devices with a **Qualcomm Hexagon NPU**, **Microsoft Foundry Local** combined with the **AI Toolkit for Visual Studio Code** is the recommended path.

While many standard tools (e.g., Ollama) often fall back to the CPU or iGPU on Windows on ARM, **Microsoft Foundry Local** routes precompiled **QNN models** (Qualcomm Neural Network) directly to the NPU.

### 1. Preparation: Check System & Drivers

- **Windows version:** At least Windows 11 **24H2** (or newer) with current Windows Updates, which also deliver the Qualcomm Hexagon NPU drivers.
- **Task Manager check:** Press `Ctrl + Shift + Esc` → **Performance** tab → confirm that the **NPU** is listed separately. This also lets you verify live NPU utilization later.

### 2. Fastest Start via Terminal (Microsoft Foundry Local)

1. **Install Foundry Local** (Windows Terminal / PowerShell):
   ```powershell
   winget install Microsoft.FoundryLocal
   ```
2. **List available NPU models:**
   ```powershell
   foundry model list
   ```
   *Tip:* With 32 GB RAM, 7B to 8B models (e.g., `phi-4-mini`, `qwen2.5-7b`, `qwen2.5-coder-7b`, or `deepseek-r1-distill-qwen-7b`) run smoothly on the NPU. For origin and compliance considerations, see [Privacy & Model Selection](#privacy--model-selection-for-local-ai-models).
3. **Run a model directly on the NPU:**
   ```powershell
   foundry model run phi-4-mini
   ```
   *(While generating responses, you can observe live load on the NPU in Task Manager.)*
4. **Use as a local OpenAI-compatible server:**
   ```powershell
   foundry service status
   ```
   The displayed local endpoint (e.g., `http://127.0.0.1:5273/v1`) can be configured in tools like **Continue** (for VS Code) or **AnythingLLM**.

### 3. Graphical UI: AI Toolkit for VS Code

1. Install **Visual Studio Code** (native **ARM64** build).
2. Open the Extensions tab and install **AI Toolkit for Visual Studio Code** (by Microsoft).
3. Open the toolkit in the left sidebar → **Models > Catalogs**.
4. Set the **Model type** filter to **`Local run w/ NPU`**.
5. Download your preferred model and click **Try in Playground** to run it locally on the NPU.

### 4. For Custom Apps: Windows ML & ONNX Runtime (QNN)

- **Windows ML (Windows App SDK):** Official Windows API that dispatches AI workloads to the NPU in a hardware-agnostic way (using the QNN Execution Provider on Qualcomm).
- **Python (ARM64):** Use a native ARM64 installation of Python (`3.11` to `3.13`) together with `onnxruntime-qnn` and `foundry-local-sdk` to execute models directly on the Hexagon NPU from your scripts.

---

## Privacy & Model Selection for Local AI Models

A common question when choosing local models is whether data can be sent to specific vendors or countries.

### Key Principle: Local ≠ Cloud

- With **purely local execution** (e.g., via **Foundry Local** or **ONNX Runtime** on the NPU), models are simply weight files stored locally on disk. **Prompts and responses technically do not leave the device** – a local model cannot phone home on its own.
- **The surrounding software matters more:** CLI tools, editors (e.g., VS Code + extensions), or accidental cloud fallback features may send **telemetry**. In sensitive environments:
  - review and disable telemetry settings in the tools you use,
  - verify you are targeting a local endpoint (`127.0.0.1`) rather than a cloud API,
  - test offline or apply firewall rules if needed.

### Model Families by Origin & Compliance

Even when no data leaves the device at runtime, many organizations and public institutions prefer models from the **EU** or established **US vendors** with open licenses for compliance or trust reasons:

| Model Family | Vendor / Origin | License (Open Weights) | Privacy / Compliance Note |
| --- | --- | --- | --- |
| **Mistral** (e.g., Mistral 7B / Small) | Mistral AI (**France / EU**) | Apache-2.0 *(base models)* | Often preferred for EU / GDPR-sensitive environments |
| **Phi** (e.g., `Phi-4`, `Phi-4-mini`) | Microsoft (**USA**) | MIT | Very compact, well-optimized for Windows/NPU, permissive license |
| **Gemma** | Google (**USA**) | Gemma License | Strong compact models for local use |
| **Llama** | Meta (**USA**) | Llama Community License | Widely adopted, large ecosystem, review specific license terms |
| **Qwen / DeepSeek** | Alibaba / DeepSeek (**China**) | Apache-2.0 / MIT *(model-dependent)* | Technically very strong (especially for coding), but restricted by policy in some organizations |

> **Practical tip:** If you want strong NPU support in Microsoft tooling along with a permissive license and clear provenance, **Microsoft Phi** (e.g., `Phi-4-mini`) or **Mistral** (where available as a QNN/NPU build in the catalog) are usually the easiest local defaults.
