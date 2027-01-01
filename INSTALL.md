# Installing Axis Invasion Mode (SE4AIM)

Every player in the session needs to do this, with the same SE4AIM version.

**From 0.7.0, all development effort goes into the DirectX 12 version of the game.** 0.6.10 is the last version for DirectX 11, and it stays available on the [releases page](https://github.com/adiwrites-stack/SE4AIM/releases/tag/v0.6.10).
If you really need a DirectX 11 version, contact me by [opening an issue](https://github.com/adiwrites-stack/SE4AIM/issues), and I will see what I can do closer to the 1.0 release.

## 1. Find the game's `bin` folder

In Steam, right-click **Sniper Elite 4** → **Manage** → **Browse local files**, then open the `bin` folder.
It is usually:

```
C:\Program Files (x86)\Steam\steamapps\common\Sniper Elite 4\bin\
```

You should see `SniperElite4_DX12.exe` in it.

## 2. Copy the mod in

1. Download the zip from the [latest release](https://github.com/adiwrites-stack/SE4AIM/releases/latest) and unzip it.
2. Copy `SE4AIM.exe` into the `bin` folder, next to `SniperElite4_DX12.exe`.
   The mod only works from there: if it can't find the game next to it, it says so and stops.
3. Copy the zip's `missions` folder into `bin` as well, so `bin\missions\on_the_double\` exists.
   Without it, the mod works but ON THE DOUBLE is left out. See [Adding missions](#adding-missions).

**Updating from an earlier version?** Close the game and SE4AIM, then replace both `SE4AIM.exe` and `bin\missions\on_the_double\`.
0.7.1 comes with version 4 of ON THE DOUBLE. **Replace both:** with only one of them updated, ON THE DOUBLE is left out of the DLC missions. Your settings in `config\` are kept.

**The scope glint's size, when updating from 0.6.x.** The PvP scope glint is now half the size, but SE4AIM keeps the settings you already have.
To get the new size, close SE4AIM, open `bin\config\three_core.ini` in Notepad, and change `pvp_scope_glint_size=35` to `pvp_scope_glint_size=18`.
If that line isn't in the file, you don't need to do anything. Each player does this on their own PC.

Windows may warn that the program is from an unknown publisher, because it isn't signed.
Choose **More info** → **Run anyway** if you trust the download.

## 3. Add it to Steam as a non-Steam game (optional)

You can skip this step on Windows and start `SE4AIM.exe` straight from the `bin` folder.
Adding it to Steam lets you start the mod from your Steam library like any other game. **It is recommended on Linux and for Big Picture mode.**

1. In Steam, open **Games** → **Add a Non-Steam Game to My Library…**
2. Click **Browse…**, go to the game's `bin` folder and select `SE4AIM.exe`.
3. Make sure `SE4AIM.exe` is ticked in the list, then click **Add Selected Programs**.
4. In your library, right-click the new **SE4AIM** entry → **Properties…**
   - Change the name to something like **Sniper Elite 4: Axis Invasion Mode**.
   - Check that **Start In** is the `bin` folder, in quotes. Steam fills this in for you; fix it if it's different.
   - Leave **Launch Options** empty.

Steam may show the entry without artwork. [STEAM_ART.md](STEAM_ART.md) has a matching set of pictures and shows where each one goes.

## 4. Play

1. Start `SE4AIM.exe` in the `bin` folder. If you added it to Steam, start **Sniper Elite 4: Axis Invasion Mode** from your library instead. Don't use the normal Sniper Elite 4 entry.
2. SE4AIM starts the DirectX 12 version of Sniper Elite 4 through Steam. It starts Steam too if it isn't running yet.
   Your play time and achievements still count for Sniper Elite 4.
3. SE4AIM has no window. When it is working, the main menu shows AXIS INVASION MODE (AIM) and the version at the bottom right. It closes by itself when the game closes.
4. To play without the mod, start the normal Sniper Elite 4 entry instead.
   If the DirectX 12 version of the game is already running, start SE4AIM and it attaches to it.

### Hosting and joining

- **The host** starts a campaign mission in co-op as usual and picks an Allied character.
  The lobby's **SET MISSION PARAMETERS** row has the session options: DIFFICULTY, TIME OF DAY, INVADERS ON/OFF, PvP scope glint and PvP tagging.
- **To join as the Allied partner,** use **BROWSE GAMES**.
- **To join as the invader,** use **BROWSE INVASIONS** and pick an Axis character.

## Settings

`bin\config\three_core.ini` holds the mod's settings. The mod creates it on first start, and the file explains each line.
If you change it, make the same change on every player's machine.
`refresh_hz`, from older versions, no longer does anything: the DirectX 12 version of the game ignores it.
`bin\config\SE4AIM_tod.ini` holds the look of each mission at each TIME OF DAY: its sky, light, fog and lamps.
It explains each value too. Looks you changed yourself are kept when you update.
Mission 3's night uses a night version of the mission's lighting. SE4AIM makes it the first time it's needed, which takes a few seconds, and keeps it in `bin\baked_cache\` for next time.
`bin\config\blocked_players.txt` is your block list: one Steam ID to a line. BLOCK PLAYER and UNBLOCK PLAYER in the game change it, or you can edit it yourself.
To block someone you met earlier, copy their line from `recent_players.txt`, which lists the last 20 players you met.
`bin\config\aim_rewards.txt` is there only if you ticked AIM REWARDS. It holds the key that lets your game report your results, so don't share that file.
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
| `player_card.log` | PLAYER PROFILES and its buttons. |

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

1. Close the game. SE4AIM closes with it.
2. Delete `SE4AIM.exe`, `hat_colours.asr` and the `config`, `log`, `missions` and `baked_cache` folders from `bin`.
   If there is an `aim_saves` folder, it is from 0.6.5 and may still hold ON THE DOUBLE saves. Delete it too if you don't want them.
3. If you added it to Steam, remove the non-Steam entry from your library.

The mod never changes the game's own files, so nothing else needs undoing. If you opted in to AIM REWARDS, you can delete your results at [aimleaderboard.com/manage](https://aimleaderboard.com/manage). Your saves and profile stay where they are.
If anything looks wrong afterwards, use **Properties** → **Installed Files** → **Verify integrity of game files** on Sniper Elite 4 in Steam.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| A message says "Put SE4AIM.exe in the same folder as SniperElite4_DX12.exe" | Move `SE4AIM.exe` into the game's `bin` folder. If you start it from Steam, fix the non-Steam entry's **Start In** too. |
| The game starts but nothing is changed | Make sure the game is the DirectX 12 version (`SniperElite4_DX12.exe`) and that all players have the same SE4AIM version. |
| A message says SE4AIM is already running | It has no window, so this is normal if the game is open. If the game is closed, wait a few seconds and try again, or end `SE4AIM.exe` in Task Manager. |
| ON THE DOUBLE is missing from the DLC missions | `SE4AIM.exe` and `bin\missions\on_the_double\` are from different versions. Replace both with the ones from the latest download. |
| **TIME OF DAY** shows **NOT AVAILABLE** | Time of Day couldn't start on this machine. Close the game and SE4AIM and start again. If it still shows, please send us the `log` folder. |
| Antivirus blocks or deletes `SE4AIM.exe` | The mod changes another program's memory while it runs, which some antivirus programs flag. Add an exception only if you trust the download. |
| Something else | Open an issue with the logs, as described above. |
