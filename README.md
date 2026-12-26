# LaseHunt

[Download 1.1.0](https://github.com/Tokinnsss/LaseHunt/releases/tag/v1.1.0) · [Issues](https://github.com/Tokinnsss/LaseHunt/issues)

One player becomes the target, everyone else gets a compass. A random hunt starts every few hours, and the one who catches the target takes the reward.

## Features

- Automatic hunts. Every 2 to 4 hours, when at least 3 players are online, a random player becomes the target for 15 minutes. The same player is not picked twice in a row, unless they left to escape the hunt.
- Glowing target. The target glows through walls for the whole hunt. Milk does not remove it.
- Hunter's compass. All others get a compass in slot 9. It cannot be dropped, moved or stored. It points to the target and shows coordinates and distance, even from another world. The item that was in slot 9 is returned after the hunt.
- Rewards. The killer gets 3 diamonds, a golden apple and 10 levels, a helper gets a diamond and 5 levels. Items, levels and commands are configurable.
- Fair for the target. A target killed by hunters keeps items and experience.
- Farm protection. No reward for players from the same address, for the same pair within 72 hours, or for accounts with less than 90 minutes of playtime.
- Leaving does not help. The timer stops while the target is offline. After 3 minutes offline in total the hunt ends, and the next one starts with that player.
- Newcomers are safe. Players with little playtime, with newbie protection or PvP turned off (PvPManager), vanished or not in survival are not picked.

## Commands

- `/hunt` — current status and who can be picked
- `/hunt start [player]` — start a hunt now
- `/hunt stop` — stop without rewards
- `/hunt reload` — reload config and messages
Permissions: lasehunt.admin (operators), lasehunt.exempt (nobody by default, never picked as a target).

## Notes

- Bedrock clients do not show the glow, the compass and coordinates work for them.
- Messages are in Russian and can be changed in messages.yml.

## Requirements

- Paper or Purpur 26.3, tested on Purpur 26.3
- Java 25+
- PvPManager, OpenLogin (optional)

## Downloads

This repository contains documentation and release files. Download the following assets from the release page.

- `LaseHunt-1.1.0.jar`

## Gallery

![LaseHunt 1](gallery/1.jpg)

![LaseHunt 2](gallery/2.jpg)

![LaseHunt 3](gallery/3.jpg)

![LaseHunt 4](gallery/4.jpg)

## License

All Rights Reserved.
