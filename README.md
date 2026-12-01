# Crusader‑Kings‑3‑Companion

**Author:** futurewolfline

A lightweight, open‑source companion for *Crusader Kings III* that helps you track statistics, plan dynastic moves, and enhance the in‑game UI. Designed to be mod‑friendly and easy to extend by the community.

---

## Table of Contents

1. [Overview](#overview)
2. [Key Features](#key-features)
3. [Installation](#installation)
4. [Usage & Configuration](#usage--configuration)
5. [Contributing](#contributing)
6. [License](#license)
7. [Support & Community](#support--community)

---

## Overview

*Crusader‑Kings‑3‑Companion* runs alongside the game and provides real‑time data about your realm, characters, and events. It stores information in a simple JSON format, making it easy to script custom reports or integrate with existing mods.

---

## Key Features

- **Stat Tracker** – Live overview of prestige, piety, gold, and other core metrics.
- **Dynasty Planner** – Visualize marriage alliances, succession lines, and claim opportunities.
- **UI Enhancements** – Optional overlays that add tooltips, quick‑access panels, and color‑coded alerts.
- **Automation Helpers** – Scripts for routine tasks such as bulk renaming, auto‑granting titles, and scheduled saves.
- **Modding Friendly** – Exposes a clean API and uses plain‑text configuration files for easy extensions.
- **Cross‑Platform** – Works on Windows, macOS, and Linux (requires .NET 6+).

---

## Installation

1. Download the latest release from the official page:

 <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.
3. (Optional) Add the folder to your system **PATH** to run the program from any command line.

> **Note:** No admin rights are required; the program only reads the game’s save files and writes to its own data directory (`%APPDATA%/CK3Companion` on Windows).

---

### Running the companion

```bash
ck3companion --watch
```

- `--watch` starts a background process that monitors the active save file and updates the UI overlays.
- Use `ck3companion --help` for a full list of command‑line options.

### Configuration file

The file `config.json` (created on first launch) controls which modules are active. Example:

```json
{
 "uiOverlay": true,
 "statTracker": {
    "enabled": true,
    "updateIntervalSec": 5
 },
 "dynastyPlanner": {
    "enabled": true,
    "maxGenerations": 4
 },
 "automation": {
    "bulkRename": false,
    "autoGrantTitles": true
 }
}
```

Edit the JSON to enable/disable features or adjust intervals. Changes take effect after restarting the companion.

### Integrating with mods

The companion publishes a simple REST‑like endpoint at `http://localhost:54321/api`. Mods can request data such as:

- `/api/characters` – list of living characters with key stats.
- `/api/realm` – current realm metrics.

See the **API Documentation** folder in the repository for detailed specifications.

---

## Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/awesome‑feature`).
3. Commit your changes following the existing coding style.
4. Open a Pull Request with a clear description of the change.

Please read the **CONTRIBUTING.md** file for guidelines on coding standards, testing, and release procedures.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Support & Community

- **Discussions:** Use the GitHub *Discussions* tab for ideas, questions, and feedback.
- **Issues:** Report bugs or request features via the *Issues* page.
- **Discord:** Join the community server (link in the repository’s Wiki) for real‑time help and collaboration.

---

*Enjoy deeper strategic planning and a smoother experience in Crusader Kings III!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```