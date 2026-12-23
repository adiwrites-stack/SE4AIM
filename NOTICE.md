# Notices and disclaimers

Please read this before you download, use or share Axis Invasion Mode (SE4AIM).

## Unofficial fan project

- SE4AIM is an unofficial, non-commercial fan modification for Sniper Elite 4.
- It is not made, endorsed, sponsored or supported by Rebellion Developments Ltd. or any of its affiliates.
- Please don't contact Rebellion for help with this mod. Report problems here instead.

## Trademarks and copyright

- "Sniper Elite", "Sniper Elite 4" and "Rebellion" are trademarks of Rebellion Developments Ltd.
- Sniper Elite 4 and everything in it belong to Rebellion: its code, characters, story, art, audio, maps and names. Characters such as Karl Fairburne and Harry Hawker are among them.
- Those names appear here only to describe what the mod does and which game it works with.

## No Rebellion material is included

This repository and the SE4AIM download contain **no files, code, art, audio, video, maps or text taken from Sniper Elite 4**.

- **The game itself:** SE4AIM does not include, replace or edit any of the game's files. It changes the running game's behaviour in memory and undoes those changes when it closes.
- **Sounds and spoken lines:** the mod reads them from your own installed copy of the game while it runs.
  - The camping sounds are played by the game from its own sound bank.
  - A mission's spoken lines are described by "cut lists": which of the game's own recordings to use and which part of it. The lines are put together on your machine from your copy of the game.
- **Missions:** each mission is a set of `.json` files written for this project: positions, objective wording, story text and cut lists. Where a mission's text names a character or place from the game, that name stays Rebellion's.
- **Text shown in the game:** the mod's own new text, such as option names, objective lines and mission wording, is written for this project.

You need your own legitimate copy of Sniper Elite 4 on Steam to use SE4AIM.

If you are a rights holder and believe something here infringes your rights, please open an issue on this repository. It will be dealt with promptly.

## Use at your own risk

- SE4AIM is provided **"as is", without warranty of any kind**. The author is not liable for any damage, data loss, crashes, corrupted saves, account action or other harm that results from using it.
- **It changes the game's memory while the game is running.**
  - Some antivirus programs flag tools that do this.
  - A game update can make the mod stop working or misbehave until the mod is updated.
- **Back up your saves before you use it.** Sniper Elite 4 keeps them in `%LOCALAPPDATA%\SniperElite4\`.
- **It is for private co-op with friends who also run it.**
  - Don't use it to gain an advantage over, or to disrupt, players who haven't agreed to it.
  - Every player in an SE4AIM session must be running it.
- **It is a work in progress.** Many features have not yet been tested in a full session.

## Your data

- **Its only internet connections of its own are the update checks.** At start SE4AIM asks GitHub which SE4AIM release is the latest, and reads the list of missions in se4-missions. Those requests are all it sends, it downloads nothing, and it sends nothing to the author. GitHub sees it as any visit to a web page, with your IP address. If GitHub can't be reached, the mod works as normal.
- **The game's networking:** the lobby and the co-op session are the game's own, through Steam, and work as they normally do.
- **Players you met and players you block:** the mod keeps two text files in the game's `bin\config\` folder on your own PC. `recent_players.txt` has the Steam ID, name and date of the last 20 players you met, and `blocked_players.txt` has the players you blocked. They are never sent anywhere.
- **Logs:** the mod writes log files to the game's `bin\log\` folder on your own PC. They can contain Steam player names. They are only shared if you choose to share them.

## Licence

The project's own work is released under the [MIT License](LICENSE).
The licence grants no rights in Sniper Elite 4 or any Rebellion material.

## Third-party software

SE4AIM uses only the .NET Framework that comes with Windows. It includes no third-party code.
The separate [Quality of Life pack](https://github.com/adiwrites-stack/se4-qol) has its own licences and notices.
