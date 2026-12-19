# Known issues

These are the problems we already know about in the current test version, 0.5.4.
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
- **An invader's death in a scripted event may still fail the mission** for the Allied players. Falls are handled; explosions that belong to the mission's story have not been tested.

## Joining

- **Different SE4AIM versions are not refused.** The host removes a joiner who doesn't have the mod, but doesn't compare version numbers. Check that everyone has the same version.

## Fixed, but not yet confirmed in play

Please tell us if you still see any of these:

- The 80 m camping ring doesn't appear.
- A camping Allied player isn't revealed on the invader's screen.
- The invader appears next to the host for a moment before moving to their starting place.
- The invader starts the mission as Harry Hawker instead of their chosen character.
- A controller can't select the options in SET MISSION PARAMETERS.
- The game crashes as it closes.
- On Linux (Proton or Wine), the game doesn't appear after SE4AIM starts it.

## Not in the mod yet

These are missing features, not faults:

- A message on screen when an invader joins.
- A countdown on screen while an Allied player is bleeding out.
- A German loadout for the invader. For now the invader uses their own loadout.
