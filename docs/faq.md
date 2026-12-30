<!-- jeh-hero -->
# 🔥 Pool Forge — Frequently Asked Questions (Multi-GPU VRAM Pooling on Windows 11)

[![Open in Microsoft Store](https://img.shields.io/badge/🪟_Open_in_Microsoft_Store-Launch_Store_App-0078D4?style=flat-square&logo=windows)](https://apps.microsoft.com/detail/9PD4M5KH2TQC?launch=true&mode=full)
[![Direct Store Installer](https://img.shields.io/badge/Get_from_Microsoft-Direct_Installer-005A9E?style=flat-square&logo=microsoft)](https://get.microsoft.com/installer/download/9PD4M5KH2TQC)
[![Product Page](https://img.shields.io/badge/JE_Horizon-jehorizon.com%2Fpoolforge-0ea5e9?style=flat-square)](https://jehorizon.com/poolforge/?utm_source=github&utm_medium=referral&utm_campaign=poolforge)
![Patent Pending](https://img.shields.io/badge/IP-Patent_Pending_(Proprietary)-f59e0b?style=flat-square)

> **Quick summary for builders:** Pool Forge (patent pending for GPU workload allocation) divides a local `.gguf` or converted Hugging Face `.safetensors` language model across multiple NVIDIA GPUs in proportion to free VRAM — without NVLink and even across PCIe x1 risers — while running completely offline on `127.0.0.1`. Each card still enforces its own physical memory ceiling. **[🪟 Open in Microsoft Store App](https://apps.microsoft.com/detail/9PD4M5KH2TQC?launch=true&mode=full)**

---
<!-- /jeh-hero -->

# Pool Forge FAQ

Full details: [jehorizon.com/poolforge](https://jehorizon.com/poolforge/?utm_source=github&utm_medium=referral&utm_campaign=poolforge)

**Is Pool Forge available now?**
Not yet. 1.0 is in Microsoft Store certification and coming soon to the Microsoft Store. Watch the product page for the launch.

**Do I need two GPUs?**
No. It runs on one card too. Pooling is for running models bigger than one card can hold.

**Which hardware is supported?**
Verified: an RTX 5070 Ti and an RTX 5050 pooled (Qwen3-32B), and the RTX 5070 Ti alone, on Windows 11 with an NVIDIA driver. Other NVIDIA cards and pairings, and more than two cards, are experimental. AMD and Intel graphics and Windows 10 are not supported.

**Which models can I run?**
Bring your own `.gguf` models. Hugging Face `.safetensors` folders are converted once and cached. Pool Forge does not download models. Each model has its own publisher licence.

**How fast is it?**
It depends on your hardware. The 18.8 tokens/s figure is one run on one test PC, not a benchmark.

**Is it private?**
Prompts, replies and local files stay on your device. Online activity is limited to sign-in, licence checks, optional Store update checks, and the Web tool when you allow it.

**Does Game mode pool video memory for games?**
No. Game mode moves selected apps to your second GPU so the main card has more room for the game. Pooling VRAM for games is an open research goal, not a feature.

**Pricing and refunds?**
There is a free 30-day trial. See the product page for current pricing and the refund policy.

**Is the source code here?**
No. Pool Forge is proprietary and this repository holds documentation and screenshots only.
