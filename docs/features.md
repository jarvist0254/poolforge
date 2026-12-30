<!-- jeh-hero -->
# 🔥 Pool Forge — Technical Capabilities & Multi-GPU Architecture

[![Open in Microsoft Store](https://img.shields.io/badge/🪟_Open_in_Microsoft_Store-Launch_Store_App-0078D4?style=flat-square&logo=windows)](https://apps.microsoft.com/detail/9PD4M5KH2TQC?launch=true&mode=full)
[![Direct Store Installer](https://img.shields.io/badge/Get_from_Microsoft-Direct_Installer-005A9E?style=flat-square&logo=microsoft)](https://get.microsoft.com/installer/download/9PD4M5KH2TQC)
[![How-To Guide](https://img.shields.io/badge/Guide-How_to_Pool_GPUs-10b981?style=flat-square)](https://jehorizon.com/help/poolforge/how-to-use/?utm_source=github&utm_medium=referral&utm_campaign=poolforge)
![Patent Pending](https://img.shields.io/badge/Status-Patent_Pending_%7C_Proprietary-f59e0b?style=flat-square)

---
<!-- /jeh-hero -->

# Pool Forge 1.0 features

Pool Forge runs on Windows 11 with NVIDIA graphics. Coming soon to the Microsoft Store (currently in certification). Details and status: [jehorizon.com/poolforge](https://jehorizon.com/poolforge/?utm_source=github&utm_medium=referral&utm_campaign=poolforge)

## Pooling
- Plans the load from free memory on each card and refuses loads that will not fit.
- Splits layers across cards in proportion to free memory.
- Cards pass results through system memory. Works with cards on PCIe x1 risers.
- Runs on a single card too.

## Models
- Bring your own `.gguf` files.
- Hugging Face `.safetensors` folders are converted once and cached.
- Chats run offline on local models. The local service listens on 127.0.0.1.

## Tools
- Files, Commands and Web, each Off, Ask first or Allow.
- Activity log of every action, and per-chat undo for AI file changes.

## Game mode
- Moves selected apps to your second GPU through the Windows graphics preference (restart needed). One-click Undo restores settings. Identical twin cards are refused.
- Slot check shows each card's PCIe link speed, with a dismissable tip for narrow slots.
- Measured on one PC: 77 MB freed from the main GPU.

## Desktop
- Pool bar and system tray. Quit unloads the model.

Pool Forge is proprietary and not distributed in this repository.
