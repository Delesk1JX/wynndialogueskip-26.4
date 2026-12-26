# WynnDialogueSkip

An unofficial Fabric port of [WynnDialogueSkip](https://modrinth.com/mod/wynndialogueskip) for Minecraft **26.4** and **26.4.1**. It automatically skips Wynncraft NPC dialogue using your configured dialogue skip keybind.

This port is maintained separately from the original mod by Menzilly. Please do not report issues with this port to the original author.

## Features

- Automatically presses your dialogue skip key when NPC dialogue can be advanced
- Configurable skip delay and animation behavior
- Toggle keybind to enable or disable the mod in-game
- Toast notification when toggling enabled/disabled
- Mod Menu integration for easy configuration

## Requirements

- Minecraft **26.4** or **26.4.1**
- Java **25**
- [Fabric Loader](https://fabricmc.net/) **0.20.1+**
- [Fabric API](https://modrinth.com/mod/fabric-api)
- [Wynntils](https://modrinth.com/mod/wynntils) (required at runtime)
- [Cloth Config](https://modrinth.com/mod/cloth-config)
- [Mod Menu](https://modrinth.com/mod/modmenu) (optional, for in-game config)

## Installation

1. Install Fabric, Fabric API, Wynntils, and Cloth Config for Minecraft 26.4 or 26.4.1.
2. Download the latest `WynnDialogueSkip` jar from the [releases page](https://github.com/Delesk1JX/wynndialogueskip-26.4/releases).
3. Place the jar in your Minecraft `mods` folder.
4. Launch the game.

## Configuration

Open Mod Menu and select **Auto Skip Dialogue**, or edit `config/autoskipdialogue.json` directly.

| Option | Description | Default |
|--------|-------------|---------|
| Enable Mod | Turn automatic dialogue skipping on or off | `true` |
| Skip Delay (ms) | Delay before skipping dialogue | `400` |
| Skip During Animation | Skip while text is still animating | `false` |

### Toggle Keybind

Assign **Toggle Auto Skip Dialogue** under **Options > Controls > Auto Skip Dialogue**. Pressing it toggles the mod and shows a toast notification.

## Building from Source

You need **Java 25**. Wynntils and the other dependencies are downloaded automatically from their Maven repositories.

```bash
git clone https://github.com/Delesk1JX/wynndialogueskip-26.4.git
cd wynndialogueskip-26.4
./gradlew build
```

The built jar is at `build/libs/WynnDialogueSkip-1.0.4+26.4.jar`.

## Credits

- Original mod: [Menzilly](https://github.com/Mengilly/wynndialogueskip)
- Port to Minecraft 26.4 / 26.4.1: [Delesk1JX](https://github.com/Delesk1JX)

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).
