# Features

Everything below runs on the player's own PC, against the game running in an Android emulator. Routines are picked
from the hub. Each routine has a short explanation and a few options, and starts with one click.

> The in-app names are in Portuguese, the language of the player base. English names are given here for clarity.

## Saint Seiya Awakening

### Story and progression

| Routine | What it does |
|---|---|
| **Story** (*História*) | Plays main story chapters. The player chooses which part of the story to play. Stops on its own when the next chapter needs a higher level. |
| **Side quests** (*Secundária*) | Completes the side missions of the story. |
| **Daily activities** (*Diária*) | Runs the daily set: trials, temples, arenas and the other activities, until the day's 140 activity points are reached. |
| **Seal Tower** (*Torre do Selo*) | Climbs the tower automatically, floor after floor. Recovers from defeats and interruptions. |
| **Honor Arena** (*Arena de Honra*, beta) | Opens the arena and refreshes its daily missions only while the refresh is free, so no premium currency is spent. Then it plays the modes those missions ask for and claims the three rewards. |

### Equipment ("cosmos") management

Cosmos are the game's equipment pieces. Managing hundreds of them is one of the most tedious parts of the game, so the
bot offers a full toolbox:

| Routine | What it does |
|---|---|
| **Clean up** | Reviews the inventory and gets rid of pieces that do not meet the player's criteria. |
| **Level up and clean** | Upgrades the pieces worth keeping and discards the rest. |
| **Level up only** / **Clean only** | Either half on its own. |
| **Level up for doubles** | Upgrades while watching for the rare double-roll outcome. |
| **Tag** | Labels pieces by type, so the player finds them quickly in game. |
| **Cosmos farm** | Farms new cosmos automatically, to build up the inventory. |

Built-in rules: **locked or equipped pieces are never touched**. Actions that spend resources run only when the player
explicitly picks them.

### Events

| Routine | What it does |
|---|---|
| **Mirror PvP** (*PVP Espelho*) | Plays the mirror-PvP event for as many rounds as are available. |
| **Expedition** (*Expedição*) | Explores the expedition map, opens reachable chests and question marks, and answers prompts with the game's own answer key. Then it repeats the boss until the game reports low stamina. |
| **Fishing** (*Pescaria*) | Watches the line and reels in at the right moment. Stops when the bait runs out. |

### Account start

| Routine | What it does |
|---|---|
| **Reroll** (beta) | Guides new-account rerolls toward the character and server the player wants, so starting a fresh account is no longer hours of manual repetition. |

## Getamon (GTarcade)

| Routine | What it does |
|---|---|
| **Automatic** (*Automático GTarcade*) | The daily loop: check-in, three spins, comments, likes, share and the weekly vote. Then it collects the rewards and plays Monster Match and Monster x Monster in sequence. |
| **Monster Match** (*Partida de Monstro*) | Plays the match mode against the chosen opponent type. |
| **Monster x Monster** | Plays the required defeats with the chosen score, then goes for the daily win. |

**Complete edition only:** *Daily + Getamon Automatic* chains the Saint Seiya Awakening daily activities and the
Getamon daily loop in one run.

## The hub (desktop app)

- **Game-themed interface.** Menus are drawn over original artwork, with animated menus, a shimmering logo and
  optional background music with a volume slider. Animations can be turned off on slower PCs.
- **Several emulators at once.** Each emulator instance gets its own run. The hub shows live progress for all of them
  and lets the player focus on one.
- **Emulator setup.** Supports MuMu Player, LDPlayer, BlueStacks and MSI App Player. A built-in guide walks the player
  through enabling the emulator's debug bridge.
- **Telegram alerts.** Optional message when a run finishes. They use the player's own Telegram bot, and the token
  stays on their PC.
- **One-click updates.** *Update now* downloads the new version, verifies it and installs it silently, keeping the
  existing license.
- **Diagnostics.** If a run fails, the hub shows the exact cause in plain language. *Settings* shows the diagnostics
  folder, and the player can send the latest report to support with one click (see [SECURITY.md](SECURITY.md) for
  what is scrubbed).
- **FAQ.** Installation, performance tips and support answers inside the app.

## Licensing

- **Three editions:** Complete, Awakening and Getamon. Each edition's installer only contains what it is licensed to
  run.
- **License types:** lifetime, monthly and trial licenses.
- **Activation and transfers:** the player activates once on their PC, and license transfers are handled from the
  vendor's admin panel.
- **Admin panel:** a mobile-friendly web panel to issue and manage licenses, publish releases and read diagnostics
  players have sent.

## Android companion (experimental)

A native Android app that explores running the automation directly on the phone, without a PC. It is distributed
separately and is not part of the Windows editions.
