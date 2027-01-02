# Known issues

These are the problems we already know about in the current version, 0.7.1.
You don't need to report them again, unless you see something different from what is described here.

Found something new? See [Sharing logs](TESTING.md#sharing-logs).

## The invader and the Germans

- **An Axis trap that someone else sets off still hurts the invader** if they are close to it. This is expected: call it an occupational hazard. The invader doesn't set the traps off.
- **The invader can't walk through German soldiers.** They still block the way, for example in doorways and on stairs.
- **Partisans are not handled yet.** In missions with partisans, they may react to the invader and start a fight.
- **Some prompts may still show for the invader.** They do nothing.

## Between players

- **Some speech may still be heard by the other side.** When a character comments on something, such as "Train tracks", the line may be heard between the invader and an Allied player. This was fixed and hasn't been heard since, so please tell us if you hear it.
- **There is no kill cam for a melee kill on another player.** Kill cams between players are for shots only.

## Missions

- **Allagra Fortress:** the ending has no special handling for an invader yet.
- **ON THE DOUBLE** is designed for one Allied player, with or without an invader. It has not been tested with an Allied partner.
- **ON THE DOUBLE version 4 and SE4AIM 0.7.1 need each other.** With an older SE4AIM or an older copy of the mission, ON THE DOUBLE is missing from the DLC missions. Update both.
- **ON THE DOUBLE from a save:** Harry's two guards may stand well away from him, or walk off, after a save is loaded.
- **Crashes and freezes whose cause isn't known.** All of these were rare. If the game crashes, copy the `log` folder before you start SE4AIM again, because each start overwrites it.
  - In a 0.7 test build, the invader's game closed once, on Bazzite, just after the host left the lobby.
  - In a 0.7 test build, a host's game stopped responding for about three minutes, once, when a mission was started a few seconds after another player had left. It then went on by itself.
  - In 0.6.6, the game crashed on Bazzite on the way back to the lobby after many mission changes in one sitting.
- **An invader's death in a scripted event may still fail the mission** for the Allied players. Falls are handled, and so was the explosion that ends Viaduct. Other missions' explosions have not been tested.

## Joining

- **With INVADERS OFF, the third player may not start next to the other two.** This can happen when three Allied players are together in the pre-mission area and the mission then starts.
- **Different SE4AIM versions are not refused.** The host removes a joiner who doesn't have the mod, but doesn't compare version numbers. Check that everyone has the same version.
- **The invader can stay in the lobby's player list for about 15 seconds** after an invasion ends.

## Fixed, but not yet confirmed in play

Please tell us if you still see any of these:

- Continue Campaign still goes to ON THE DOUBLE or Compound in the normal game, on Bazzite or another Linux system. Changed in 0.6.6 and checked on Windows only.
- The sun is a black circle in the day versions of Missions 4 and 7. Changed in 0.7.0, which also adds moon rays to the nights of Missions 3 and 6.
- The game crashes during a session. Changed in 0.6.10, where several of the likely causes were made safer.
- A controller stops working in the main menu, or the menu doesn't follow what you highlight. Changed in 0.7.0.
- SET MISSION PARAMETERS shows a different difficulty from the one chosen when the lobby was created. Changed in the updated 0.7.0 download of 23 December. If you downloaded 0.7.0 before that, download it again.
- A player on your block list can stay in a game you host. The block list is new in 0.7.0, and the removal hasn't been seen in play yet.
- In ON THE DOUBLE, "Help Harry escape" completes only at the far corner. From 0.7.0 it should complete about 30 m past the gate.
- A controller can't select the options in SET MISSION PARAMETERS.
- The game crashes as it closes.
- In ON THE DOUBLE, Harry walks off or doubles back. In 0.7.1 he finds his way in a new way, improved in the updated download of 1 January 2027. If you downloaded 0.7.1 before that, download it again.
- In ON THE DOUBLE, the last objective is called "Find the Partisan spy". From 0.7.1 it should tell you to get to the extraction point.
- Axis landmines go off for the invader. In a test, tripmines no longer did; no landmine came up, but they work the same way.
- The invader rigs a generator to explode. Generators are meant to be blocked. Hiding noise with one was tried and is blocked.
