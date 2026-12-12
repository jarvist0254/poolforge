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
