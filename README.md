<p align="center">
  <img src="Minecraft_NeoForge.cs/Minecraft_NeoForge.png" alt="NeoForge" width="128">
</p>

<h1 align="center">WindowsGSM.Minecraft_NeoForge</h1>

<p align="center">
  Run a Minecraft NeoForge server with your own mods in WindowsGSM.
</p>

<p align="center">
  <a href="https://github.com/PapaGordon/WindowsGSM-Evolved/releases/latest"><img src="https://img.shields.io/badge/WindowsGSM%20Evolved-latest-38CDD4" alt="Latest WindowsGSM Evolved"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/version-0.1.1-D77D42" alt="Version 0.1.1"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License"></a>
</p>

This plugin installs the NeoForge loader for Minecraft without any modpack, so you can put together your own mod list. It downloads the official installer, picks the right Java version, and updates NeoForge without touching your worlds and mods. It brings everything it needs and doesn't depend on our WindowsGSM or the ATM10 plugin.

**Using [WindowsGSM Evolved](https://github.com/PapaGordon/WindowsGSM-Evolved)?** Then you don't need this plugin. NeoForge is built in there, with the same install and update logic. Just pick **Minecraft: NeoForge** under **Install**. For the All the Mods 10 pack, use **Minecraft: All the Mods 10 (ATM10)** instead.

## What it does

- Downloads the official NeoForge installer and checks its SHA-256 checksum before running it.
- Uses the 64-bit Java version your NeoForge build needs.
- Follows new stable builds of one Minecraft version, or stays on an exact build you choose.
- Keeps game port, query port and player limit in `server.properties` in sync with WindowsGSM and leaves your MOTD alone.
- Updates in a copy of the server and keeps the complete previous version as a backup.
- Keeps worlds, mods, configs, player lists and your Java settings during updates.
- Works with **Embed Console**. On stop it saves with `save-all flush` first and gives the server up to three minutes to close.
- Doesn't need a Steam account.

## What you need

- 64-bit Windows and a WindowsGSM build that can load plugins. Built for [WindowsGSM Evolved](https://github.com/PapaGordon/WindowsGSM-Evolved/releases/latest). Not tested again with 1.25.5.0 yet. The plugin uses the standard plugin API (`ServerConfig`, `ServerPath`, `ServerConsole`, `UI.CreateYesNoPromptV1` and `Query.UT3`) and nothing specific to our build.
- The right 64-bit Java, installed by you:

| NeoForge | Java |
| --- | --- |
| 20.2 to 20.4 | 17 |
| 20.5 to 21.x | 21 |
| 26.x | 25 |

- Internet access, because the installer downloads more files from NeoForged.

## Install

1. Download the ZIP from the [latest release](https://github.com/PapaGordon/WindowsGSM.Minecraft_NeoForge/releases/latest).
2. Copy the whole `Minecraft_NeoForge.cs` folder into `<WindowsGSM>\plugins\`.
3. Click **Reload Plugins** or restart WindowsGSM.
4. Pick **Minecraft: NeoForge [Minecraft_NeoForge.cs]** and click **Install**.
5. Accept the Minecraft EULA. WindowsGSM downloads and runs the NeoForge installer.
6. Set the RAM in `serverfiles\user_jvm_args.txt`, put your mods into `serverfiles\mods` and start the server.

Java is found through `JAVA_HOME`, `PATH` and the usual JDK folders. Put Java options like RAM into `user_jvm_args.txt`. Extra start parameters in WindowsGSM are passed to Minecraft, not to Java.

## Settings

| | Default |
| --- | --- |
| Game and query port | `25565` |
| Player limit | `20` |
| NeoForge version | `21.1` (newest stable build for Minecraft 1.21.1) |
| Server status in WindowsGSM | Minecraft query (UT3) |

The server only starts if `eula.txt` contains `eula=true`.

## Choosing the version

`serverfiles\neoforge-version.txt` decides which NeoForge version is installed and updated:

- A family like `21.1` follows the newest stable build of that family.
- A full version like `21.1.265` stays on exactly that build. Beta builds only work this way.

Imported servers stay on the family they already use. Updates never switch to another Minecraft version on their own. NeoForge numbers aren't Minecraft numbers, the [official version list](https://maven.neoforged.net/releases/net/neoforged/neoforge/) shows what exists. Before you switch families, check that your world and mods work with it.

## Updating

1. Stop the server and back up your world.
2. Click **Update** in WindowsGSM.

The plugin builds the new version in a copy next to `serverfiles` and only swaps the folders when that worked. The previous folder stays in `servers\<server ID>\neoforge-update-backups\`. You need enough free space for a second complete copy of the server. Backups are never deleted automatically.

If preparing the update fails, your server stays untouched. The prepared copy is kept, and `wgsm-neoforge-installer.log` inside it shows what the installer said. If the folder swap gets interrupted, `.wgsm-neoforge-update-recovery.txt` next to `serverfiles` lists what to restore and stops the server from starting. Check the paths, restore the previous folder if needed, and delete the file afterwards.

## Importing an existing server

The server folder needs `user_jvm_args.txt` and `libraries/net/neoforged/neoforge/<version>/win_args.txt`. If it contains several NeoForge versions, write the one to use into `.wgsm-neoforge-version.txt` first. ATM10 servers belong to the ATM10 plugin.

## Firewall

The plugin doesn't create or remove firewall rules. Open the game port (TCP) and query port (UDP) yourself, or use your WindowsGSM's automatic firewall if it has one. WindowsGSM Evolved does this for its built-in NeoForge. Router port forwarding is always up to you.

## For developers

The plugin has to compile as C# 6. With the .NET 8 SDK and a built WindowsGSM:

```powershell
dotnet run --project tests/NeoForgeChecks.csproj
dotnet build tests/ApiCompatibility.csproj
```

The first runs the checks against the real WindowsGSM (set `WindowsGSMDirectory` if your build is somewhere else): version selection, Java, import, start arguments, configs, failed and successful updates, backups and recovery. The second compiles the plugin as C# 6 against a minimal plugin API. Add `--online-installer <path to java.exe>` to the first command to also test the real installer. That downloads files but doesn't start Minecraft.

## Links

- [Releases](https://github.com/PapaGordon/WindowsGSM.Minecraft_NeoForge/releases)
- [WindowsGSM Evolved](https://github.com/PapaGordon/WindowsGSM-Evolved)
- [NeoForge server installation](https://docs.neoforged.net/user/docs/server/)
- [MeFriendos](https://mefriendos.de)

This is a community plugin. It's not affiliated with or endorsed by NeoForged, Mojang, Microsoft or the WindowsGSM project. Minecraft, Java, NeoForge and mods are not included.

WindowsGSM Evolved, like our earlier builds from v1.25.4.3 on, recognizes this plugin and hides its own NeoForge entry while the plugin is installed, so you don't see it twice.

## License

The plugin code is under the [MIT License](LICENSE).

The NeoForge fox artwork is by [Ridanisaurus](https://github.com/Ridanisaurus), copyright the NeoForged team, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The ICO is unchanged, the PNG is a lossless conversion for display. See the [artwork credits](licenses/NeoForge-art-attribution.txt).
