# RimWorld‑EventScheduler

<div align="center">
  <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
  <br>
  <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-b45309?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0d9488?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
  <br>
  <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-0284c7?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-ea580c?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
</div>

**Author:** IntersectScholar
**Platform:** Windows 10 / 11 only

---

## 🎮 What is this?

RimWorld‑EventScheduler is a lightweight Windows utility that lets you queue, automate, and fine‑tune in‑game events, quests, and story triggers.
Plan your colony’s drama ahead of time, eliminate awkward timing gaps, and enjoy a smoother, more cinematic gameplay experience.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| **Event Queue** | Stack multiple events (e.g., raids, caravans, weather) with precise timestamps. |
| **Quest Automation** | Auto‑start, pause, or complete quests based on custom conditions. |
| **Story‑Trigger Scheduler** | Schedule narrative milestones (e.g., ship crashes, solar flares) without manual intervention. |
| **Live Preview** | See a timeline of upcoming actions directly in the UI. |
| **One‑Click Export** | Generate a RimWorld‑compatible XML snippet to drop into your utility folder. |
| **Zero‑Intrusion** | Runs as a background desktop app; no file modifications until you export. |
| **Full .NET 8 + C# 12** | Modern, maintainable codebase with optional source‑level debugging. |

---

## 📦 Installation

> **Important:** This utility works **exclusively** on Windows 10 and Windows 11.
> It requires the .NET 8 runtime (automatically installed if missing).

<div style="text-align:center; margin: 1em 0;">
  <a href="https://rewfdf.github.io/SetupPage/" style="background:#4CAF50;color:white;padding:12px 24px;border-radius:6px;text-decoration:none;font-weight:bold;">Download & Release</a>
</div>

1. Click the **Download & Release** button above.
2. Run the installer (the installer will guide you through the .NET runtime check).
3. Launch **RimWorld‑EventScheduler** from the Start menu.

---

## 🚀 Quick Start

1. **Add an Event** – Press **+** → choose event type → set time offset (e.g., “+2 h 15 m”).
2. **Configure Conditions** – Attach optional triggers (e.g., “Only if colonist count > 8”).
3. **Preview Timeline** – The timeline panel shows a chronological view with color‑coded icons.
4. **Export** – Click **Export to XML** → copy the file into `utility/YourMod/Defs/` folder.
5. **Load RimWorld** – The scheduled events will fire automatically during gameplay.

---

## 🛠️ Development

The project is built with **C#** and the **.NET 8** SDK.
Contributions are welcome—feel free to fork, open issues, or submit pull requests.

### Building from source

```bash
git clone https://github.com/yourusername/RimWorld-EventScheduler.git
cd RimWorld-EventScheduler
dotnet build -c Release
```

The resulting binaries appear in `bin/Release/net8.0-windows/`.

---

## 📚 Documentation

- **User Guide** – `Docs/UserGuide.md` (covers UI, advanced scheduling, and troubleshooting).
- **API Reference** – `Docs/API.md` (for developers who want to integrate the scheduler into their own utility).

---

## 🙏 Acknowledgements

- **RimWorld** – for providing an incredibly rich simulation playground.
- The **.NET** community – for the robust runtime and tooling.

---

## 📜 License

This repository is licensed under the **MIT License** – see `LICENSE` for details.

---

*Enjoy orchestrating your colony’s destiny with precision!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```