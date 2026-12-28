# Changelog

## 0.1.1 - 2026-12-28

- Saves the world before it stops: **Stop**, **Restart** and the restart crontab send `save-all flush`, wait for `Saved the game` in `logs/latest.log` (up to two minutes) and only then send `stop`.
- Waits up to three minutes in total, and at least one minute after `stop`, before the process is ended. Before, it was ended after 30 seconds, even in the middle of saving.
- Servers that WindowsGSM picked up again after its own restart get the commands through their own console window or, with Embed Console, over RCON from `server.properties`. Before, they were ended at once without saving.

## 0.1.0 - 2026-10-29

- First standalone NeoForge plugin with the same runtime and update logic as MeFriendos WGSM.
- Includes its own runtime helpers, version selection, staged updates and official fox artwork.
- Supports compatible WGSM hosts without requiring ATM10 or the MeFriendos fork.
