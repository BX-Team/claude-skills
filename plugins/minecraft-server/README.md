# Minecraft Server Tuning by BX Team

An unofficial plugin by [BX Team](https://bxteam.org), not affiliated with Mojang or Microsoft.

Two skills that help you run a Minecraft server well on Paper, Purpur or DivineMC: one picks the JVM start flags, the
other tunes the server's configuration files.

| Skill | What it does |
| ----- | ------------ |
| `jvm-flags` | Picks a known flag set for your Java, JVM, OS, CPU and heap, explains every flag and writes `start.sh`, `start.bat` or a panel line. Also reads a failed start and says which flag broke it. |
| `server-config` | Tunes `server.properties`, `bukkit.yml`, `spigot.yml` and the Paper, Purpur and DivineMC configs for your kind of server, and reviews a config you already have. |

## Installation

In Claude Code:

```
/plugin install minecraft-server --marketplace BX-Team/claude-skills
```

## Examples

Ask in plain words, the skills pick themselves up:

- "Which JVM flags should my 16 GB Paper server on Java 21 use?"
- "Write an optimised config for a DivineMC survival server: 60 players, 8 cores, behind Velocity."
- "Here is my `paper-world-defaults.yml`, why does the server lag with 40 players?"
- "The server exits with `Unrecognized VM option`, which flag is wrong?"

## How it works

The skills are instructions and reference tables only: no scripts, hooks or MCP servers. Claude asks for the few facts it
needs (software and version, players, cores, RAM), then answers with a start command, or with only the configuration keys
worth changing and the reason for each. You merge them into your own files. For a key outside the bundled tables, Claude
may look at the public documentation of Paper, Purpur or DivineMC.

The plugin itself collects, stores and sends no data. Remove secrets such as the Velocity forwarding secret and the RCON
password from a config before you paste it.

## Troubleshooting

- **The skill did not start**: name it, for example "use the server-config skill".
- **A key does nothing**: tell Claude your exact Minecraft version, since options move between releases.
- **The server still lags**: make a [spark](https://spark.lucko.me) profile and share the link, the right fix depends on
  what is slow.

## Support

Ask on [Discord](https://discord.gg/qNyybSSPm5) or open an issue on
[GitHub](https://github.com/BX-Team/claude-skills/issues).

Licensed under AGPL-3.0-only. Made by [BX Team](https://bxteam.org), which also develops DivineMC. Not an official
Minecraft product; not approved by or associated with Mojang or Microsoft.
