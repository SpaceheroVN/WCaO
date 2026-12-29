*Read this in other languages: [English](README.md) | [Tiếng Việt](README-vi.md)*

# 🚀 Windows Cleanup & Optimizer v6.3.5 (WCaO) <a href="https://github.com/SpaceheroVN/WCaO/releases/download/6.3.5/WCaO.bat"><img src="https://img.shields.io/badge/Download-brightgreen?style=flat&logo=download&logoColor=white" alt="Latest Release" width="85"></a>

![Version](https://img.shields.io/badge/version-v6.3.5-blue?style=plastic) ![Platform](https://img.shields.io/badge/platform-Windows-0078D6?style=plastic&logo=windows&logoColor=white) ![Interface](https://img.shields.io/badge/interface-Interactive_TUI-06b6d4?style=plastic&logo=windows-terminal&logoColor=white) ![Language](https://img.shields.io/badge/language-Batch_%26_PowerShell-4D4D4D?style=plastic&logo=gnubash&logoColor=white) ![License](https://img.shields.io/badge/license-Open%20Source-brightgreen?style=plastic&logo=opensource&logoColor=white) ![Admin](https://img.shields.io/badge/requires_Admin-Optional-yellow?style=plastic&logo=powershell&logoColor=white) ![Status](https://img.shields.io/badge/status-Active-success?style=plastic&logo=rocket&logoColor=white)

Single-file, open-source Windows maintenance and optimization toolkit with an **interactive interface** - no installation required.

---

## 🌟 Key Highlights

* **Full Mouse & Keyboard Control:** Click menus, toggle buttons, scroll lists, and drag the log scrollbar in Windows Terminal or Command Prompt.
* **Dual-Pane Live Console:** Interactive controls and status indicators on the left; real-time color-coded logs on the right.
* **Instant Bilingual UI:** Switch between **English** and **Vietnamese** anytime without restarting.
* **Smooth Launch:** Opens straight into Windows Terminal with UTF-8 support and blocks duplicate windows automatically.
* **Built-In Safety:** Sensitive tweaks are protected behind **Expert Mode** and Administrator checks.

---

## ⚙️ Features

### Cleanup & Optimization
| Group | Included Tools | Admin / Expert |
| :--- | :--- | :--- |
| **Quick Cleanup** | Clear user/system temp files, Recent shortcuts, Prefetch, DNS cache, and Recycle Bin. | Optional (deeper with Admin) |
| **Deep Cleanup** | Run `DISM /RestoreHealth`, `sfc /scannow`, and automated system disk cleanup. | **Admin** |
| **System Optimization** | Check disk (`chkdsk /scan`), Defrag / SSD TRIM, Rebuild Icon/Thumbnail/Search caches, Power Plans, Visual Effects, **Win 11 Classic Context Menu** (including 26H2), and **Edge Rounded Corners Fix** (Edge v159+). | Varies by tool |
| **Auto Maintenance** | 1-click pipeline: Quick Cleanup → Deep Cleanup → Clear Windows Update Cache. | **Admin** |

### Advanced & Utilities
| Tool | What It Does | Notes |
| :--- | :--- | :--- |
| **Clear Update Cache** | Reset stuck Windows Update downloads. | Admin |
| **Create Restore Point** | Back up system state before making changes. | Admin |
| **Pagefile & Hibernation** | Adjust virtual memory or turn off hibernation to save disk space. | **Expert** |
| **Remove Windows.old** | Delete leftover files from previous Windows upgrades. | **Expert** |
| **Quick Rename** | Batch rename files and folders with rules, numbering, and undo. | - |
| **Winget Power Tools** | Scan updates, track per-app update status live, retry user-scoped apps smoothly, and install essential software packs. | - |
| **System & License Info** | View OS/CPU/RAM/GPU/BIOS specs, Windows & Office activation status, and generate Battery Reports. | - |
| **Network & Wi-Fi Center** | Monitor IP/WAN/DNS/Wi-Fi, toggle IPv6, view current Wi-Fi password, and run 1-click network resets. | Reset needs Admin |
| **Quick Utilities** | Kill frozen apps, restart Windows Explorer, turn off screen / create shortcut. | - |

### Toolkit Options
* Toggle **Expert Mode**, switch **EN / VI**, export logs (`WCaO_Log_*.txt`). Session logs and rename undo history are saved in `%LOCALAPPDATA%\WCaO\` with 7-day auto-cleanup.

---

## 🛠 How to Use

1. Download [`WCaO.bat`](https://github.com/SpaceheroVN/WCaO/releases/download/6.3.5/WCaO.bat).
2. Double-click to open (or right-click → **Run as administrator** for all features).
3. Navigate with your mouse or keyboard (`Up`/`Down`/`Enter`/`Esc` or number keys).

---

## ⚠️ Disclaimer & Terms of Use
Intended for personal Windows maintenance and learning. The author is **not responsible** for data loss, software issues, or system instability caused by misuse. **Always create a Restore Point** before applying advanced tweaks. Use at your own risk.
