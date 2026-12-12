# CoreProtect 25.2 for Minecraft 26.3 and 26.4

A ready-to-use build of **CoreProtect 25.2**, a block logging and rollback plugin for Minecraft 26.3 and 26.4 servers.

> **Note:** This is not the official repository. CoreProtect is made by PlayPro.
> Source code and official releases: https://github.com/PlayPro/CoreProtect

## What it does

- Logs who placed or broke blocks, and what was taken from or put into chests
- Inspector mode: click a block to see its full history
- Roll back griefing for a player, an area or a time range, and restore it again if needed

## Requirements

- A Minecraft **26.3** or **26.4** server (Paper, Spigot, Bukkit, Folia or a compatible fork)

## Installation

1. Download `CoreProtect-25.2.jar` from the [latest release](https://github.com/gosho569/Core-Protect-25.2/releases/latest).
2. Put it in your server's `plugins` folder.
3. Restart the server (don't use `/reload`).
4. Change the settings in `plugins/CoreProtect/config.yml` if you need to.

## Basic commands

| Command | What it does |
|---|---|
| `/co inspect` (or `/co i`) | Turns inspector mode on or off. Click a block to see who changed it |
| `/co lookup u:<player> t:<time>` | Shows a player's actions |
| `/co rollback u:<player> t:<time> r:<radius>` | Undoes a player's changes |
| `/co restore u:<player> t:<time> r:<radius>` | Brings back changes that were rolled back |
| `/co help` | Lists all commands |

Example: `/co rollback u:Steve t:2h r:20` undoes everything Steve did in the last 2 hours within 20 blocks of you.

## Credits and license

All credit goes to the original authors of CoreProtect (PlayPro).
CoreProtect is licensed under the Artistic License 2.0. See the [original repository](https://github.com/PlayPro/CoreProtect) for details.
