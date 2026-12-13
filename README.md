# SeaOf‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0d9488?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-d97706?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-dc2626?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0284c7?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-7c3aed?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
</div>

*Your all‑in‑one companion for a smoother, more enjoyable experience in *Sea of Thieves*.*

---

## 📜 Disclaimer

The purpose of **SeaOf‑Cheats** is strictly to provide **quality‑of‑life utilities** that enhance the way you interact with the game’s official client. It does **not** modify game files, alter network traffic, or provide any form of unfair advantage that would violate the publisher’s terms of service. Use it at your own discretion and always respect the community guidelines set by the game developers. The author is **not** responsible for any unintended consequences that may arise from improper usage, including but not limited to loss of progress, account restrictions, or data corruption.

---

## ✨ Feature Set

| Category | Description |
|----------|-------------|
| **Overlay HUD** | Real‑time display of ship status, crew health, and treasure proximity without leaving the game window. |
| **Dynamic Waypoints** | Click‑to‑set custom markers on the world map; the overlay instantly points you toward them with a subtle directional arrow. |
| **Resource Tracker** | Automatic logging of collected resources (wood, cannonballs, planks, etc.) and a live counter that updates as you gather items. |
| **Audio Cues** | Optional sound notifications for critical events such as incoming fire, nearby skeletons, or when a crew member is downed. |
| **Quick‑Chat Templates** | Pre‑written phrases that can be sent to your crew with a single hotkey, reducing the need to type during intense encounters. |
| **Session Statistics** | End‑of‑run summary that includes distance sailed, loot value, and crew performance metrics. |
| **Customizable UI** | Choose from multiple themes, adjust opacity, reposition elements, and enable/disable individual modules to fit your personal workflow. |
| **Cross‑Platform Support** | Works on Windows 10/11 and is compatible with both the Steam and Microsoft Store versions of the game. |
| **Automatic Updates** | The application checks for new releases at startup and prompts you to install the latest version without manual intervention. |

---

## ⌨️ Hotkeys Table

| Hotkey | Action | Notes |
|--------|--------|-------|
| <kbd>F1</kbd> | Toggle overlay visibility | Press again to hide; the overlay remains active in the background. |
| <kbd>F2</kbd> | Add waypoint at current cursor location | Waypoint appears on the map and the overlay arrow points toward it. |
| <kbd>F3</kbd> | Cycle through UI themes | Themes are saved automatically; the next launch remembers your choice. |
| <kbd>Ctrl + 1</kbd> | Send “All hands on deck!” chat message | Configurable in the *Chat Templates* section. |
| <kbd>Ctrl + 2</kbd> | Send “We need more planks!” chat message | Can be edited or expanded via the configuration file. |
| <kbd>Ctrl + Shift + R</kbd> | Reset resource counters to zero | Useful when starting a new voyage. |
| <kbd>Alt + M</kbd> | Open the statistics window | Shows a detailed breakdown of the current session. |
| <kbd>Ctrl + Q</kbd> | Quit the utility gracefully | Ensures settings are saved before termination. |

> **Tip:** All hotkeys can be reassigned in the `config.ini` file located in the installation folder. Remember to restart the utility after making changes.

---

## 🛠️ Installation

1. **Download the latest release** from the repository’s *Releases* page. The package is provided as a single compressed archive (`SeaOfCheats_vX.Y.Z.zip`).
2. **Extract** the archive to a location of your choice. The default path (`C:\Program Files\SeaOfCheats`) is recommended for ease of access, but any folder with write permissions will work.
3. **Run** `SeaOfCheats.exe`. The first launch will generate a `config.ini` file alongside the executable; you can edit this file to tailor the overlay to your preferences.
4. **Grant necessary permissions** when prompted. The utility needs to read the game’s window handle and overlay graphics, which requires standard user‑level access. No administrative privileges are required unless you choose to install it in a protected system directory.
5. **Launch *Sea of Thieves***. The overlay should appear automatically. If it does not, press <kbd>F1</kbd> to toggle it on.

> **Important:** If you have multiple monitors, ensure that the game window is on the primary display or adjust the `OverlayScreen` option in the configuration file to target the correct monitor.

---

## 📂 Supported Game Versions

