# Installing Axis Invasion Mode (SE4AIM)

Every player in the session needs to do this, with the same SE4AIM version.

## 1. Find the game's `bin` folder

In Steam, right-click **Sniper Elite 4** → **Manage** → **Browse local files**, then open the `bin` folder.
It is usually:

```
C:\Program Files (x86)\Steam\steamapps\common\Sniper Elite 4\bin\
```

You should see `SniperElite4_DX11.exe` in it.

## 2. Copy the mod in

1. Download the zip from the [latest release](https://github.com/adiwrites-stack/SE4AIM/releases/latest) and unzip it.
2. Copy `SE4AIM.exe` into the `bin` folder, next to `SniperElite4_DX11.exe`.
   The mod only works from there: if it can't find the game next to it, it says so and stops.
3. Copy the zip's `missions` folder into `bin` as well, so `bin\missions\on_the_double\` exists.
   Without it, the mod works but ON THE DOUBLE is left out. See [Adding missions](#adding-missions).

**Updating from an earlier version?** Close the game and SE4AIM, then replace both `SE4AIM.exe` and `bin\missions\on_the_double\`.
0.6 and later need version 2 of ON THE DOUBLE and leave out version 1. Your settings in `config\` are kept.

Windows may warn that the program is from an unknown publisher, because it isn't signed.
Choose **More info** → **Run anyway** if you trust the download.

## 3. Add it to Steam as a non-Steam game

This lets you start the mod from your Steam library like any other game, and keeps the Steam overlay and friends list working.

1. In Steam, open **Games** → **Add a Non-Steam Game to My Library…**
2. Click **Browse…**, go to the game's `bin` folder and select `SE4AIM.exe`.
3. Make sure `SE4AIM.exe` is ticked in the list, then click **Add Selected Programs**.
4. In your library, right-click the new **SE4AIM** entry → **Properties…**
   - Change the name to something like **Sniper Elite 4: Axis Invasion Mode**.
   - Check that **Start In** is the `bin` folder, in quotes. Steam fills this in for you; fix it if it's different.
   - Leave **Launch Options** empty.

Steam may show the entry without artwork. You can set your own in the entry's properties.

## 4. Play

1. Start **Sniper Elite 4: Axis Invasion Mode** from your Steam library, not the normal Sniper Elite 4 entry.
2. A small console window opens and starts Sniper Elite 4 through Steam. It starts Steam too if it isn't running yet.
   Your play time and achievements still count for Sniper Elite 4.
3. Leave that window open while you play. It closes by itself when the game closes.
4. To play without the mod, start the normal Sniper Elite 4 entry instead.
   If the game is already running, start SE4AIM and it attaches to it.

### Hosting and joining

- **The host** starts a campaign mission in co-op as usual and picks an Allied character.
  The lobby's **SET MISSION PARAMETERS** row has the session options: INVADERS ON/OFF, TIME OF DAY, PvP scope glint and PvP tagging.
- **To join as the Allied partner,** use **BROWSE GAMES**.
- **To join as the invader,** use **BROWSE INVASIONS** and pick an Axis character.

## Settings

`bin\config\three_core.ini` holds the mod's settings. The mod creates it on first start, and the file explains each line.
If you change it, make the same change on every player's machine.
The one exception is `refresh_hz`, the refresh rate the game starts with, which belongs to each machine. Leave it at `0` to use your main monitor's rate, or set a number such as `144` if the game is on another monitor.
`bin\config\SE4AIM_tod.ini` holds the look of each mission at each TIME OF DAY: its sky, light, fog and lamps.
Some nights use a night version of the mission's lighting. SE4AIM makes it the first time it's needed, which takes a few seconds, and keeps it in `bin\baked_cache\` for next time. It explains each value too. Before 0.6.7 it was in `bin`; SE4AIM moves it the next time it starts.
The mod keeps some other small files in `config\`, for example the last character you chose.

## Adding missions

Missions live in `bin\missions\<id>\`. Each one is a folder of small `.json` files.

- **By hand:** copy the mission's folder into `bin\missions\`, so that, for example, `bin\missions\on_the_double\mission.json` exists.
- **Automatically:** the separate [Quality of Life pack](https://github.com/adiwrites-stack/se4-qol) downloads missions from [se4-missions](https://github.com/adiwrites-stack/se4-missions) into the same folder.
  It leaves a mission alone if you already have the same or a newer version.

SE4AIM checks every mission when it starts and writes in `log\SE4AIM.log` whether each one was listed or why it was left out.
Every player needs the same missions.

## Logs and bug reports

The mod writes its logs to `bin\log\`:

| Log | What it holds |
| --- | --- |
| `SE4AIM.log` | The main log. Emptied each time the mod starts. |
| `three_core.log` | Seats, roles, characters and damage between players. Rewritten each time the mod starts. |
| `SE4AIM_bleeds.log` | One entry for each time a player bleeds out, with the cause. Kept from session to session. |
| `on_the_double.log` | The ON THE DOUBLE mission. |
| `SE4AIM_tod.log` | Time of day. |

Each start replaces the first two, so copy the `log` folder somewhere safe straight after a session that went wrong.

[TESTING.md](TESTING.md#sharing-logs) shows how to zip the logs and attach them.

Check [KNOWN_ISSUES.md](KNOWN_ISSUES.md) first, in case the problem is already listed.

To report a bug, open an issue on this repository with the following:

- what happened;
- which player you were (host, partner or invader);
- the mission;
- the `log` folder from each player if you can.

The logs can contain Steam player names, so check them before you post them publicly.

## Removing the mod

1. Close the game and the SE4AIM window.
2. Delete `SE4AIM.exe` and the `config`, `log`, `missions` and `baked_cache` folders from `bin`.
   If there is an `aim_saves` folder, it is from 0.6.5 and may still hold ON THE DOUBLE saves. Delete it too if you don't want them.
3. Remove the non-Steam entry from your Steam library.

The mod never changes the game's own files, so nothing else needs undoing. Your saves and profile stay where they are.
If anything looks wrong afterwards, use **Properties** → **Installed Files** → **Verify integrity of game files** on Sniper Elite 4 in Steam.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| The window says "Put SE4AIM.exe in the same folder as SniperElite4_DX11.exe" | Move `SE4AIM.exe` into the game's `bin` folder and fix the non-Steam entry's **Start In**. |
| The game starts but nothing is changed | Make sure the game is the DirectX 11 version (`SniperElite4_DX11.exe`) and that all players have the same SE4AIM version. |
| **TIME OF DAY** shows **NOT AVAILABLE** | Time of Day couldn't start on this machine. Close the game and SE4AIM and start again. If it still shows, please send us the `log` folder. |
| Antivirus blocks or deletes `SE4AIM.exe` | The mod changes another program's memory while it runs, which some antivirus programs flag. Add an exception only if you trust the download. |
| Something else | Open an issue with the logs, as described above. |
