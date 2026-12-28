# GatherDroid Companion — Custom Dalamud Plugin Repository

Public distribution repository for the **GatherDroid Companion** (formerly Eorzea Fish Alarm, internal name `EorzeaFishAlarm`) Dalamud plugin (API 15 / .NET 10). Source code is kept private; this repository only contains `pluginmaster.json`, `icon.png`, and compiled release `latest.zip` archives.

## Install in Dalamud
1. In FFXIV, run `/xlsettings` and open the **Experimental** tab.
2. Under **Custom Plugin Repositories**, paste:
   ```
   https://raw.githubusercontent.com/Shmendalf/Fish-thing-dalamud/main/pluginmaster.json
   ```
3. Click **+** and **Save and Close**.
4. Open `/xlplugins`, search for **GatherDroid Companion**, and click **Install** (existing `EorzeaFishAlarm` installs update in place).

## Safety
- Strictly **read-only**: zero Square Enix server packets, zero function hooks, zero memory writes, zero Win32 P/Invoke, and zero automation.
- Uses read-only `PlayerState` Fishing Log reads, `QuestManager.IsGatheringItemGathered` Gathering Log reads, local base GatherBuddy JSON config watching (`GatherBuddy.json` and `GatherBuddy/*.json`), and optional passive GatherBuddy IPC (`Identify` / `QueryUptimes`) when installed.
- Sends zero network requests unless explicitly paired by the user with their own `ntfy` / UnifiedPush endpoint.

## Slash Commands
Primary command: `/gatherdroid` (alias `/fishalarm` is also supported).
- `/gatherdroid` — Toggle main window
- `/gatherdroid sync` — Push full Fishing Log & Gathering Log to phone
- `/gatherdroid gbsync` — Push base GatherBuddy filters, alarm groups, window presets, timed groups, and gathered items
- `/gatherdroid exportcatalog` — Export Lumina MIN/BTN gathering catalog JSON to plugin config directory
- `/gatherdroid ping` — Send connection test ping
- `/gatherdroid testalarm` — Trigger a 5-second test alarm on phone
- `/gatherdroid arm <fish>` — Arm next Free window phone alarm
- `/gatherdroid cancel [fish|all]` — Cancel phone alarm(s)
- `/gatherdroid config` — Open Pairing tab
