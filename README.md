<!-- jeh-hero -->
<div align="center">

# 🔥 Pool Forge — Pool VRAM Across Multiple NVIDIA GPUs for Local LLMs on Windows 11

**Run 32B+ `GGUF` & Hugging Face `Safetensors` Models Across Mixed / Uneven NVIDIA Graphics Cards in One PC — No NVLink Required · PCIe x1 Riser Ready**

[![Open in Microsoft Store](https://img.shields.io/badge/🪟_Open_in_Microsoft_Store-Launch_Store_App-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://apps.microsoft.com/detail/9PD4M5KH2TQC?launch=true&mode=full)
[![Direct Store Installer](https://img.shields.io/badge/Get_from_Microsoft-Direct_Store_Installer-005A9E?style=for-the-badge&logo=microsoft&logoColor=white)](https://get.microsoft.com/installer/download/9PD4M5KH2TQC)
[![Product Page](https://img.shields.io/badge/Official_Site-jehorizon.com%2Fpoolforge-0ea5e9?style=for-the-badge)](https://jehorizon.com/poolforge/?utm_source=github&utm_medium=referral&utm_campaign=poolforge)
[![Patent Pending](https://img.shields.io/badge/IP-Patent_Pending_(GPU_Workload_Allocation)-f59e0b?style=for-the-badge)](https://jehorizon.com/poolforge/?utm_source=github&utm_medium=referral&utm_campaign=poolforge)
[![License](https://img.shields.io/badge/Software-Proprietary_(30--Day_Free_Trial)-0f172a?style=for-the-badge)](#notice)
[![Discord](https://img.shields.io/badge/Discord-Benchmarks_%26_Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/PtuHZDv5ju)

[**🪟 Open in Microsoft Store App**](https://apps.microsoft.com/detail/9PD4M5KH2TQC?launch=true&mode=full) · [**⚡ Direct Store Launcher**](https://get.microsoft.com/installer/download/9PD4M5KH2TQC) · [**Store Web Listing (`9PD4M5KH2TQC`)**](https://apps.microsoft.com/detail/9PD4M5KH2TQC) · [**Product Overview**](https://jehorizon.com/poolforge/?utm_source=github&utm_medium=referral&utm_campaign=poolforge) · [**Setup Guide**](https://jehorizon.com/help/poolforge/how-to-use/?utm_source=github&utm_medium=referral&utm_campaign=poolforge) · [**FAQ**](docs/faq.md) · [**Features**](docs/features.md)

</div>

> [!IMPORTANT]
> **Proprietary Software · Patent Pending (Pool Forge & J-Link Architecture):** Pool Forge is commercial, **patent-pending** software by **JE Horizon LLC** (not open source). Click **[🪟 Open in Microsoft Store](https://apps.microsoft.com/detail/9PD4M5KH2TQC?launch=true&mode=full)** (or run `Start-Process "ms-windows-store://pdp/?ProductId=9PD4M5KH2TQC"` in PowerShell) to open directly in the Windows 11 Microsoft Store app. This public repository provides technical documentation, verified multi-GPU VRAM split measurements, hardware compatibility notes, screenshots, and issue tracking for builders searching for **how to combine or pool GPU memory across multiple NVIDIA cards for local AI on Windows 11**.

### Why Builders Use Pool Forge to Combine Multi-GPU VRAM

| Common Local-LLM Bottleneck | How Pool Forge Solves It on Windows 11 |
|---|---|
| **"My 32B model (`~19.3 GB`) won't fit on my 16 GB GPU"** | Splits model layers across two or more NVIDIA GPUs in proportion to free VRAM (e.g., **RTX 5070 Ti 16 GB + RTX 5050 8 GB = 24 GB pool** running `Qwen3-32B Q4_K_M` 45/19 layers offline). |
| **"My cards are different generations / uneven VRAM / no NVLink"** | Supports mixed NVIDIA pairings (GTX 10-series through RTX 50-series) passing activations cleanly through host system memory — **no NVLink or SLI bridge needed**. |
| **"My second GPU is on a narrow PCIe x1 slot or riser"** | Works over narrow PCIe links (including **PCIe 3.0 x1 risers**) and includes a built-in **PCIe Slot Speed Checker**. *(Keep models on 1 card when they fit for max tok/s; pool cards to unlock larger models & longer context!)* |
| **"Windows desktop / Chrome / Discord eats VRAM on my primary GPU"** | **Game Mode Offload** moves selected desktop apps to your secondary GPU via Windows graphics preferences with **one-click Undo**. |
| **"I want a local desktop UI without cloud telemetry or CLI flags"** | Runs an offline `127.0.0.1` local service, converts Hugging Face `.safetensors` to `.gguf` once with caching, checks exact VRAM fit *before* loading, and unloads cleanly on Quit. |

```mermaid
flowchart LR
    MODEL["Local .GGUF or HF .Safetensors"] --> FIT["1. Pre-Load VRAM Fit & Context Check"]
    FIT --> SPLIT["2. Proportional Layer Split Across GPUs"]
    SPLIT --> GPU0["Primary NVIDIA GPU (e.g. 16 GB)"]
    SPLIT --> GPU1["Secondary NVIDIA GPU (e.g. 8 GB / PCIe Riser)"]
    GPU0 <-->|"System-Memory Activation Bridge"| GPU1
    GPU0 --> LOCAL["3. Offline 127.0.0.1 Chat & Permissioned PC Tools"]
```

---
<!-- /jeh-hero -->

<p align="center">
  <img src="assets/pool-forge-icon.png" width="140" alt="Pool Forge icon">
</p>

<h1 align="center">Pool Forge by JE Horizon</h1>

<p align="center"><b>Pool the NVIDIA GPUs in your PC and run one local AI model across them.</b></p>

<p align="center">
  <a href="https://jehorizon.com/poolforge/?utm_source=github&utm_medium=referral&utm_campaign=poolforge"><img alt="Product page" src="https://img.shields.io/badge/JE_Horizon-Product_page-0ea5e9?style=flat"></a>
  <img alt="Status: coming soon to the Microsoft Store" src="https://img.shields.io/badge/status-coming%20soon%20to%20the%20Microsoft%20Store-orange">
  <img alt="Platform: Windows 11" src="https://img.shields.io/badge/platform-Windows%2011-0078D4">
</p>

**Product page:** [jehorizon.com/poolforge](https://jehorizon.com/poolforge/?utm_source=github&utm_medium=referral&utm_campaign=poolforge)  
**Company site:** [jehorizon.com](https://jehorizon.com/?utm_source=github&utm_medium=referral&utm_campaign=poolforge)

**Community:** [Join the JE Horizon Discord][je-horizon-discord] for questions, benchmarks, and early access.

![Pool Forge pooling a 32B model across two graphics cards](screenshots/01-hero-32b-pooled.png)

## Status

Pool Forge 1.0 for Windows 11 is **in Microsoft Store certification and coming soon to the Microsoft Store**. It is not live yet. The [product page](https://jehorizon.com/poolforge/?utm_source=github&utm_medium=referral&utm_campaign=poolforge) has the latest status. A free 30-day trial is offered.

## Notice

This repository is a **public information page only**. It holds documentation and screenshots. It contains no source code, binaries, installers or model files. Pool Forge is proprietary software and is not distributed here.

## What Pool Forge does

Pool Forge pools the NVIDIA GPUs in one PC into shared AI memory and runs a single local language model across them. It runs on one card as well; pooling is for going bigger.

1. **Plans.** Checks free memory on each card and refuses loads that will not fit.
2. **Splits.** Divides the model's layers across your cards in proportion to free memory.
3. **Runs.** The cards pass results through system memory, and the local service listens on `127.0.0.1`.

### Features in 1.0

- GPU pooling across NVIDIA GTX 10-series or newer, including cards on PCIe x1 risers.
- A fit check before every load.
- Bring your own `.gguf` models. Hugging Face `.safetensors` folders are converted once and cached. Pool Forge does not download models for you.
- Optional PC tools (Files, Commands, Web), each set to Off, Ask first or Allow, with an Activity log and per-chat undo for AI file changes.
- Pool bar and system tray. Quit unloads the model.
- Chats run offline on local models.
- Game mode: moves selected apps (for example a browser or Discord) to your second GPU using the Windows graphics preference, with one-click Undo. A slot check shows each card's PCIe link speed.

### Screenshots

| | |
|---|---|
| ![Chat with the 32B model](screenshots/02-chat-32b.png) | ![Game mode offload](screenshots/03-gamemode-offload.png) |
| ![Game mode slot check](screenshots/04-gamemode-slots.png) | ![Tools permissions](screenshots/05-tools-permissions.png) |
| ![Hugging Face conversion](screenshots/06-huggingface-convert.png) | |

### One measured result

On one test PC (not a benchmark): Qwen3-32B (Q4_K_M, about 19.3 GB of weights) ran across an RTX 5070 Ti (16 GB) and an RTX 5050 (8 GB), split 45/19 of 64 layers. One short 256-token run answered at 18.8 tokens/s. Speed varies by hardware.

### Privacy

Prompts, replies and local files are processed on your device and are not sent to JE Horizon. Online activity is limited to sign-in, occasional licence checks, optional Store update checks, and the Web tool when you allow it.

## Requirements and support

- Windows 11, 64-bit. Windows 10 is not supported.
- NVIDIA GPU(s) with a separately installed NVIDIA driver. AMD and Intel graphics are not supported.
- Disk space for your models (about 20 GB or more for a 32B quantized model).
- Internet for sign-in, licence checks and updates.

More: [FAQ](docs/faq.md) and [features](docs/features.md).

## Links

- [Product page, pricing and launch news](https://jehorizon.com/poolforge/?utm_source=github&utm_medium=referral&utm_campaign=poolforge)
- [How-to guide](https://jehorizon.com/help/poolforge/how-to-use/?utm_source=github&utm_medium=referral&utm_campaign=poolforge)
- [JE Horizon](https://jehorizon.com/?utm_source=github&utm_medium=referral&utm_campaign=poolforge)

## License

Documentation and images in this repository are copyright (c) J.E. Horizon LLC. See [LICENSE](LICENSE). The Pool Forge application is proprietary and is not distributed here.

<sub>NVIDIA, GeForce and RTX are trademarks of NVIDIA Corporation. Pool Forge is not affiliated with, sponsored by or endorsed by NVIDIA, AMD or Intel. Microsoft and Windows are trademarks of the Microsoft group of companies. AI output can be incorrect and should be checked. Not for critical uses such as medical, navigation, vehicle or life-support.</sub>

---

**More from JE Horizon:** [jehorizon.com](https://jehorizon.com) · [Hugging Face (`tjarvis91`)](https://huggingface.co/tjarvis91)

## Attribution

> Thomas D. Jarvis, JE Horizon LLC (https://jehorizon.com)

Credit applies to this public product documentation. See the repository license for applicable terms.

```bibtex
@misc{jarvis2026poolforge,
  author = {Jarvis, Thomas D.},
  title = {{Pool Forge by JE Horizon}},
  organization = {JE Horizon LLC},
  year = {2026},
  url = {https://github.com/jarvist0254/poolforge}
}
```

Questions or feedback? [Join the JE Horizon Discord][je-horizon-discord].

[je-horizon-discord]: https://discord.gg/PtuHZDv5ju

<!-- jeh-ecosystem-nav -->
---

<div align="center">

### 🧭 Explore the JE Horizon Ecosystem & Open in Microsoft Store

| 🖥️ Multi-GPU & OS | 🪟 Microsoft Store Windows Apps *(Click `🪟 Open in Store` to Launch Store App)* | 🔬 Local-AI Research & Models |
|---|---|---|
| [**Pool Forge** *(Patent Pending)*](https://github.com/jarvist0254/poolforge) · [🪟 Open in Store](https://apps.microsoft.com/detail/9PD4M5KH2TQC?launch=true&mode=full) | [**Qovaryx**](https://jehorizon.com/qovaryx/) ([🪟 Open in Store](https://apps.microsoft.com/detail/9PM4GV91FGFC?launch=true&mode=full)) · [**PyRe GPU**](https://github.com/jarvist0254/pyre-gpu) ([🪟 Open in Store](https://apps.microsoft.com/detail/9MZPG0LSZS31?launch=true&mode=full)) | [**JE Horizon Research Hub**](https://github.com/jarvist0254/research) |
| [**Herizon Linux** *(Debian 13 + Offline AI)*](https://github.com/jarvist0254/herizon-linux) | [**OmniHorizon CRM**](https://github.com/jarvist0254/omnihorizon-crm) ([🪟 Open in Store](https://apps.microsoft.com/detail/9NJSG0QJ7WCF?launch=true&mode=full)) · [**ContractorDesk**](https://github.com/jarvist0254/contractordesk) ([🪟 Open in Store](https://apps.microsoft.com/detail/9NZQV4GSJTJH?launch=true&mode=full)) | [**Hugging Face (`tjarvis91`)**](https://huggingface.co/tjarvis91) |
| [**The Harness & J-Link** *(Patent Pending)*](https://github.com/jarvist0254/the-harness) | [**FilePerch**](https://github.com/jarvist0254/fileperch) ([🪟 Open in Store](https://apps.microsoft.com/detail/9NQXV7HD0MMX?launch=true&mode=full)) · [**CutoverCheck**](https://github.com/jarvist0254/cutovercheck) ([🪟 Open in Store](https://apps.microsoft.com/detail/9MWGM28H0KZC?launch=true&mode=full)) · [**RevLatch**](https://github.com/jarvist0254/revlatch) ([🪟 Open in Store](https://apps.microsoft.com/detail/9MTLXPDK0LLR?launch=true&mode=full)) · [**ScopeStamp**](https://github.com/jarvist0254/scopestamp) ([🪟 Open in Store](https://apps.microsoft.com/detail/9NGKPNG4KC03?launch=true&mode=full)) · [**Wittlet**](https://github.com/jarvist0254/wittlet) ([🪟 Open in Store](https://apps.microsoft.com/detail/9PD8F625136L?launch=true&mode=full)) | [**Qovaryx Archive (`Qovaryx`)**](https://huggingface.co/Qovaryx) · [**Portfolio**](https://jarvist0254.github.io) |

</div>
<!-- /jeh-ecosystem-nav -->
