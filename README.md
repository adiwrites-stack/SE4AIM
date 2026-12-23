# Axis Invasion Mode (SE4AIM)

**An unofficial, fan-made mod for Sniper Elite 4: three-player campaign co-op where the third player invades as an Axis sniper.**

Two Allied players play a campaign mission together, as the game already allows.
A third player joins as an Axis sniper whose job is to hunt them down.
The invader is hidden from the Allied players' markers, ignored by the German soldiers, and free to shoot and stab both of them.
The Allied players have to finish the mission while watching their backs.

> **The current version is 0.7.0, for the DirectX 12 version of the game.** [Download it here](https://github.com/adiwrites-stack/SE4AIM/releases/latest), then follow [INSTALL.md](INSTALL.md).
> It has been played on three machines, but not every feature has been tested in every mission, so expect some bugs.
> [KNOWN_ISSUES.md](KNOWN_ISSUES.md) lists the ones we know about, and [TESTING.md](TESTING.md) shows what to check and how to send logs.

> **From 0.7.0, all development effort goes into the DirectX 12 version of the game.** 0.6.10 is the last version for DirectX 11, and it stays available on the [releases page](https://github.com/adiwrites-stack/SE4AIM/releases/tag/v0.6.10).
> If you really need a DirectX 11 version, contact me by [opening an issue](https://github.com/adiwrites-stack/SE4AIM/issues), and I will see what I can do closer to the 1.0 release.

This is a private co-op mod for playing with friends. Every player in the session must run it.
It is not affiliated with or endorsed by Rebellion. See [NOTICE.md](NOTICE.md).

## What it changes in the game

### The session

- **Three players in a campaign mission:** the host, one Allied partner and one Axis invader. The game normally allows two. If the host would prefer having three allied players in the session (firstly good for you for having friends), then setting **INVADERS** to **OFF** in **SET MISSION PARAMETERS** will allow three co-op players.
- **Choose your side on the character screen.** The screen gets ALLIED and AXIS tabs.
  - The host always plays an Allied character.
  - Joining through **BROWSE INVASIONS** puts you on the AXIS tab as the invader.
  - Joining through **BROWSE GAMES** makes you the Allied partner.
- **Axis characters have proper German heads**, and the invader keeps the character they chose into the mission.
- **BROWSE INVASIONS** is a new button that lists only sessions with a seat for an invader.
- **BROWSE GAMES searches worldwide** instead of only nearby regions.
- **Private Lobby is off by default**, so friends can find the lobby.
- **Everyone needs the mod.** A joiner without it is told so in the chat after about 20 seconds, then removed about 15 seconds later.
- **The Allied partner starts beside the host,** not beside the invader, also when they join late.
- **BROWSE INVASIONS shows only lobbies with a free invader seat.** If two players join as the invader at almost the same time, the second one plays an Allied character instead.
- **The lobby keeps your own name.** It is the game name you type, or your Steam name, with "(AIM)" after it.
- **PLAYER PROFILES** in the pause menu works with three players. NEXT PLAYER switches between the others.
- **Block list.** BLOCK PLAYER on a player's card keeps them out of the games you host. UNBLOCK PLAYER takes them off the list again.
- **A short cooloff between invasions.** When an invasion ends, the host's lobby is closed to new joiners for 30 seconds.

### Lobby options (SET MISSION PARAMETERS)

This row takes the place of CHOOSE DIFFICULTY in the co-op lobby. The host's choices are sent to everyone who joins.

- **DIFFICULTY**, from CADET to AUTHENTIC PLUS, or CUSTOM. With CUSTOM, a CUSTOMISE DIFFICULTY row opens the game's own pages for it.
- **INVADERS ON/OFF.** With OFF, the AXIS tab is locked and the lobby does not appear in BROWSE INVASIONS.
- **TIME OF DAY**, including night, where soldiers see less far.
- **PvP scope glint:** whether a sniper scope glints when it is aimed at another player. The glint stays on for as long as they aim your way, and is smaller than an enemy sniper's.
- **PvP tagging:** whether players can tag each other with binoculars. A tag on a player lasts 10 seconds.

### The hunt

- **The invader arrives well away from the Allied players**, at least 200 m from both and next to a German soldier. Their screen stays black until they are there.
- **The German soldiers ignore the invader.** They don't see or hear the invader and don't treat the invader as a threat.
- **Hidden markers.** On the Allied players' screens the invader's map icon, minimap icon and chevron are hidden. The two Allied players still see each other.
- **Player against player:**
  - The invader and the Allied players can shoot and melee-kill each other.
  - The invader can't melee-kill the German soldiers.
  - The Allied players can't hurt each other unless the difficulty already has friendly fire on.
- **Traps and tags go by side:**
  - An Allied player's mine goes off for the invader and not for the other Allied player, who can defuse it. The invader's mine goes off for both Allied players.
  - The two Allied players share their soldier and environment tags. The invader doesn't see them, and the Allied players don't see the invader's.
  - Placing an environment tag tells you its distance.
- **Intel can give the invader away.** Picking up a duty roster or a sniper report shows the invader on the map for 30 seconds.
- **Objectives:**
  - The invader's list has only "Superior orders" and "Kill the Sniper".
  - The Allied players keep the mission's objectives and get "Kill the Invader".
- **Bleeding out and endings:**
  - With two Allied players, a downed one has 60 seconds to be revived. A countdown shows on every player's screen.
  - The other players are told when the enemy sniper is bleeding out.
  - Any player bleeding out ends the invasion, and a victory card names who won.
  - The invader dying without bleeding out, for example in a fall, counts as an Allied win and doesn't fail the mission.
  - When the mission itself ends, the invader leaves the lobby by themselves a few seconds after the results screen appears.
  - A short closing shot of the player who is bleeding out plays for the losing side, and for the invader on a win.
- **Kill cams:**
  - A shot that downs another player can play a kill cam, on the shooter's screen only.
  - A soldier kill cam plays only on the shooter's screen, so the other players keep control.

### Camping

A player who stays in one small area for too long gets found out.

1. **Heartbeat warnings** come first.
2. **An 80 m search ring** appears on the other side's map, about a minute before the camper is revealed. It belongs to their "Kill the Sniper" or "Kill the Invader" objective.
3. **The camper is revealed** on the other side's map: the host after 7½ minutes, the invader after 11½.
4. **The paranoia sounds** follow: whistles, distant gunfire and heartbeats.
5. **An invader who camps for 20 minutes** stops being hidden from the soldiers.

Moving far enough away clears the camp, and the clock starts again.

The paranoia sounds are played by the game from its own sound files. The mod ships no game audio.

### Missions

- The mod reads extra missions from a `missions\` folder next to it.
  - Each mission is a few small text (JSON) files.
  - The mission's mechanics are in the mod itself.
- The first mission is **ON THE DOUBLE**:
  - It is played on the Compound map and is listed with the DLC missions.
  - The story: Harry Hawker has been captured. A partisan spy sent to free him has gone missing. You find out what happened, then cover Harry's escape.
  - The spoken lines are cut at run time from the player's own copy of the game, so the mission files hold no game audio.
- ON THE DOUBLE comes with the download. Other missions can be installed by hand (see [INSTALL.md](INSTALL.md#adding-missions)).
- The separate [Quality of Life pack](https://github.com/adiwrites-stack/se4-qol) can download them for you from [se4-missions](https://github.com/adiwrites-stack/se4-missions).

### Housekeeping

- **Starts everything for you.** SE4AIM starts Steam if it isn't running, then starts the game.
- **Its name and version on the main menu,** at the right end of the bar that holds EXIT GAME.
- **Tells you about updates.** The window shows the running version in green. If a newer version is on GitHub, a yellow line says so, and the main menu shows NEW VERSION under the mod's name. NEW MISSION or MISSION UPDATE shows there when [se4-missions](https://github.com/adiwrites-stack/se4-missions) has a mission you don't have, or a newer version of one.
- **Your screen's refresh rate.** When SE4AIM starts the game, it starts it at your main monitor's refresh rate, so a fast screen isn't held at 60 Hz.
- **Puts the game back when it exits.** It changes the game only in memory while it runs and never edits the game's own files. The one thing it edits is Continue Campaign in your profile, described below.
- **Keeps added missions out of the normal game.** After you play ON THE DOUBLE, Continue Campaign goes to the mission of your newest normal save. SE4AIM sets this in your game profile once the game has closed, so leave its window open until then. It keeps the profile from before as `slot0.sav.before_continue_fix` and `slot1.sav.before_continue_fix`, in the game's save folder.
- **A tidy game folder.** The mod adds only its own executable and four folders next to it:
  - `config\`
  - `log\`
  - `missions\`
  - `baked_cache\`: the night version of Mission 3's lighting for TIME OF DAY, made the first time it is needed

## Requirements

- **Sniper Elite 4 on Steam, for Windows.** The mod starts and uses the DirectX 12 version of the game, `SniperElite4_DX12.exe`, so your graphics card has to support DirectX 12. The DirectX 11 version is not supported from 0.7.0 on.
- **Windows 10 or 11.** The .NET Framework 4 the mod needs is part of Windows.
- **Every player in the session needs the same SE4AIM version.**

**Linux:** tested on Bazzite with Steam, on an ROG Ally and a mini PC. SteamOS (Steam Deck) has not been tested, but is very similar.

## Install

The short version:

1. [Download the latest release](https://github.com/adiwrites-stack/SE4AIM/releases/latest), and copy `SE4AIM.exe` and the `missions` folder into the game's `bin` folder, next to `SniperElite4_DX12.exe`.
2. Add it to Steam as a non-Steam game.
3. Start the game from that entry.

[INSTALL.md](INSTALL.md) has every step, including the non-Steam game setup, adding missions and removing the mod.
[TESTING.md](TESTING.md) has the testing checklist and how to share logs.
[KNOWN_ISSUES.md](KNOWN_ISSUES.md) lists the problems we already know about.
[CHANGELOG.md](CHANGELOG.md) says what each version contains.

## How it works

SE4AIM is a small Windows program that waits for Sniper Elite 4 to start, then changes the game's rules in memory while you play.

- **Game files:** it does not edit, replace or redistribute any of them.
- **Its own changes:** they are undone when you close it.
- **Network:** its only internet connections of its own are the update checks. At start it asks GitHub which SE4AIM release is the latest, and reads the list of missions in se4-missions. Nothing is downloaded.

## Legal

Sniper Elite 4 and its content are the property of Rebellion. This project is not affiliated with Rebellion.
This repository and the mod contain no Rebellion game files, audio, art or code.
You need your own legitimate copy of Sniper Elite 4 to use it.
Read [NOTICE.md](NOTICE.md) before using or sharing the mod.

## Licence

SE4AIM is released under the [MIT License](LICENSE). The licence covers this project's own work only, never Rebellion's game or its content.
