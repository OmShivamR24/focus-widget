## Part of the Win-Widgets Cooperative Suite

All widgets in this suite share the **Win32 Spatial Cooperative Stacking Engine** (`EnumWindows` + `GetWindowRect`), allowing them to run simultaneously and stack vertically in the bottom-right corner without overlapping each other or third-party desktop overlays.

| Widget | Purpose | Footprint | Repository |
| :--- | :--- | :--- | :--- |
| **Win-Resources-Widget** | Live RAM, CPU, Network Speed (`DL/UL`), Ping & Top Processes | ~15 MB RAM | [View Repo](https://github.com/OmShivamR24/win-resources-widget) |
| **Win-Stay-Awake-Widget** | One-tap Caffeine toggle (`SetThreadExecutionState`) to prevent sleep/dimming | ~12 MB RAM | [View Repo](https://github.com/OmShivamR24/stay-awake-widget) |
| **Win-Pomodoro-Widget** | Minimalist `25:00` Focus & `5m/15m` Break countdown timer pill | ~12 MB RAM | [View Repo](https://github.com/OmShivamR24/focus-widget) |


# Win-Pomodoro-Widget

A minimalist, distraction-free **Pomodoro & Focus Timer widget for Windows 11 and Windows 10**. Built purely with PowerShell and native Win32 APIs (`user32.dll` & `gdi32.dll`), it floats cleanly in the bottom-right corner of your screen with **~12 MB RAM**, **zero Electron bloat**, and automatic collision avoidance with other desktop widgets.

---

## Why Use Win-Pomodoro-Widget?

* **Zero Browser Tabs or Heavy Apps:** Replaces RAM-hungry Electron timers and distracting browser extensions with a native **~12 MB** Win32 layered overlay.
* **Cooperative Vertical Stacking:** Automatically detects other always-on-top widgets along your bottom-right taskbar (`EnumWindows` + `GetWindowRect`) and stacks neatly above them without overlapping.
* **Instant Trackpad Controls:** Start, pause, reset, or switch between **25-minute Focus**, **5-minute Short Break**, and **15-minute Long Break** with simple left and right trackpad taps.

---

## Key Features

* **Classic Pomodoro Presets:** Built-in timers for **Focus (`25:00`)**, **Short Break (`05:00`)**, and **Long Break (`15:00`)**.
* **Dynamic Status Colors:** Shifts smoothly between **Neon Coral-Pink** (Active Focus), **Sky Blue / Electric Cyan** (Break Mode), and **Neutral Slate** (Paused) so you can track your session peripherally.
* **Gentle Native Completion Alert:** Plays a subtle Windows system chime (`SystemSounds::Exclamation`) when your timer reaches `00:00`.
* **True 32-Bit Per-Pixel Alpha Rendering:** Uses `UpdateLayeredWindow` for anti-aliased GDI+ vector text, native rounded corners, and a 100% solid click hit-box across the entire pill.
* **Text-Only High-Contrast Mode:** Strip away the dark glass background for frameless floating typography that remains sharp over both bright white documents and dark wallpapers.

---

## Project Structure

```text
win-pomodoro-widget/
|-- Pomodoro_Widget.ps1         # Core Win32 Layered Window + Pomodoro timer script
|-- Launch_Pomodoro_Widget.vbs  # Optional silent wrapper to launch without a console flash
+-- README.md                   # Documentation
```

---

## Quick Start

### 1. Run Immediately
```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Pomodoro_Widget.ps1
```

### 2. Silent Launch (No Console Window Flash)
Create a 2-line `Launch_Pomodoro_Widget.vbs` file in the same folder:
```vbscript
Set WshShell = CreateObject("WScript.Shell")
WshShell.Run "powershell.exe -NoProfile -ExecutionPolicy Bypass -File ""Pomodoro_Widget.ps1""", 0, False
```
Double-click the `.vbs` file whenever you want to start a focus session without a terminal window popping up.

---

## Controls

| Action | Laptop Trackpad / Mouse Trigger |
| :--- | :--- |
| **Start / Pause Countdown** | `Left-Click` (single tap) anywhere on the pill |
| **Switch to 25m Focus** | `Right-Click` (two-finger tap) -> **`Focus: 25 Mins`** |
| **Switch to 5m / 15m Break** | `Right-Click` -> **`Short Break: 5 Mins`** or **`Long Break: 15 Mins`** |
| **Reset Current Timer** | `Right-Click` -> **`Reset Timer`** |
| **Switch to Frameless Text-Only** | `Right-Click` -> **`Text-Only (No Background)`** |
| **Close Widget** | `Right-Click` -> **`Close Widget`** |

---

## Contributing

Contributions are welcome! Feel free to fork the repository, submit pull requests, or open an issue to suggest new lightweight enhancements while keeping the zero-bloat philosophy intact.

---

## Suggested GitHub Topics

`pomodoro` `pomodoro-timer` `focus-timer` `windows-11` `powershell` `desktop-widget` `win32-api` `productivity` `minimalist` `lightweight`
