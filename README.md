# [Eve Little Sister Monitor](https://eesister.zellara.org/)

**A 100% local, passive intel monitor for EVE Echoes on Windows.**

Eve Little Sister Monitor watches the game traffic coming from your Android emulator, decodes it, and gives you a live view of who is in your system, what they are flying, and when something looks like a gatecamp. Everything runs on your own PC: no account, no server, no telemetry.

[**Download the latest release**](../../releases/latest) · [User Guide](USER-GUIDE.md)

[Discord Here](https://discord.gg/HmJ2BkE6VJ)

If link to discord not working, then add me: @evelittlesister
---

## Features

- **Live local monitoring**: see pilots entering and leaving your system in real time, with ship, shield / armor / hull values as soon as they enter the grid, corp and alliance.
- **Multi-emulator support**: detects BlueStacks, LDPlayer, MuMu and Android Studio instances. Toggle each instance on or off individually.
- **Sound alerts**: adjustable volume (0–100%) and a mute switch, both remembered between sessions.
- **Discord webhook (optional)**: monitoring start, enters, leaves, ships and **possible gatecamp** alerts, with a configurable pilot threshold.
- **White list**: ignore pilots by `corp_id`, `alliance_id` or character, so friendly entities never generate events or sounds.
- **48-hour local history** per solar system, stored in SQLite.
- **Corp and alliance names or tickers** read from a local snapshot of the public starmap. No API calls at startup.
- **Customizable UI**: Dark / Light themes, Blue / Purple / Green / Amber accents, UI scale from 70% to 150%, configurable live-event columns.
- **Runs in the background**: minimize to the system tray and optionally start with Windows.
- **Debug export**: save captured packets as `.pcap`.

## Privacy first

- Capture is **passive**. The Monitor never injects or modifies packets.
- No account, no pairing codes, no telemetry.
- The only automatic network request is a public read of the starmap, made **only when you click** *Update API (Download locally latest version)*. No ids, account data or history are sent.
- The Discord webhook is **opt-in** and disabled by default. When enabled, only the messages you select are posted to the URL you configure.
- Login tokens of the game are never decoded, stored or displayed.
- All data lives in `%USERPROFILE%\.eve-little-sister\`.

## Requirements

- Windows 10 or 11
- [Npcap](https://npcap.com/#download) installed (the Monitor tells you if it is missing)
- An Android emulator running EVE Echoes
- An account with Omega for nullsec monitoring (Highsec, Lowsec works without Omega)

## Quick start

1. Download the latest `.exe` from the [Releases](../../releases/latest) follow the steps and run it (average Setup install).
2. Install Npcap if you do not have it.
3. Start your emulator, then open `EveLittleSisterMonitor.exe`.
4. Click **Refresh Emulators**, make sure your instance is switched on (green), then click **Start Capture**.
5. In **Settings → API Data**, click **Update API** once to get corp and alliance names.

See the [User Guide](USER-GUIDE.md) for the full walkthrough, including Discord setup, white list and troubleshooting.

## Troubleshooting

| Problem | Solution |
|---|---|
| Npcap: Missing | Install Npcap from npcap.com and restart the Monitor. |
| No emulators detected | Start the emulator first, then click **Refresh Emulators**. |
| No events appear | Check that the game is generating traffic and that capture is running. |
| Antivirus warning | The Monitor uses Npcap for passive capture only. Add an exception if needed. |

## Support and feedback

Found a bug or have an idea? Join the discord and use the bug forum for ideas, suggestion channel for suggestions.

## Disclaimer

Eve Little Sister Monitor is an independent, community project. It is not affiliated with, endorsed by, or connected to the developers or publishers of EVE Echoes. All game names and trademarks belong to their respective owners. Use it at your own risk and in accordance with the game's terms of service.
