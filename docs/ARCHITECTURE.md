# Architecture

This page explains how FastAwakening fits together at a level useful for understanding the product. It deliberately
leaves out implementation details, such as how individual screens are recognized or which in-game elements are used,
because those are the product's core value.

## Overview

```mermaid
flowchart TB
    subgraph Desktop["Windows desktop app"]
        direction TB
        HUB["Hub — desktop UI<br/>menus, routine picker, live runs, settings"]
        RUN["Run supervisor<br/>one isolated worker per emulator"]
        subgraph Engines["Automation engines"]
            E1["Story / Side quests"]
            E2["Daily activities"]
            E3["Tower"]
            E4["Cosmos toolbox"]
            E5["Events"]
            E6["Getamon loop"]
        end
        CORE["Shared core<br/>screen recognition · input · recovery · safety rules"]
        DEV["Device bridge<br/>talks to each emulator instance"]
        LIC["License client"]
        UPD["Updater"]
        DIAG["Diagnostics"]
    end
    EMU["Android emulator(s)<br/>running the game"]
    SVC["Licensing service"]

    HUB --> RUN --> Engines --> CORE --> DEV --> EMU
    HUB --> LIC --> SVC
    HUB --> UPD --> SVC
    RUN --> DIAG --> SVC
```

## Components

### Hub (desktop UI)

The hub is the only window the player sees. It is drawn over the game's art style, with animated menus, and it
scales to any window size. From the hub the player:

- picks a routine and its options;
- picks which emulator instance to run it on;
- watches every run's progress live;
- manages settings, updates, Telegram alerts and diagnostics.

The hub never automates the game itself. It starts and supervises separate worker processes, so a crash in one
routine cannot take down the UI or another emulator's run.

### Run supervisor

Each run is an isolated worker process bound to one emulator instance. The supervisor:

- starts and stops workers;
- relays their progress to the hub;
- notices when a worker stops responding;
- turns a failure into a diagnostic report with a human-readable cause.

### Automation engines

There is one engine per routine (story, dailies, tower, cosmos, events, the Getamon loop and so on). An engine is a
state machine:

1. **Observe.** Work out which screen the game is on.
2. **Decide.** Choose the next step toward the routine's goal.
3. **Act.** Send the input to the emulator.
4. **Confirm.** Check the result before moving on.

Two design rules hold everywhere:

- **Never act blind.** An action is only sent when the engine knows which screen it is on.
- **Never repeat an uncertain effect.** If the engine cannot confirm what an action did (a tap that may or may not
  have landed, for example), it re-observes instead of tapping again. This protects the player's resources.

### Shared core

Code that every engine uses lives in one place:

- **Screen recognition.** Several independent signals identify the current screen, with fallbacks when one signal is
  unavailable.
- **Input.** Taps, swipes and text, adapted to each emulator's resolution and display layout.
- **Recovery.** Handles pop-ups, network errors, game restarts, emulator freezes, login and server selection, then
  brings the engine back to a known state.
- **Safety rules.** No purchases. No touching locked or equipped items. Pop-ups are closed through their close button.
  Resource-spending actions run only on explicit request.

### Device bridge

The bridge talks to the emulators through the standard Android debug bridge. It finds the instances, matches them to
the right emulator product (MuMu, LDPlayer, BlueStacks, MSI) and keeps each run attached to the same instance even if
the emulator restarts.

### Editions

Complete, Awakening and Getamon are built from one codebase. The edition is fixed when the app is built, never read
from settings. Each edition's installer contains only the engines and assets it is allowed to run, so a cheaper
edition cannot be "unlocked" by editing a file.

## Licensing service

```mermaid
flowchart LR
    APP["Desktop app"] -- "activation / license check" --> API
    APP -- "update check" --> API
    APP -- "diagnostic upload<br/>(player-initiated)" --> API
    API["License API<br/>(serverless, TypeScript)"] --> DB[("SQL database<br/>licenses · activations · audit")]
    API --> ST[("Object storage<br/>releases · diagnostics")]
    PANEL["Admin panel<br/>(mobile web)"] --> API
```

- **Serverless backend** written in TypeScript, with its own automated test suite.
- **License API**: activation, periodic checks, transfers, monthly renewals and the update manifest.
- **Admin panel**: a mobile-friendly web page, so the vendor can support players from a phone. It issues and manages
  licenses, publishes releases and lists the diagnostics players have sent.
- **Storage**: release installers and player-sent diagnostics live in object storage. Diagnostics are accessible only
  from the admin panel.

## Build and release pipeline

```mermaid
flowchart LR
    SRC["Source<br/>(private repo)"] --> SNAP["Frozen snapshot"]
    SNAP --> COMP["Native compilation"]
    COMP --> PROT["Edition pruning<br/>+ integrity signing"]
    PROT --> VAL["Automated validation"]
    VAL --> PKG["Windows installer"]
    PKG --> REL["Signed release manifest"]
```

1. **Snapshot.** The build copies an exact, frozen snapshot of the source. If the source changes during the build, the
   build is rejected, so every release maps to one known state of the code.
2. **Native compilation.** The Python app is compiled to native machine code. No readable source or bytecode ships.
3. **Edition pruning and integrity.** Engines and assets outside the edition are removed. The remaining files are
   recorded in a signed integrity manifest.
4. **Validation.** The compiled output is checked automatically: per-edition contents, signatures, the absence of
   anything that must not ship, and a native smoke test.
5. **Installer.** Each edition gets its own Windows installer.
6. **Release.** A signed manifest announces the release, and the hub offers it to players with *Update now*.

## Tech stack (high level)

| Area | Technology |
|---|---|
| Desktop app | Python, desktop UI toolkit, native compilation |
| Emulator control | Android debug bridge, plus small Android-side helpers |
| Performance-critical parts | C++ modules |
| Licensing service | TypeScript, serverless, SQL database, object storage |
| Installers | Windows installer toolchain |
| Android companion | Native Android (Java) |
| Quality | Offline test suites, recorded-session replays, build validators |
