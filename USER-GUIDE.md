# Eve Little Sister Monitor — User Guide

## 1\. Prerequisites

- Windows 10 / 11  
- **Npcap** installed from [npcap.com](https://npcap.com/#download) (the Monitor checks for Npcap on startup and tells you if it is missing).  
- Eve Echoes Account with Omega (For nullsec monitoring, Highsec works without omega).

## 2\. First Launch (\< 10 Minutes)

1. Open `EveLittleSisterMonitor.exe`.

2. Click **Refresh Emulators** to detect your running BlueStacks, LDPlayer, MuMu, or Android Studio instances. Each instance has a green/red switch: green intercepts its traffic, red ignores it. The name comes from the process/window, not from inspecting packets.

3. Click **Start Capture**.

4. Customize your **Theme** (`Dark` / `Light` \+ `Blue`, `Purple`, `Green`, `Amber`), **UI Scale** (70–150%, default 100%) and **Sound Alerts** in the **Settings** tab. The volume slider controls the alert volume from 0% to 100% and, together with **Mute all alerts**, is remembered between sessions.

   - **Start with Windows (at sign-in)** adds the Monitor to your per-user Windows startup entries, so it opens automatically when you sign in.  
   - **Close button minimizes to the system tray** keeps the Monitor running (capture, sounds and Discord) when you close the window. Use the tray icon menu to open it again or choose **Quit** to exit fully.  
5. In **Settings → Live Event Columns** choose which columns are shown. `Corp` and `Alliance` are included and display the names from the local API snapshot. You can also enable **Show Ticker instead of name** to display the ticker for corps and alliances that have one; entities without a ticker keep showing their name.

6. In **Settings → API Data** click **Update API (Download locally latest version)** once. It downloads the public `starmap/live` map and stores it in `%USERPROFILE%\.eve-little-sister\api\`. From then on the Monitor reads corp/alliance names and tickers only from that local copy and never calls the names endpoint or the API at startup. Clicking it again downloads a fresh copy and renames the previous folder to `api_outdated\`.

7. In **Settings → Discord Webhook** (optional) paste the webhook URL of a Discord channel, tick **Enable Discord webhook** and use **Test Webhook** to verify it. You can choose which messages are sent (monitoring start, enters, leaves, ships and gatecamp alerts) and the **Gatecamp threshold** (number of pilots in one system, default 5). The monitor posts:

   - `Monitoring <system> system. Current local: <N> neutrals` once per system and capture session.  
   - `**<system>**: <pilot> [<corp>, <alliance>] entered the system.` and `**<system>**: <pilot> [<corp>, <alliance>] left the system`.  
   - `**<system>**: <pilot> [<corp>, <alliance>] is in <ship> with <shield> shield, <armor> armor, <hull> hull.`  
   - `**<system>**: Possible gatecamp detected <N> pilots from <alliances> in <system> system.` followed by the detected ships. Corps and alliances are listed by ticker when available, otherwise by name.  
8. In **Settings → White List** add a `corp_id` or `alliance_id` to ignore: any pilot whose ship info carries that corp or alliance will not generate events (no history entry, no row and no sound). This also works for corporations without an alliance; just add the `corp_id`.

   When you add an id, the Monitor looks it up in the local API snapshot and shows the name in the list and in the live events. If the id is not in the snapshot, it is still added and a dialog reminds you to update the API data or check the id. Very short corp ids belong to NPC corporations, which are not part of the player corp map; they are labelled `NPC corp`. There is no background API lookup, so the window never waits for the network.

Settings are saved to `%USERPROFILE%\.eve-little-sister\settings.json` and restored on the next launch.

## 3\. Local Only

Everything stays on your PC. The Monitor does not connect to any server, does not use an account, does not use pairing codes and does not upload telemetry.

The only automatic network request is a public read of the starmap (`starmap/live`) made when you click **Update API (Download locally latest version)**. The Monitor stores that snapshot locally and reads all corp/alliance names and tickers from it, so it does not need the names endpoint or any API call at startup. It sends no ids, account data, local history or telemetry.

The **Discord Webhook** is the one outbound feature and it is entirely opt-in: while it is disabled (the default) nothing is sent. When you enable it, the Monitor posts only the monitor messages you selected to the webhook URL you configured. The URL is stored in your local `settings.json`; anyone with that file can use the webhook, so treat it like a secret.

It keeps a 48-hour local history per solar system and plays sound alerts while it is running.

## 4\. Data Locations

```
%USERPROFILE%\.eve-little-sister\local_history.db
%USERPROFILE%\.eve-little-sister\settings.json
%USERPROFILE%\.eve-little-sister\api\starmap_live.json
%USERPROFILE%\.eve-little-sister\api\meta.json
%USERPROFILE%\.eve-little-sister\api_outdated\
%USERPROFILE%\.eve-little-sister\els_session_*.pcap
```

The `.pcap` files are debug captures from the current session. Use **Settings → Export Captured Packets…** to keep one.

## 5\. Troubleshooting

- **Npcap: Missing**: install Npcap from npcap.com and restart the Monitor.  
- **No emulators detected**: start your emulator first, then click **Refresh Emulators**.  
- **No events appear**: verify that the emulator is generating game traffic and that the capture is running.  
- **Antivirus warning**: the Monitor uses Npcap for passive capture. It never injects or modifies packets.