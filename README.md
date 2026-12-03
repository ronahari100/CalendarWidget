<div align="center">

<img src="icon.png" width="88" alt="Calendar Widget logo">

# Calendar Widget

**A transparent desktop widget for Windows that shows your Google Calendar, with Hebrew dates.**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Qt](https://img.shields.io/badge/UI-PySide6%20(Qt%206)-41CD52?logo=qt&logoColor=white)
![iCal](https://img.shields.io/badge/calendars-Google%20%7C%20Outlook%20%7C%20any%20iCal-4F8EF7)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)
![Privacy](https://img.shields.io/badge/data-stays%20on%20your%20PC-2E74B5)

**[⬇ Download Calendar Widget for Windows](https://github.com/ronahari100/calendar-widget/releases/latest/download/CalendarWidget.zip)**

[Website](https://ronahari100.github.io/calendar-widget/) · [Releases](https://github.com/ronahari100/calendar-widget/releases)

<img src="screenshot.png" width="380" alt="Calendar Widget on the desktop">

</div>

---

## What it does

Calendar Widget sits on your desktop, behind your windows, and shows what's coming up: today, tomorrow and the days after, from all the calendars you choose. No browser tab, no app to open.

- **All your calendars in one list** — Google Calendar, Outlook, or any calendar with an iCal (`.ics`) link. Each calendar gets its own color.
- **Today at a glance** — the meeting happening right now is highlighted, past events fade out, and the widget returns to "today" on its own.
- **Hebrew dates** next to every day (for example כ״ג כסלו תשפ״ז), with Hebrew day names and a right-to-left layout.
- **Past days too** — scroll up to see the last few days.
- **Glass look** — rounded, semi-transparent and resizable from any edge or corner; you choose the opacity.
- **Stays out of the way** — sits behind other windows (or always on top, if you prefer), starts with Windows, lives in the system tray.
- **Works offline** — shows the last copy of your calendar when there's no internet.
- **Read-only and private** — it only reads your calendar's iCal feed. It never changes your calendar and has no server or account.

## Install

**Requirements:** Windows 10 or 11. Python is installed automatically if it's missing.

1. [Download `CalendarWidget.zip`](https://github.com/ronahari100/calendar-widget/releases/latest/download/CalendarWidget.zip) and extract it to a permanent folder (for example `Documents\CalendarWidget`). Don't run it from inside the zip.
2. Double-click **`install.bat`**. It installs the required packages, starts the widget and turns on autostart with Windows. If Python wasn't installed yet, it installs it first; then run `install.bat` again. If Windows SmartScreen appears, click "More info" → "Run anyway".
3. The settings window opens. Add your calendars:
   in [Google Calendar settings](https://calendar.google.com/calendar/r/settings), click a calendar → "Integrate calendar" → copy **"Secret address in iCal format"** and paste it into the widget. Repeat for each calendar you want to see. Outlook calendars work too: publish the calendar and copy its ICS link.

The interface is in Hebrew.

## Using it

| Action | How |
|---|---|
| Move | Drag the widget |
| Resize | Drag any edge or corner |
| Refresh, settings | The ⟳ and ⚙ buttons, or right-click the widget |
| Always on top / autostart / exit | Right-click the widget or the tray icon |
| Fill the screen height | Right-click → "התאם לגובה המסך" |
| See past days | Scroll up |

In the settings you choose how many days ahead and back to show, how often to refresh (default every 10 minutes), the background opacity and each calendar's color.

**Uninstall:** run `uninstall.bat`, exit the widget (right-click → last item), and delete the folder.

## Privacy

Calendar Widget has no servers, no accounts and no analytics. It downloads your calendars' iCal feeds directly from Google (or your calendar provider) and keeps a cached copy on your computer so it works offline. Your calendar links and settings are stored only in `%APPDATA%\CalendarWidget` on your PC.

The secret iCal address works like a password — anyone who has it can read that calendar — so don't share it. If it ever leaks, you can reset it in Google Calendar's settings.

## How it works

```mermaid
flowchart LR
    A[Google / Outlook<br/>iCal feeds] -->|HTTPS, read-only| B[Fetcher thread]
    B --> C[Recurring events<br/>+ time zones]
    C --> D[(Local cache)]
    C --> E[Transparent Qt widget<br/>+ tray icon]
```

## Tech stack

| Area | Technologies |
|---|---|
| App | Python 3.12, PySide6 (Qt 6): frameless translucent window, custom painting, system tray |
| Calendars | `icalendar`, `recurring-ical-events` (RRULE / exceptions), `requests`, time-zone and DST handling |
| Hebrew calendar | `pyluach` (Hebrew dates), right-to-left layout |
| Windows | Autostart via the Run registry key, single-instance mutex, native edge resizing, multi-monitor position restore |

## Status

Personal project, built and used daily. This repository hosts the project website, documentation and the downloadable releases.

---

<div align="center">

Made by **Ron Nahari** · Computer Science student at The Open University of Israel · [LinkedIn](https://www.linkedin.com/in/ron-nahari-591b053a1/)

</div>
