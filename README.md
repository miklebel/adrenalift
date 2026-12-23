# Adrenalift

Overclocking, undervolting and **VRM tuning** for **AMD Radeon RX 9000 (RDNA 4)** on Windows. One small native app, free.

[![Release](https://img.shields.io/github/v/release/miklebel/adrenalift?label=Release&style=flat-square)](https://github.com/miklebel/adrenalift/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/miklebel/adrenalift/total?label=Downloads&style=flat-square)](https://github.com/miklebel/adrenalift/releases)
[![Latest release downloads](https://img.shields.io/github/downloads/miklebel/adrenalift/latest/total?label=Downloads%20of%20latest&style=flat-square)](https://github.com/miklebel/adrenalift/releases/latest)
[![Stars](https://img.shields.io/github/stars/miklebel/adrenalift?label=Stars&style=flat-square)](https://github.com/miklebel/adrenalift/stargazers)
[![Open issues](https://img.shields.io/github/issues/miklebel/adrenalift?label=Issues&style=flat-square)](https://github.com/miklebel/adrenalift/issues)
[![Telegram](https://img.shields.io/badge/Telegram-chat-26A5E4?logo=telegram&logoColor=white&style=flat-square)](https://t.me/adrenalift)

<p align="center">
  <img src="assets/tweaking.png" alt="Adrenalift: the Tweaking tab with profiles and the predicted V/F curve" width="860">
</p>

**[Download the latest release](https://github.com/miklebel/adrenalift/releases/latest)** · installer or portable

## What it does

- **Tweaking:** clock offset and limits, undervolt, memory clock and fast timings, power limit in watts. The predicted V/F curve shows the result before you apply it. Settings are saved as profiles.
- **VRM:** power and current scaling, voltage offsets, TRIM and load line, written to the card's voltage regulators themselves. Until you shut down, or permanently.
- **Cooling:** a five-point fan curve, fixed speed, Zero RPM.
- **Monitoring:** live charts of the card's sensors, with CSV export.
- **Overlay:** FPS, 1% low, frame times and any sensor over your game.

## VRM tuning

<p align="center">
  <img src="assets/vrm.png" alt="Adrenalift: the VRM tab comparing a preset with what is on the card" width="860">
</p>

The VRM tab is [fpsflow's script](https://gitlab.com/fpsflow/power_limit_removal) made convenient: the same research and arithmetic, with presets and a window instead of a terminal.

Windows cannot reach the regulators. Adrenalift restarts the PC once into its own small program on the EFI partition, writes the values and comes straight back to Windows. The factory values are saved first. Secure Boot can stay on, and Windows stays first in the boot order.

Not available on the RX 9070 GRE.

> [!WARNING]
> You overclock at your own risk. Everything outside the VRM tab is gone after a reboot, and VRM changes made *until shut down* are gone after a full power-off. *Permanent* VRM changes stay on the card, and a bad permanent undervolt can stop it from starting at all.

## Requirements

- Windows 11, 64-bit, with a current AMD Adrenalin driver
- Radeon RX 9000 series (RDNA 4)
- Administrator rights
- [PawnIO](https://pawnio.eu), a signed driver, for all sensors and clock limits. The installer sets it up if it is missing, and the portable build has its setup in `resources\pawnio`. Without it Adrenalift runs through the AMD driver alone, with fewer features.
- For VRM tuning: a PC that boots in UEFI mode

The builds are not code-signed yet. SmartScreen only warns, but **Smart App Control** blocks the app if it is switched on.

## Community

Questions, results and bug reports: **[t.me/adrenalift](https://t.me/adrenalift)** or [GitHub issues](https://github.com/miklebel/adrenalift/issues).

## Credits

- **fpsflow** for the RDNA power-limit and VRM research: [scripts](https://gitlab.com/fpsflow/power_limit_removal) and [thread with the ISO](https://www.overclock.net/threads/increasing-rdna3-rdna4-desktop-class-power-limits-and-adding-vid-offsets.1816083)
- **nik** for testing and technical supervision
- **[namazso](https://github.com/namazso)** for PawnIO, and for reviewing and signing the RadeonSMU module

Adrenalift is made on pure enthusiasm. If it earned a place in your setup, you can **[buy me a coffee](https://www.buymeacoffee.com/miklebel)**.

---

© 2026 Adrenalift. Closed-source software, all rights reserved. Third-party parts keep their own licences: see the `licenses` folder beside the app.
