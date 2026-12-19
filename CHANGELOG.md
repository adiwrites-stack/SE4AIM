# Changelog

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
