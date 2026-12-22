# Testing Axis Invasion Mode

The first people to play SE4AIM are its testers. Thank you! The current version is 0.6.10.
This page lists what is worth checking, and how to send logs when something goes wrong.

Many features have only been checked on one machine, or not yet played at all. A report that something **worked** is as useful as one that it didn't.

## Before you start

- **Every player runs the same SE4AIM version.** The version is shown at the top of the SE4AIM window.
- **The best test session has three players:** the host, an Allied partner who joins through **BROWSE GAMES**, and an invader who joins through **BROWSE INVASIONS**.
  - Two players (host and invader) can test most things too.
- **Agree who notes the time when something odd happens.** The logs are timestamped, so "about 21:40" makes them much easier to read.
- **Back up your saves first** (see [NOTICE.md](NOTICE.md#use-at-your-own-risk)).

## What to test

Tick off what you tried and note what you saw. For each item, also note which player you were.

### Lobby and joining

- [ ] **BROWSE INVASIONS** finds the host's lobby, and joining from it gives you only the AXIS tab on the character screen.
- [ ] **BROWSE GAMES** finds the lobby, and joining from it makes you the Allied partner, with only the ALLIED tab.
- [ ] The host can only pick an Allied character.
- [ ] **BROWSE GAMES** finds lobbies from other regions. Note where each of you is.
- [ ] A new lobby is not private by default.
- [ ] A third player can join, and a fourth is refused.
- [ ] A player without the mod who joins is told so in the chat, then removed about 15 seconds later. The host's game keeps running. Check this in the lobby and during a mission.
- [ ] Axis characters have German heads, both on the character screen and in the mission.
- [ ] The invader arrives in the mission as the chosen character, not as Harry Hawker. Check this on a DLC mission especially.

### Lobby options (SET MISSION PARAMETERS)

- [ ] The row appears in the host's lobby, and joiners see the host's choices.
- [ ] **INVADERS OFF:** the AXIS tab is locked, and the lobby doesn't appear in BROWSE INVASIONS.
- [ ] **INVADERS ON:** the invader can join again.
- [ ] **TIME OF DAY:** the mission starts at the chosen time on every player's screen. At night, soldiers notice you from less far away.
  - [ ] The row never shows NOT AVAILABLE. If it does, please send us your `log` folder.
  - [ ] The nights of Missions 1, 3, 6, 10 and 13 are dark, but you can still see where you are going.
  - [ ] At night in Missions 6, 10 and 11, rooms, tunnels and shade are dark but not black, and Mission 11's far mountains aren't lit by a warm sun.
  - [ ] The first night in Missions 3, 6, 10 and 11 may take a few seconds longer to load. The next time it should be quicker.
  - [ ] The days of Missions 4, 8 and 12 look natural. In Mission 4 the far mountains fade into the sky.
- [ ] **PvP scope glint** on and off: does a scope aimed at you glint?
- [ ] **PvP tagging** on and off: can you tag another player with binoculars?

### The invader's arrival

- [ ] The invader arrives 200 m or more from both Allied players, next to a German soldier.
- [ ] The invader's screen stays black until they are at that place, and the Allied players don't see them appear nearby first.
- [ ] The invader does **not** arrive inside a wall, under the ground or at the edge of the map. If they do, note the mission and roughly where.
- [ ] A partner who joins after the invader is already in the mission starts beside the host.
- [ ] If the partner is still loading, the invader still arrives far from them.

### Hiding and the soldiers

- [ ] The Allied players never see the invader's chevron, minimap icon or map icon, except during a reveal or a camping reveal (below).
- [ ] The two Allied players still see each other's markers.
- [ ] German soldiers don't react to the invader: walking past them, running near them, shooting near them.
- [ ] German soldiers still react normally to the Allied players.

### Fighting between players

- [ ] The invader can shoot an Allied player, and an Allied player can shoot the invader.
- [ ] **Melee kills:**
  - [ ] The invader can melee-kill an Allied player.
  - [ ] An Allied player can melee-kill the invader.
  - [ ] Try each from behind and from the front.
- [ ] The two Allied players can't hurt each other by shooting or melee, unless the difficulty has friendly fire on.
- [ ] **Mines:**
  - [ ] A mine shows its icon only to the player who placed it.
  - [ ] It goes off when another player walks into it, and never for the player who placed it.
- [ ] **Environment tags:**
  - [ ] A tag is seen only by the player who placed it.
  - [ ] Placing one shows its distance in your chat box. Is the distance right?

### Intel, objectives and the ending

- [ ] An Allied player picks up a **duty roster** or a **sniper report**, and the invader then shows on the Allied map for about 30 seconds.
- [ ] The invader's objective list only has "Superior orders" and "Kill the Sniper".
- [ ] The Allied players keep the mission's objectives and also have "Kill the Invader".
- [ ] In every mission, the map's objective list (**M**, then **Tab**) shows the mission's objectives, with ON THE DOUBLE installed.
- [ ] **Bleeding out:**
  - [ ] With two Allied players, a downed one has about 60 seconds to be revived.
  - [ ] A countdown shows on all three screens, runs down evenly, and goes away when the player is revived.
  - [ ] The countdown is still right on the invader's screen after a kill cam of the shot that downed the player: it carries on from about 50 and agrees with the other screens.
  - [ ] The other players are told when the enemy sniper is bleeding out.
- [ ] When a player bleeds out, the invasion ends, and the victory card names the right winner.
- [ ] After the invasion ends, the invader leaves and the Allied players can carry on with the mission.
- [ ] **The invader leaves cleanly.** Try each of these endings, and both when a kill cam plays and when it doesn't:
  - The invader downs a lone host.
  - The invader is downed by an Allied player.
  - With a partner in the game, an Allied player bleeds out without being revived.
  - With a partner in the game, both Allied players are down at once.

  For each ending, check:
  - [ ] **On the invader's screen:** any kill cam finishes first, then the OBJECTIVE COMPLETE or OBJECTIVE FAILED card shows. The screen then fades and the invader is back at the menu within about 20 seconds. They are never left on a black screen.
  - [ ] **On the invader's screen:** the mission's failed screen doesn't appear before the invader leaves.
  - [ ] **On the Allied screens:** the invader disappears from the lobby's player list, not only from the mission.
  - [ ] **Afterwards:** the invader can join an invasion again without restarting the game.

  If the invader gets stuck on a black screen, note the time and which ending it was. Send the logs from the invader **and** the host.
- [ ] **The mission ends while the invader is still in it.** The invader leaves the lobby about 6 seconds after the results screen appears, and the Allied players can go on to the next mission without them.
- [ ] For 30 seconds after an invasion ends, nobody new can join the host's lobby. After that they can.
- [ ] A soldier kill cam plays only on the screen of the player who fired. The others keep control.

### Camping

Stay in one small area on purpose and time it.

- [ ] Heartbeat warnings start: after about 6 minutes for the host, 10 for the invader.
- [ ] An 80 m search ring appears on the other side's map about a minute before the reveal, under their "Kill the Sniper" or "Kill the Invader" objective. The camper doesn't see it.
  - [ ] The ring itself is drawn on the full map and the minimap, with its question mark, and not only the objective's name.
- [ ] The camper is revealed on the other side's map: the host after about 7½ minutes, the invader after about 11½.
- [ ] Paranoia sounds play: whistles, distant gunfire and heartbeats.
- [ ] Moving well away clears the camp, and the ring and the reveal go away.

### ON THE DOUBLE (mission)

The mission files must be in `bin\missions\on_the_double\` on every player's machine.

- [ ] ON THE DOUBLE appears in the DLC missions list, with its own title and description.
- [ ] The opening briefing plays with its spoken lines.
- [ ] You can find and search the partisan spy's body, and read his letter. When you reach the body, you hear "The informant. I'm sorry.", also after loading a save.
- [ ] The Major's document says "inform Il Duce".
- [ ] You can find Harry Hawker and follow him while he escapes. He speaks his lines.
- [ ] Major Geier, the Count and Harry's body double are where the objectives say.
- [ ] The mission can be finished.
- [ ] Afterwards, the normal Overwatch map Compound still has its usual name.
- [ ] Afterwards, close the game with SE4AIM still open, then start the game without SE4AIM: Continue Campaign offers your last normal mission, not ON THE DOUBLE or Compound.
- [ ] Start the game with SE4AIM again and load an ON THE DOUBLE save: its own objectives are listed, and there is no black screen.

### General

- [ ] The main menu shows AXIS INVASION MODE (AIM) and the version at the right end of the bar that holds EXIT GAME.
- [ ] The SE4AIM window shows the version in green. When you have the latest version, there is no yellow line about a newer one.
- [ ] The game runs as smoothly as without the mod.
- [ ] On a screen faster than 60 Hz, the game runs at the screen's rate when SE4AIM starts it.
- [ ] Closing the game also closes the SE4AIM window.
- [ ] Nothing changes when you start the game normally, without SE4AIM.

## Sharing logs

The logs are how the problems get fixed, so please send them whenever something goes wrong, from **every** player if you can.

### Where they are

In the game's `bin` folder, inside a folder called `log`:

```
C:\Program Files (x86)\Steam\steamapps\common\Sniper Elite 4\bin\log\
```

To open it: in Steam, right-click **Sniper Elite 4** → **Manage** → **Browse local files**, then open `bin`, then `log`.

### Save them straight away

The next time SE4AIM starts, it empties `SE4AIM.log` and rewrites `three_core.log`.
So collect the logs **before you start the mod again**. Quit the game, then do the next step.

### Zip them

The easiest way: right-click the `log` folder → **Compress to ZIP file** (on Windows 10: **Send to** → **Compressed (zipped) folder**).

Or run this in PowerShell. It puts a zip on your desktop with your role and the time in its name. Change `host` to `partner` or `invader` as needed:

```powershell
$bin = 'C:\Program Files (x86)\Steam\steamapps\common\Sniper Elite 4\bin'
Compress-Archive -Path "$bin\log\*" -DestinationPath "$env:USERPROFILE\Desktop\SE4AIM_logs_host_$(Get-Date -Format yyyyMMdd_HHmm).zip"
```

If your game is installed somewhere else, change the first line to your own `bin` folder.

If you zipped by hand, rename the zip to say your role, for example `SE4AIM_logs_invader.zip`.

### Check them before posting

The logs can contain Steam player names. Open them in Notepad if you want to see what is in them.
If you'd rather not post them publicly, ask in your issue for another way to send them.

### Send them

1. Open a new issue on this repository with the **Bug report** form: **Issues** → **New issue** → **Bug report**.
2. Fill in:
   - what happened;
   - which player you were;
   - the mission;
   - roughly when it happened.
3. Drag each player's zip into the issue's text box to attach it.

One issue per problem is best. If one session found several problems, one issue with all the logs is fine too.

For a feature that **worked**, a short issue or comment saying so is welcome as well. Logs aren't needed unless something looked odd.
