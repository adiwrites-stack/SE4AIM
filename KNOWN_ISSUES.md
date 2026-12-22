# Known issues

These are the problems we already know about in the current version, 0.6.10.
You don't need to report them again, unless you see something different from what is described here.

Found something new? See [Sharing logs](TESTING.md#sharing-logs).

## The invader and the Germans

- **The invader sets off mines placed by the Axis.** The soldiers ignore the invader, but their traps don't.
- **The invader can't walk through German soldiers.** They still block the way, for example in doorways and on stairs.
- **The invader can still melee-kill German soldiers.** This is meant to be switched off for the invader.
- **Partisans are not handled yet.** In missions with partisans, they may react to the invader and start a fight.

## Between players

- **Mission speech can be heard by the other side.** When a character comments on something, such as "Train tracks", the line can be heard between the invader and an Allied player.
- **There is no kill cam for a melee kill on another player.** Kill cams between players are for shots only.

## Missions

- **Allagra Fortress:** the ending has no special handling for an invader yet.
- **ON THE DOUBLE** is designed for one Allied player, with or without an invader. It has not been tested with an Allied partner.
  Its mission files were rebuilt for 0.6 and the new version has not been played through yet.
- **ON THE DOUBLE from a save:** Harry's two guards may stand well away from him, or walk off, after a save is loaded.
- **Crashes were reported in 0.6.5 and 0.6.6,** and their cause isn't known. The one in 0.6.6 was on Bazzite, on the way back to the lobby after many mission changes in one sitting. If the game crashes, copy the `log` folder before you start SE4AIM again, because each start overwrites it.
- **An invader's death in a scripted event may still fail the mission** for the Allied players. Falls are handled, and so was the explosion that ends Viaduct. Other missions' explosions have not been tested.

## Joining

- **With INVADERS OFF, the third player may not start next to the other two.** This can happen when three Allied players are together in the pre-mission area and the mission then starts.
- **Different SE4AIM versions are not refused.** The host removes a joiner who doesn't have the mod, but doesn't compare version numbers. Check that everyone has the same version.
- **The invader can stay in the lobby's player list for about 15 seconds** after an invasion ends.

## Fixed, but not yet confirmed in play

Please tell us if you still see any of these:

- The camping ring isn't drawn on the map, although "Kill the Sniper" or "Kill the Invader" is shown there. Changed in 0.6.3.
- The bleedout countdown jumps or runs at the wrong speed, mostly on the invader's screen after a kill cam. Changed in 0.6.3.
- The invader starts near an Allied player, or appears next to the host for a moment before moving to their starting place. Changed again in 0.6.1.
- The game runs at 60 Hz on a faster screen. Changed in 0.6.5, when SE4AIM starts the game. A game started before SE4AIM keeps its rate.
- Loading an ON THE DOUBLE save gives a black screen. Changed in 0.6.6.
- Continue Campaign still goes to ON THE DOUBLE or Compound in the normal game, on Bazzite or another Linux system. Changed in 0.6.6 and checked on Windows only.
- A mission is too dark at night, or its sky or light looks wrong at a chosen TIME OF DAY. Changed in 0.6.7, and for the nights of Missions 6, 10 and 11 in 0.6.10.
- The game crashes during a session. Changed in 0.6.10, where several of the likely causes were made safer.
- The host's game crashes when a player without the mod joins and is removed. Changed in 0.6.9.
- A controller can't select the options in SET MISSION PARAMETERS.
- The game crashes as it closes.

## Not in the mod yet

These are missing features, not faults:

- A message on screen when an invader joins.
- A German loadout for the invader. For now the invader uses their own loadout.
