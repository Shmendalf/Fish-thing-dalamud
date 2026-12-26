# Eorzea Fish Alarm — Custom Dalamud Plugin Repository

Public distribution repository for the **Eorzea Fish Alarm** Dalamud companion plugin (API 15 / .NET 10). Source code is kept private; this repository only contains `pluginmaster.json`, `icon.png`, and compiled release `latest.zip` archives.

## Install in Dalamud
1. In FFXIV, run `/xlsettings` and open the **Experimental** tab.
2. Under **Custom Plugin Repositories**, paste:
   ```
   https://raw.githubusercontent.com/Shmendalf/Fish-thing-dalamud/main/pluginmaster.json
   ```
3. Click **+** and **Save and Close**.
4. Open `/xlplugins`, search for **Eorzea Fish Alarm**, and click **Install**.

## Safety
- Strictly **read-only**: zero Square Enix server packets, zero function hooks, zero memory writes, zero Win32 P/Invoke, and zero automation.
- Uses GatherBuddy-style `PlayerState` Fishing Log reads and optional passive GatherBuddy IPC (`Identify` / `QueryUptimes`) when installed.
- Sends zero network requests unless explicitly paired by the user with their own `ntfy` / UnifiedPush endpoint.

## Slash Commands
- `/fishalarm` — Toggle main window
- `/fishalarm sync` — Push full Fishing Log to phone
- `/fishalarm ping` — Send connection test ping
- `/fishalarm testalarm` — Trigger a 5-second test alarm on phone
- `/fishalarm arm <fish>` — Arm next Free window phone alarm
- `/fishalarm cancel [fish|all]` — Cancel phone alarm(s)
- `/fishalarm config` — Open Pairing tab
