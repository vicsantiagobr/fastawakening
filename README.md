<p align="center">
  <img src="assets/banner.png" alt="FastAwakening" width="100%">
</p>

<p align="center">
  <b>Desktop automation suite for mobile RPGs played on Android emulators</b><br>
  Windows app · online licensing · signed updates · 5,700+ automated tests
</p>

<p align="center">
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="docs/FEATURES.md">Features</a> ·
  <a href="docs/ARCHITECTURE.md">Architecture</a> ·
  <a href="docs/SECURITY.md">Security</a> ·
  <a href="docs/ENGINEERING.md">Engineering</a>
</p>

---

> **About this repository.** FastAwakening is a commercial product, and its source code is proprietary and kept in a
> private repository. This public repository is a showcase. It documents what the product does, how it is built and
> how it protects its users and itself. It contains no source code, no game-specific mappings and no details that
> would help anyone copy or bypass the product.

## What it is

FastAwakening is a Windows desktop app that plays the repetitive parts of two mobile RPGs for the player:

- **Saint Seiya Awakening**;
- **Getamon**, on the GTarcade client.

Both games run inside an Android emulator on the same PC.

The player picks a routine in a game-themed hub, for example:

- story chapters;
- daily missions;
- tower floors;
- events;
- equipment ("cosmos") management.

The bot drives the emulator until the job is done. It recovers on its own from the usual mobile-game interruptions:
pop-ups, disconnects, emulator freezes and game restarts. When it cannot recover, it stops safely and explains why.

It is sold to players as a licensed product in three editions:

| Edition | Covers |
|---|---|
| **Complete** | Saint Seiya Awakening + Getamon |
| **Awakening** | Saint Seiya Awakening |
| **Getamon** | Getamon (GTarcade) |

## Highlights

- **Fifteen-plus automated routines** across both games. See the [full feature list](docs/FEATURES.md).
- **State-aware, not blind tapping.** The bot identifies the current screen before every action and confirms the
  result after it. It never repeats an action whose effect is uncertain.
- **Safety rules built into the engine.** It never makes purchases, never touches locked or equipped items, and closes
  pop-ups the safe way.
- **Works on the emulators players already use:** MuMu Player, LDPlayer, BlueStacks and MSI App Player. Several
  instances can run side by side.
- **One-click updates.** The update manifest is signed, and every downloaded installer is checked against it before
  it runs.
- **Self-service diagnostics.** When a run fails, the app writes a readable report with the exact cause, and the player
  can send it to support with one click. Personal data and secrets are scrubbed first.
- **Telegram notifications** when a run finishes. They go through the player's own bot, and the token never leaves
  their PC.
- **Offline-first quality bar.** More than 5,700 automated tests, plus replayable recordings of real game sessions, run
  without touching a live account.

## How it is built

```mermaid
flowchart LR
    subgraph PC["Player's Windows PC"]
        HUB["Hub<br/>(desktop UI)"] --> ENG["Automation engines<br/>(one per routine)"]
        ENG --> BR["Device bridge"]
        BR --> EMU["Android emulator<br/>running the game"]
        HUB --> LIC["License client"]
        HUB --> UPD["Updater"]
    end
    subgraph CLOUD["Licensing service (serverless)"]
        API["License API"] --> DB[("Licenses DB")]
        API --> OBJ[("Releases &<br/>diagnostics storage")]
        ADM["Admin panel<br/>(mobile-friendly)"] --> API
    end
    LIC -- "license check / signed responses" --> API
    UPD -- "signed manifest" --> API
```

- **Desktop app.** Python, compiled to native machine code for distribution, so no readable bytecode ships. Packaged
  as a per-edition Windows installer.
- **Engines.** One module per routine, sharing a common layer for screen recognition, input and recovery.
- **Licensing service.** A TypeScript serverless backend with a SQL database and object storage, plus an admin panel
  usable from a phone.
- **Android companion (experimental).** A native Android app exploring automation directly on the phone.

Read more in [ARCHITECTURE.md](docs/ARCHITECTURE.md).

## How it stays secure

- **Licenses are cryptographically signed.** The app accepts only licenses signed with the vendor's private key, which
  never leaves the vendor. Licenses are bound to the player's machine.
- **Server answers are signed too.** Each online check carries a one-time challenge. The server signs its answer
  together with that challenge, so the app rejects any fake or replayed answer.
- **Fail-closed integrity.** The installed app verifies its own files at startup. A modified install refuses to run
  instead of running in an unknown state.
- **No secrets in the client.** The shipped app holds only public keys. Private keys and server credentials stay on
  vendor-controlled machines.
- **Privacy by default.** Diagnostics are created locally. They leave the PC only when the player clicks *Send*, with
  license keys, tokens and passwords removed beforehand.
- **Safe updates.** Updates are downloaded over HTTPS only and verified against a signed hash before they run.

Read more in [SECURITY.md](docs/SECURITY.md). It covers the threat model and what each layer does and does not
protect against.

## How it is developed

FastAwakening is built and maintained by a single developer, with heavy use of
[Claude Code](https://claude.com/claude-code) as a pair programmer. Development follows a few rules:

- every fix is reproduced offline first;
- tests are run per module;
- builds are verified after compiling;
- every release is validated before it reaches players.

See [ENGINEERING.md](docs/ENGINEERING.md).

| | |
|---|---|
| First commit | September 2026 |
| Commits | ~600 |
| App core | ~240 Python modules, ~70k lines |
| Automated tests | 5,700+ (Python) plus the licensing-service suite |
| Releases | 2.x series, shipped as Windows installers |

## Repository layout

```
.
├── README.md            ← you are here (English)
├── README.pt-BR.md      ← Portuguese version
├── docs/
│   ├── FEATURES.md      ← everything the bot does
│   ├── ARCHITECTURE.md  ← how the pieces fit together
│   ├── SECURITY.md      ← threat model and protections
│   └── ENGINEERING.md   ← testing, releases, diagnostics, AI-assisted workflow
├── assets/              ← logo and banner
└── LICENSE.md           ← all rights reserved
```

## License

Documentation and images © FastAwakening. All rights reserved. See [LICENSE.md](LICENSE.md).
Saint Seiya Awakening, Getamon and GTarcade are trademarks of their respective owners. This project is not affiliated
with or endorsed by them.