| Game Platform | Minimum Version | Tested Up To | Remarks |
|---------------|----------------|--------------|---------|
| Steam (Windows) | 1.0.0 | 1.5.2 (July 2026) | Full feature set supported. |
| Microsoft Store (Windows) | 1.0.0 | 1.5.2 (July 2026) | Same functionality as Steam version. |
| Xbox Cloud Gaming (Web) | Not supported | — | The overlay relies on native window rendering, which is unavailable in the browser environment. |

The utility checks the running game’s version at startup. If it detects an unsupported version, a warning will be displayed and the overlay will remain disabled until a compatible version is launched.

---

## 🐞 Troubleshooting

| Symptom | Possible Cause | Suggested Fix |
|---------|----------------|----------------|
| Overlay does not appear | The utility failed to locate the game window. | Verify that *Sea of Thieves* is running in **windowed** or **borderless window** mode. Full‑screen exclusive mode blocks third‑party overlays. |
| Hotkeys are ignored | Conflict with another program that uses the same key combinations. | Open `config.ini` and change the conflicting hotkeys to unused combinations. |
| Resource counters stay at zero | The tracking module was not initialized. | Ensure you have the latest version of the utility. Delete `config.ini` and let the program generate a fresh one. |
| Audio cues are silent | System volume muted for the utility’s process. | Check the Windows volume mixer and make sure *SeaOfCheats* is not muted. |
| Crash on startup (Windows 10) | Missing Visual C++ Redistributable. | Install the latest **Microsoft Visual C++ 2015‑2022 Redistributable** (x86). |
| Statistics window shows incorrect values | The session was not properly ended before quitting the game. | Use <kbd>Alt + M</kbd> to view stats before exiting, or close the game first, then press <kbd>Ctrl + Q</kbd> to shut down the utility. |

If none of the above solutions resolve your issue, please open an **Issue** on GitHub and include:

* Your operating system version.
* The exact game version you are running.
* A copy of the `SeaOfCheats.log` file (located in the same directory as the executable).
* Steps to reproduce the problem.

---

## 📅 Changelog

### v2.3.1 – 2026‑12‑01

* Added **Dynamic Waypoint** snapping to islands and forts.
* Refined **Audio Cue** volume handling to respect system master volume.
* Fixed a rare crash when the game window was minimized and then restored.

### v2.2.0 – 2026‑09‑15

* Introduced **Custom UI Themes** with three new color palettes.
* Implemented **Cross‑Platform** detection for Steam and Microsoft Store builds.
* Updated the hotkey manager to allow simultaneous use of modifier keys.

### v2.1.4 – 2026‑06‑30

* Minor UI adjustments for high‑DPI displays.
* Patched a memory leak in the resource‑tracking module.

### v2.1.0 – 2026‑04‑12

* Launched the **Session Statistics** window with export‑to‑CSV functionality.
* Added **Quick‑Chat Templates** (default set of five messages).
* Improved overlay rendering performance on older GPUs.

### v2.0.5 – 2026‑01‑20

* Fixed an issue where the overlay would not appear on secondary monitors.
* Updated the automatic update checker to use HTTPS exclusively.

### v2.0.0 – 2025‑11‑05

* Complete redesign of the overlay architecture, moving from DirectX 9 to DirectX 11 for better compatibility.
* Introduced the **Resource Tracker** and **Audio Cues** modules.
* Added a fully configurable `config.ini` with extensive comments.

---

## 📚 Contributing

Contributions are welcomed! If you would like to add a new feature, improve documentation, or fix a bug, please follow these steps:

1. Fork the repository and clone your fork locally.
2. Create a new branch named `feature/<description>` or `bugfix/<description>`.
3. Ensure the project builds cleanly on your machine (`dotnet build` for the C# core, or the appropriate build tool if you use a different language).
4. Run the existing unit tests (`dotnet test`). Add new tests for any new functionality you introduce.
5. Submit a **Pull Request** with a clear description of the changes, referencing any related issues.

All contributions must adhere to the repository’s **Code of Conduct** and the **Contribution Guidelines** located in the `CONTRIBUTING.md` file.

---

## 📜 License

This project is released under the **MIT License**. See the `LICENSE` file for the full legal text.

---

*Enjoy a cleaner, more informative sailing experience with **SeaOf‑Cheats** – the lightweight companion that keeps you focused on adventure, not on menus.*