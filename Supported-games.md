The panel ships a game profile for each game below. A profile is
orientation only: it fills the command catalog, the player list and the
fields of the command page, and it allows and forbids nothing. Rights come
from roles and command lists alone.

- **Status** `tested` means a run with a real server confirmed the profile;
  `untested` means it was researched from the sources only.
- **Researched version** is the game version the commands were researched
  for; newer versions may differ.
- **Kind** `generic` is a game as such, `specific` a modpack or plugin
  that ranks above it.

Your own profiles in `/data/profiles/*.yaml` replace a shipped one with the
same id. A profile is missing or wrong? Open an issue with the form
"Game profile: new game or correction":
https://github.com/NightDragon1/rconductor/issues/new/choose

This page is generated from `profiles/` by `scripts/wiki-supported-games.sh`.

| Game | Id | Kind | Protocol | Researched version | Status | Sources |
| --- | --- | --- | --- | --- | --- | --- |
| ARK: Survival Ascended | `ark-sa` | generic | `source-rcon` | Stand 2026-07 | untested | [github.com: README.md](<https://github.com/mschnitzer/ark-survival-ascended-linux-container-image/blob/main/README.md>) |
| ARK: Survival Evolved | `ark-se` | generic | `source-rcon` | Stand 2026-07 | untested | [xgamingserver.com: rcon-setup](<https://xgamingserver.com/docs/ark-survival-evolved/rcon-setup>), [github.com: arkmanager](<https://github.com/arkmanager/ark-server-tools/blob/master/tools/arkmanager>), [github.com: instance.cfg.example](<https://github.com/arkmanager/ark-server-tools/blob/master/tools/instance.cfg.example>) |
| Conan Exiles | `conan-exiles` | generic | `source-rcon` | Stand 2026-03 | untested | [www.conanexiles.com](<https://www.conanexiles.com/?p=4957>), [pingperfect.com: Conan-Exiles--RCON-Commands.html](<https://pingperfect.com/index.php/knowledgebase/743/Conan-Exiles--RCON-Commands.html>) |
| Counter-Strike 2 | `source-cs2` | specific | `source-rcon` | Stand 2026-11 | untested | [supercraft.host: rcon_commands](<https://supercraft.host/wiki/counter-strike-2/rcon_commands/>) |
| Create | `minecraft-create` | specific | `source-rcon` | 6.0.8 (MC 1.20.1) | untested | [github.com: command](<https://github.com/Creators-of-Create/Create/tree/mc1.20.1/dev/src/main/java/com/simibubi/create/infrastructure/command>) |
| EssentialsX | `minecraft-essentialsx` | specific | `source-rcon` | 2.22.1-SNAPSHOT | untested | [github.com: plugin.yml](<https://github.com/EssentialsX/Essentials/blob/2.x/Essentials/src/main/resources/plugin.yml>) |
| Factorio | `factorio` | generic | `source-rcon` | Stand 2026-10 | untested | [wiki.factorio.com: Console](<https://wiki.factorio.com/Console>), [wiki.factorio.com: Command_line_parameters](<https://wiki.factorio.com/Command_line_parameters>), [github.com: README.md](<https://github.com/factoriotools/factorio-docker/blob/master/README.md>) |
| FTB Chunks | `minecraft-ftb-chunks` | specific | `source-rcon` | 2001.3.8 (MC 1.20.1) | untested | [github.com: FTBChunksCommands.java](<https://github.com/FTBTeam/FTB-Chunks/blob/1.20.1/main/common/src/main/java/dev/ftb/mods/ftbchunks/FTBChunksCommands.java>) |
| FTB Essentials | `minecraft-ftb-essentials` | specific | `source-rcon` | 2001.2.4 (MC 1.20.1) | untested | [github.com: command](<https://github.com/FTBTeam/FTB-Essentials/tree/1.20.1/main/common/src/main/java/dev/ftb/mods/ftbessentials/command>) |
| FTB Quests | `minecraft-ftb-quests` | specific | `source-rcon` | 2001.4.22 (MC 1.20.1) | untested | [github.com: command](<https://github.com/FTBTeam/FTB-Quests/tree/1.20.1/main/common/src/main/java/dev/ftb/mods/ftbquests/command>) |
| FTB Ranks | `minecraft-ftb-ranks` | specific | `source-rcon` | 2001.1.7 (MC 1.20.1) | untested | [github.com: FTBRanksCommands.java](<https://github.com/FTBTeam/FTB-Ranks/blob/1.20.1/main/common/src/main/java/dev/ftb/mods/ftbranks/FTBRanksCommands.java>) |
| FTB Teams | `minecraft-ftb-teams` | specific | `source-rcon` | 2001.3.2 (MC 1.20.1) | untested | [github.com: FTBTeamsCommands.java](<https://github.com/FTBTeam/FTB-Teams/blob/1.20.1/main/common/src/main/java/dev/ftb/mods/ftbteams/data/FTBTeamsCommands.java>) |
| Garry's Mod | `source-gmod` | specific | `source-rcon` | Stand 2024-03 | untested | [wiki.facepunch.com: Beginner_Tutorial_Intro](<https://wiki.facepunch.com/gmod/Beginner_Tutorial_Intro>), [wiki.facepunch.com: Console_commands](<https://wiki.facepunch.com/gmod/Console_commands>) |
| Insurgency: Sandstorm | `insurgency-sandstorm` | generic | `source-rcon` | Stand 2019-09 | untested | [znodgaming.com: sandstormServerAdminGuide.pdf](<https://znodgaming.com/~znodusers/stingtwo/sandstormServerAdminGuide.pdf>) (copy of NWI "Sandstorm-Server-Admin-Guide-1.4.pdf") |
| Left 4 Dead 2 | `source-l4d2` | specific | `source-rcon` | unknown | untested | none |
| LuckPerms | `minecraft-luckperms` | specific | `source-rcon` | 5.5-SNAPSHOT | untested | [github.com: MinecraftCommandExecutor.java](<https://github.com/LuckPerms/LuckPerms/blob/master/common/minecraft/src/main/java/me/lucko/luckperms/common/minecraft/command/MinecraftCommandExecutor.java>), [github.com: CommandSpec.java](<https://github.com/LuckPerms/LuckPerms/blob/master/common/src/main/java/me/lucko/luckperms/common/command/spec/CommandSpec.java>) |
| Minecraft (Java Edition 1.12.2) | `minecraft-java-legacy` | generic | `source-rcon` | 1.12.2 | untested | [wiki.ronlab.site: execute_(old)](<https://wiki.ronlab.site/content/minecraftwiki_en_all_maxi_2025-11/Commands/execute_(old)>), [wiki.ronlab.site: function](<https://wiki.ronlab.site/content/minecraftwiki_en_all_maxi_2025-11/Commands/function>), [gist.github.com: b25876b1c5770773715605f738004a52](<https://gist.github.com/maxaxik/b25876b1c5770773715605f738004a52>), profiles/minecraft-gtnh.yaml (list output and version line of the pre-1.13 server) |
| Minecraft (Java Edition) | `minecraft-java` | generic | `source-rcon` | 26.3 | tested | none |
| Minecraft Forge | `minecraft-forge` | generic | `source-rcon` | MC 1.20.6; MC 1.12.2 | untested | [github.com: command](<https://github.com/MinecraftForge/MinecraftForge/tree/1.20.x/src/main/java/net/minecraftforge/server/command>), [github.com: command](<https://github.com/MinecraftForge/MinecraftForge/tree/1.12.x/src/main/java/net/minecraftforge/server/command>) |
| Minecraft GT New Horizons (1.7.10) | `minecraft-gtnh` | specific | `source-rcon` | 2.8.4 | tested | none |
| Minecraft NeoForge | `minecraft-neoforge` | generic | `source-rcon` | MC 1.21.1 | untested | [github.com: command](<https://github.com/neoforged/NeoForge/tree/1.21.1/src/main/java/net/neoforged/neoforge/server/command>) |
| Minecraft Paper (Spigot/Bukkit) | `minecraft-paper` | generic | `source-rcon` | MC 26.3 | untested | [github.com: PaperCommand.java](<https://github.com/PaperMC/Paper/blob/main/paper-server/src/main/java/io/papermc/paper/command/PaperCommand.java>), [github.com: PaperCommands.java](<https://github.com/PaperMC/Paper/blob/main/paper-server/src/main/java/io/papermc/paper/command/PaperCommands.java>), [github.com: SpigotConfig.java](<https://github.com/PaperMC/Paper/blob/main/paper-server/src/main/java/org/spigotmc/SpigotConfig.java>), [github.com: VanillaCommandWrapper.java](<https://github.com/PaperMC/Paper/blob/main/paper-server/src/main/java/org/bukkit/craftbukkit/command/VanillaCommandWrapper.java>) |
| Mordhau | `mordhau` | generic | `source-rcon` | Release 26 | untested | [pingperfect.com: Mordhau--RCON-Commands-and-How-to-Use-RCON.html](<https://pingperfect.com/knowledgebase/782/Mordhau--RCON-Commands-and-How-to-Use-RCON.html>), [help.freakhosting.com: using-rcon-for-mordhau.md](<https://help.freakhosting.com/games/mordhau/using-rcon-for-mordhau.md>) |
| Palworld | `palworld` | generic | `source-rcon` | Stand 2026-08 | untested | [github.com: helper_functions.sh](<https://github.com/thijsvanloef/palworld-server-docker/blob/main/scripts/helper_functions.sh>), [github.com: README.md](<https://github.com/thijsvanloef/palworld-server-docker/blob/main/README.md>), [berrybyte.net: all-admin-commands](<https://berrybyte.net/wiki/games/palworld/all-admin-commands>), [xgamingserver.com: admin-commands](<https://xgamingserver.com/tools/palworld/admin-commands>) |
| Pixelmon Reforged | `minecraft-pixelmon` | specific | `source-rcon` | 6.3.4 (MC 1.12.2) | untested | [pixelmonmod.com: Version_6](<https://pixelmonmod.com/wiki/Changelog/Version_6>), [pixelmonmod.com: Pokemon_spec](<https://pixelmonmod.com/wiki/Pokemon_spec>), [nodecraft.com: how-to-configure-pixelmon-commands-and-permissions](<https://nodecraft.com/support/games/minecraft/mods/pixelmon/how-to-configure-pixelmon-commands-and-permissions>) |
| Project Zomboid | `project-zomboid` | generic | `source-rcon` | unknown | untested | none |
| Satisfactory | `satisfactory` | generic | `http-api` | CL-517554 | tested | [satisfactory.wiki.gg: Dedicated_servers](<https://satisfactory.wiki.gg/wiki/Dedicated_servers>), [satisfactory.wiki.gg: HTTPS_API](<https://satisfactory.wiki.gg/wiki/Dedicated_servers/HTTPS_API>), [github.com: README.md](<https://github.com/wolveix/satisfactory-server/blob/main/README.md>) |
| Source Engine (srcds) | `source-engine` | generic | `source-rcon` | unknown | untested | none |
| spark (profiler) | `minecraft-spark` | specific | `source-rcon` | 1.10-SNAPSHOT | untested | [github.com: modules](<https://github.com/lucko/spark/tree/master/spark-common/src/main/java/me/lucko/spark/common/command/modules>), [github.com: MinecraftServerSparkPlugin.java](<https://github.com/lucko/spark/blob/master/spark-minecraft/src/main/java/me/lucko/spark/minecraft/plugin/MinecraftServerSparkPlugin.java>) |
| Squad | `squad` | generic | `source-rcon` | unknown | untested | [xgamingserver.com: admin-console-commands](<https://xgamingserver.com/docs/squad/admin-console-commands>), [low.ms: squad-server-configuration](<https://low.ms/knowledgebase/squad-server-configuration>) |
| Starbound | `starbound` | generic | `source-rcon` | Stand 2026-08 | untested | [www.gameserverkings.com: configuration-overview.md](<https://www.gameserverkings.com/knowledge-base/starbound/configuration-overview.md>) |
| V Rising | `v-rising` | generic | `source-rcon` | 1.1.x | untested | [github.com: INSTRUCTIONS.md](<https://github.com/StunlockStudios/vrising-dedicated-server-instructions/blob/master/1.1.x-pc/INSTRUCTIONS.md>) |
