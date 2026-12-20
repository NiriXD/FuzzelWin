# FuzzelWin

![Stars](https://img.shields.io/github/stars/NiriXD/FuzzelWin?style=flat-square&color=949BB8&labelColor=22232B) ![Commit](https://img.shields.io/github/last-commit/NiriXD/FuzzelWin?style=flat-square&color=949BB8&labelColor=22232B) ![OS](https://img.shields.io/badge/OS-Win10%2F11-22232B?style=flat-square) ![UI](https://img.shields.io/badge/UI-WPF%20%2B%20C%23-22232B?style=flat-square)

A 1:1 Wayland **Fuzzel**-inspired application launcher for Windows 10/11 compiled as a native C# WPF executable. Features instant fuzzy search across Win32 and Microsoft Store/UWP apps, real high-DPI shell icons, a built-in live calculator, and hot-reloadable C# plugins.

## Features
- **Instant Native Launch (<15 ms):** Compiled /target:winexe with background STA indexing and frozen high-DPI shell icons (IShellItemImageFactory).
- **Win32 + UWP / Store Indexing:** Indexes classic Start Menu .lnk shortcuts alongside Microsoft Store and system apps (shell:AppsFolder).
- **1:1 Monospace Aesthetic:** Styled with Cascadia Mono / JetBrains Mono / Consolas in a rounded #22232B charcoal frame.
- **Built-In Live Calculator:** Type = 128 * 16 (or any math expression) to evaluate live and press Enter to copy to clipboard.
- **Instant In-App Plugins (:plugins):** Compile and activate C# extensions live inside the launcher (!g / !yt web search, :sys power controls, :kill process killer).

## Building & Installing
Run the builder script to compile FuzzelWin.exe, install it to %LocalAppData%\FuzzelWin\, create Desktop/Start Menu/Startup shortcuts, and launch it:

powershell
.\BuildFuzzleWin.ps1


## Controls & Shortcuts

| Action | Key / Trigger |
| :--- | :--- |
| **Open / Toggle Launcher** | Alt + Space or left-click tray icon |
| **Navigate Results** | Up / Down or Ctrl + P / Ctrl + N |
| **Launch / Execute** | Enter |
| **Close Launcher** | Esc or click outside |
| **Live Calculator** | = <expression> (e.g., = 64 * 12) |
| **Plugin Manager** | :plugins |

## Requirements
- Windows 10 (build 1803+) or Windows 11
- .NET Framework 4.x (pre-installed on Windows 10/11)
