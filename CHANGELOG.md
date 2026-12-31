# Changelog

## 0.7.1 (31 December 2026)

**Update `SE4AIM.exe` and the `missions` folder together.** This version needs version 4 of ON THE DOUBLE, and version 4 needs this version.

- **Axis traps no longer go off for the invader.** The soldiers' tripmines and landmines pass the invader over, as the soldiers already did. A blast that someone else sets off still hurts.
- **The invader can no longer play the mission.** They can't search bodies or ammo crates, pick up ammo or other items, carry or booby-trap bodies, place satchel charges, use generators, or set off objectives and their speech.
- **COSMETICS,** a new page with headwear for your Allied and your Axis sniper, colours for six of the hats, and titles.
- **An Axis loadout and character of your own,** with AXIS LOADOUT on the loadout page.
- **AIM REWARDS, optional and off until you tick it.** Wins and losses against other snipers count towards the [leaderboard](https://aimleaderboard.com), hat colours, earned titles and the month's gold and camouflage top hats. [NOTICE.md](NOTICE.md#your-data) says what is sent and shown.
- **Messages on the screen:** ENEMY SNIPER HAS INVADED for the Allied players, INVADING AN ENEMY SNIPER for the invader, and YOUR PARTNER HAS JOINED.
- **You are told when the host is on your block list,** in the lobby chat and on the screen. Only you see it.
- **SE4AIM has no window any more.** It runs in the background and writes to its log. A message box appears only if it can't start or is already running.
- **ON THE DOUBLE version 4:**
  - Harry finds his own way out. He hides from soldiers, waits for a gap, and runs when it's clear.
  - The mission is lost if Harry can't get out.
  - Compound's optional objectives are back: "Kill the Snipers" and "Neutralise the munition trucks".
  - Fixed: the last objective was called "Find the Partisan spy". It now tells you to get to the extraction point ([issue 3](https://github.com/adiwrites-stack/SE4AIM/issues/3)).
- **Changed in the updated 0.7.1 download (1 January 2027).** If you downloaded 0.7.1 before that, download it again. Only `SE4AIM.exe` is different.
  - ON THE DOUBLE: when one of Harry's guards is dead and the other is out of the way, Harry makes for the gate. Before, he waited until both were dead.
  - ON THE DOUBLE: while he waits, Harry no longer moves to cover farther from the gate.
  - ON THE DOUBLE: Harry no longer stays crouched after you restart a checkpoint, and his guards find their way back to him better.
  - COSMETICS: the gold and camouflage top hats are listed only if you have earned them.
- **Fixed: the invader could see the host's place for a moment** before arriving at their own.
- **The refresh rate setting is gone.** The DirectX 12 version of the game ignores it.

Most of this was played in test builds, and ON THE DOUBLE was played with the updated download. Not confirmed in play: the two top hats being hidden, the new name of the last objective, landmines (only tripmines came up in the test), rigging a generator, and the block list message.

## 0.7.0 (23 December 2026)

**From 0.7.0, all development effort goes into the DirectX 12 version of the game.** 0.6.10 is the last version for DirectX 11, and it stays available on the [releases page](https://github.com/adiwrites-stack/SE4AIM/releases/tag/v0.6.10).
If you really need a DirectX 11 version, contact me by [opening an issue](https://github.com/adiwrites-stack/SE4AIM/issues), and I will see what I can do closer to the 1.0 release.

- **The mod now runs on the DirectX 12 version of the game.** SE4AIM starts it for you.
- **Kill cams between players:** the mod's kill cam plays only for a shot that downs the other player. Before, any hit could start one. It plays on the shooter's screen only.
- **TIME OF DAY was rebuilt for DirectX 12,** with new looks for the missions. Only Mission 3's night lighting is still kept on disk. Files for other missions in `baked_cache` are from 0.6.10 and can be deleted.
- **SET MISSION PARAMETERS takes the place of CHOOSE DIFFICULTY** in the co-op lobby, so the rows below it no longer move. DIFFICULTY is its first row, and CUSTOMISE DIFFICULTY opens the game's own pages. Leaving the page no longer changes the difficulty to CUSTOM.
- **Fixed in the updated 0.7.0 download (23 December):** SET MISSION PARAMETERS could show a different difficulty from the one chosen when the lobby was created. For example, SNIPER ELITE showed as CUSTOM. It now reads the difficulty the same way as the game's own lobby. Not confirmed in play yet.
- **Traps go by side.** An Allied player's mine no longer goes off for the other Allied player.
- **The Allied players share their soldier and environment tags.** The invader doesn't see them, and they don't see the invader's.
- **The PvP scope glint stays on** while the other player aims at you, instead of flashing once. It is also half the size: see [INSTALL.md](INSTALL.md) if you are updating.
- **PvP tags go after 10 seconds** on slower machines too.
- **The invader can't melee-kill German soldiers.**
- **PLAYER PROFILES** in the pause menu works with three players, with NEXT PLAYER to switch between them.
- **Block list.** BLOCK PLAYER keeps a player out of the games you host.
- **The lobby has your own name again,** with "(AIM)" after it.
- **BROWSE INVASIONS doesn't list a lobby that already has an invader.** If two join at almost the same time, the second plays an Allied character.
- **The Allied partner always starts beside the host,** and black screens during an arrival end on time.
- **Sounds near the invader:** hiding the invader's own sounds no longer also drops other players' sounds.
- **Menus:** the mod waits for the game to finish loading its menus before adding to them. This is meant to fix a controller that stopped working in the main menu.
- **ON THE DOUBLE:** "Help Harry escape" completes about 30 m past the gate. The mission files are unchanged (version 3).

Most of this was played in test builds with two and three players, on Windows and Bazzite. 0.7.0 itself is the last of those builds with the version number and the new glint size built in, and hasn't been played as such. Not confirmed in play yet: a blocked player being removed, "Help Harry escape" completing earlier, the controller fix, and the new moon rays (Missions 3 and 6) and sun (Missions 4 and 7).

## 0.6.10 (22 December 2026)

- **TIME OF DAY: darker places at night are fixed.** In the nights of Missions 6, 10 and 11, rooms, tunnels and shade were almost black, and Mission 11's far mountains kept a warm daytime glow. They now use a night version of the mission's lighting, as Mission 3 already did. SE4AIM makes it the first time it's needed, which takes a few seconds, and keeps it in a new `baked_cache` folder. Looks you changed in `SE4AIM_tod.ini` are kept.
- **The mod's name and version on the main menu,** at the right end of the bar that holds EXIT GAME. Under it, NEW VERSION shows when there is a newer SE4AIM, and NEW MISSION or MISSION UPDATE when se4-missions has something you don't have. SE4AIM reads that mission list from GitHub at start, and downloads nothing.
- **ON THE DOUBLE version 3.** The spy's body is in a new place, and "The informant. I'm sorry." now plays when you reach it, also after loading a save. The Major's document now says "inform Il Duce".
- **Fewer ways to crash.** Several things the mod did alongside the game now happen as part of the game's own work: the chat lines, leaving to the menu, the bleedout countdown and ON THE DOUBLE's events. Changes to the game's code are made only when no game thread is running through them. Memory near the game is set aside once at the start, and nothing is freed while the game runs.

The menu text and the spy line were seen working in play before they went into this build. The spy's new place, the new night looks, the crash fixes and this build as a whole haven't been played yet. Every player in the session should use this version.

## 0.6.9 (21 December 2026)

- **Changed: how a player without the mod is removed.** A host's game crashed as SE4AIM was removing a player who had joined without the mod. The chat message and the removal now run as part of the game's own work instead of alongside it, which was the likely cause.

What players see is the same: a joiner without the mod is told in the chat, then removed about 15 seconds later.

Added to the 0.6.9 download on 22 December:

- **The SE4AIM window shows the version in green.**
- **Update check.** At start SE4AIM asks GitHub which release is the latest. If there is a newer one, a yellow line in the window says so. This is the mod's only internet connection of its own. If GitHub can't be reached, nothing else changes. This has not been played yet, so please report it if the host's game still crashes. The host is the one who needs this fix, but everyone should use the same version. ON THE DOUBLE is unchanged (version 2).

## 0.6.8 (21 December 2026)

- **Fixed: TIME OF DAY did nothing on some machines.** Time of Day could fail to get the memory it needs in the game. That player always saw the mission's normal time, and when they hosted, so did everyone else. SE4AIM now sets that memory aside as soon as the game starts.
- **New: the TIME OF DAY row shows NOT AVAILABLE** if Time of Day couldn't start on your machine, instead of offering choices that do nothing.

The player who reported this has confirmed the fix. ON THE DOUBLE is unchanged (version 2).

## 0.6.7 (21 December 2026)

Adjustments to **TIME OF DAY**, mostly because some nights were too dark:

- **Night:** new light, sky or lamp settings for Missions 1, 3, 6, 10 and 13. Missions 1 and 3 are brighter.
- **Day:** new sky, light or fog settings for Missions 4, 8 and 12. In Mission 4 the far mountains now fade into the haze instead of standing out against the sky.
- **The settings file has moved.** `SE4AIM_tod.ini` is now in `config\` with the other settings, and SE4AIM moves yours there by itself. Looks you changed are kept, and looks you never changed get the new values.

Most of the new looks were seen in play while they were being tuned, but this finished version hasn't been played yet. ON THE DOUBLE is unchanged (version 2).

## 0.6.6 (21 December 2026)

- **Fixed: loading an ON THE DOUBLE save could give a black screen.** The likely cause was the Continue Campaign fix in 0.6.5, which could change the mission while a save was loading. It has been removed.
- **Fixed: a loaded ON THE DOUBLE save had Compound's objectives.** ON THE DOUBLE's own objectives now load with its saves. It is also ready sooner after the game starts, and the SE4AIM window says when its saves can be loaded.
- **Fixed: San Celini Island could lose its objectives** in 0.6.4 and 0.6.5 when ON THE DOUBLE was installed.
- **Changed: how Continue Campaign is kept off ON THE DOUBLE.** Once the game has closed, SE4AIM sets Continue Campaign to the mission of your newest normal save. This is a small edit to your game profile, and the profile from before is kept beside it. SE4AIM must still be open when you close the game.
- **Your ON THE DOUBLE saves stay in the game's own folder.** Saves that 0.6.5 moved to `aim_saves` are put back the next time SE4AIM starts the game. If the game has since used the same slot for another save, the moved one stays in `aim_saves`.

Loading saves and Continue Campaign were checked in play on one Windows PC. The black screen was never reproduced, so please report it if you still see it. ON THE DOUBLE is unchanged (version 2).

## 0.6.5 (21 December 2026)

- **Fixed: the game ran at 60 Hz on faster screens.** When SE4AIM starts the game, it now passes on your main monitor's refresh rate. A new setting, `refresh_hz` in `config\three_core.ini`, can set a fixed rate or turn this off. It belongs to each machine and doesn't need to match.
- **Fixed: Continue Campaign went to ON THE DOUBLE in the normal game.** SE4AIM now keeps Continue Campaign on your last normal mission. Saves made in ON THE DOUBLE are moved to a new `aim_saves\` folder when the game closes, and put back the next time SE4AIM starts the game. SE4AIM never edits your profile.

The Continue Campaign fix has been seen working in play. The refresh rate change hasn't been confirmed yet. ON THE DOUBLE is unchanged (version 2).

## 0.6.4 (21 December 2026)

- **Fixed: missions had no objectives.** In 0.6 to 0.6.3, with ON THE DOUBLE installed, other missions lost their objectives: the map's objective list and its TAB SHOW OBJECTIVES prompt were missing. ON THE DOUBLE's changes to a level now apply only on its own map, Compound.

This was seen fixed in play, with the host alone, on Viaduct and in ON THE DOUBLE. Every player needs to update.

ON THE DOUBLE is unchanged (version 2).

## 0.6.3 (20 December 2026)

- **Fixed: the partner bleedout countdown was wrong after a kill cam.** The slow-motion kill cam held up the timer on the invader's machine, so the countdown there jumped to a high number, ran too fast and finished late. It now runs on real time on every machine.
- **Fixed: the camping ring wasn't drawn on the map.** The "Kill the Sniper" or "Kill the Invader" objective showed the right place, but its 80 m search ring was missing.

If you changed `allied_bleedout_seconds` in `config\three_core.ini`, it must be the same on every player's machine.

ON THE DOUBLE is unchanged (version 2).

## 0.6.2 (20 December 2026)

- **Fixed: the invader stayed in the lobby after the mission was over.** When the results screen appears, the invader now leaves by themselves about 6 seconds later, whether they are alive or dead. Before, they could follow the host into the next mission's lobby.

ON THE DOUBLE is unchanged (version 2).

## 0.6.1 (20 December 2026)

- **Fixed: the invader could start close to the host.** If the game placed the invader a little way from the host, the mod left them there. Now every arriving invader is moved to a place at least 200 m from both Allied players and next to a German soldier. If no soldier is far enough away after 20 seconds, the mod uses the one farthest from both.
- **The invader's screen stays black** until they are at their starting place.

ON THE DOUBLE is unchanged: the download has version 2, as in 0.6. Every player needs to update.

## 0.6 (20 December 2026)

The first public release.

**New since the 0.5.4 test version:**

- **Bleedout countdown.** With two Allied players and an invader in the mission, a countdown shows on all three screens while an Allied player is down. They have 60 seconds to be revived before the invader wins.
- **The camping ring works.** The 80 m search ring now appears on the map, and it belongs to the "Kill the Sniper" or "Kill the Invader" objective.
- **Late partners start beside the host.** A partner who joined after the invader could start far away, beside the invader.
- **PvP scope glint is smaller and less bright,** so the player behind the scope can be seen. The `pvp_scope_glint_brightness` and `pvp_scope_glint_size` settings change it.
- **ON THE DOUBLE version 2.** It comes with the download and replaces version 1, which 0.6 no longer accepts.

[README.md](README.md) has the full list of features, and [KNOWN_ISSUES.md](KNOWN_ISSUES.md) has the open problems.
