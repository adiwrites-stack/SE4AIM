# Axis Invasion Mode (SE4AIM)

**An unofficial, fan-made mod for Sniper Elite 4: three-player campaign co-op where the third player invades as an Axis sniper.**

Two Allied players play a campaign mission together, as the game already allows.
A third player joins as an Axis sniper whose job is to hunt them down.
The invader is hidden from the Allied players' markers, ignored by the German soldiers, and free to shoot and stab both of them.
The Allied players have to finish the mission while watching their backs.

> **Status: 0.5.4 is in testing.** No download is published yet. Many of the features below are built but have not yet been played in a full session.
> Expect bugs. If you are one of the first players, [TESTING.md](TESTING.md) lists what to check and how to send logs.

This is a private co-op mod for playing with friends. Every player in the session must run it.
It is not affiliated with or endorsed by Rebellion. See [NOTICE.md](NOTICE.md).

## What it changes in the game

### The session

- **Three players in a campaign mission:** the host, one Allied partner and one Axis invader. The game normally allows two.
- **Choose your side on the character screen.** The screen gets ALLIED and AXIS tabs.
  - The host always plays an Allied character.
  - Joining through **BROWSE INVASIONS** puts you on the AXIS tab as the invader.
  - Joining through **BROWSE GAMES** makes you the Allied partner.
- **Axis characters have proper German heads**, and the invader keeps the character they chose into the mission.
- **BROWSE INVASIONS** is a new button that lists only sessions with a seat for an invader.
- **BROWSE GAMES searches worldwide** instead of only nearby regions.
- **Private Lobby is off by default**, so friends can find the lobby.
- **Everyone needs the mod.** A joiner without it is told so in the lobby chat, then removed.
- **A short cooloff between invasions.** When an invasion ends, the host's lobby is closed to new joiners for 30 seconds.

### Lobby options (SET MISSION PARAMETERS)

A new row in the lobby. The host's choices are sent to everyone who joins.

- **INVADERS ON/OFF.** With OFF, the AXIS tab is locked and the lobby does not appear in BROWSE INVASIONS.
- **TIME OF DAY**, including night, where soldiers see less far.
- **PvP scope glint:** whether a sniper scope glints when it is aimed at another player.
- **PvP tagging:** whether players can tag each other with binoculars. A tag on a player lasts 10 seconds.

### The hunt

- **The invader arrives well away from the Allied players**, at least about 200 m from both.
- **The German soldiers ignore the invader.** They don't see or hear the invader and don't treat the invader as a threat.
- **Hidden markers.** On the Allied players' screens the invader's map icon, minimap icon and chevron are hidden. The two Allied players still see each other.
- **Player against player:**
  - The invader and the Allied players can shoot and melee-kill each other.
  - The Allied players can't hurt each other unless the difficulty already has friendly fire on.
- **Each player's own traps and tags:**
  - A mine shows its icon only to the player who placed it, and goes off for anyone else who walks into it.
  - An environment tag is seen only by the player who placed it, and placing one tells you its distance.
- **Intel can give the invader away.** Picking up a duty roster or a sniper report shows the invader on the map for 30 seconds.
- **Objectives:**
  - The invader's list has only "Superior orders" and "Kill the Sniper".
  - The Allied players keep the mission's objectives and get "Kill the Invader".
- **Bleeding out and endings:**
  - A downed Allied player has longer to be revived (80 seconds by default).
  - The other players are told when the enemy sniper is bleeding out.
  - Any player bleeding out ends the invasion, and a victory card names who won.
  - The invader dying without bleeding out, for example in a fall, counts as an Allied win and doesn't fail the mission.
  - A short closing shot of the player who is bleeding out plays for the losing side, and for the invader on a win.
- **Kill cams:**
  - Shooting another player can play a kill cam.
  - A soldier kill cam plays only on the shooter's screen, so the other players keep control.

### Camping

A player who stays in one small area for too long gets found out.

1. **Heartbeat warnings** come first.
2. **An 80 m search ring** appears on the other side's map, about a minute before the camper is revealed.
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
- Missions can be installed by hand (see [INSTALL.md](INSTALL.md#adding-missions)).
- The separate [Quality of Life pack](https://github.com/adiwrites-stack/se4-qol) can download them for you from [se4-missions](https://github.com/adiwrites-stack/se4-missions).

### Housekeeping

- **Starts everything for you.** SE4AIM starts Steam if it isn't running, then starts the game.
- **Puts the game back when it exits.** It changes the game only in memory while it runs and never edits the game's files.
- **A tidy game folder.** The mod adds only its own executable and three folders next to it:
  - `config\`
  - `log\`
  - `missions\`

## Requirements

- **Sniper Elite 4 on Steam, for Windows.** The mod attaches to `SniperElite4_DX11.exe`, so the DirectX 12 version of the game is not supported.
- **Windows 10 or 11.** The .NET Framework 4 the mod needs is part of Windows.
- **Every player in the session needs the same SE4AIM version.**

Linux through Proton or Wine: 0.5.3 has run on a Bazzite PC. 0.5.4 has not been confirmed there, and the Steam Deck has not been tested.

## Install

The short version:

1. Put `SE4AIM.exe` in the game's `bin` folder, next to `SniperElite4_DX11.exe`.
2. Add it to Steam as a non-Steam game.
3. Start the game from that entry.

[INSTALL.md](INSTALL.md) has every step, including the non-Steam game setup, adding missions and removing the mod.
[TESTING.md](TESTING.md) has the testing checklist and how to share logs.
[KNOWN_ISSUES.md](KNOWN_ISSUES.md) lists the problems we already know about.

## How it works

SE4AIM is a small Windows program that waits for Sniper Elite 4 to start, then changes the game's rules in memory while you play.

- **Game files:** it does not edit, replace or redistribute any of them.
- **Its own changes:** they are undone when you close it.
- **Network:** it makes no internet connections of its own.

## Legal

Sniper Elite 4 and its content are the property of Rebellion. This project is not affiliated with Rebellion.
This repository and the mod contain no Rebellion game files, audio, art or code.
You need your own legitimate copy of Sniper Elite 4 to use it.
Read [NOTICE.md](NOTICE.md) before using or sharing the mod.

## Licence

SE4AIM is released under the [MIT License](LICENSE). The licence covers this project's own work only, never Rebellion's game or its content.
