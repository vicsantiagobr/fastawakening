# Engineering

How FastAwakening is developed, tested and shipped by a single developer working with an AI pair programmer.

## Principles

1. **Reproduce offline first.** A bug reported by a player is reproduced against recorded data before any fix. A live
   game account is never the test bench.
2. **State the evidence level.** Every change is described as *implemented*, *tested offline*, *verified live*,
   *compiled* or *pending*. "It should work" is not a status.
3. **Never repeat an uncertain effect,** in the bot and in development alike. Operations whose outcome is unclear are
   investigated, not retried blindly.
4. **One source of truth.** A living handoff document holds the current state, rules and open items. Older notes are
   archived and clearly marked as historical.

## Testing

| Layer | What it covers |
|---|---|
| **Unit tests** | 5,700+ Python tests for engines, recognition, recovery, licensing, updater, diagnostics and the hub. |
| **Recorded-session replays** | Real game sessions captured once and replayed offline per edition, to catch behavior changes without touching an account. |
| **Licensing-service tests** | Automated tests for activation, transfers, monthly licenses, signed responses and diagnostics intake. |
| **Native checks** | Checks that run against the compiled executable, because native compilation can behave differently from the source. |
| **Build validators** | Per-edition checks of the final output: contents, signatures, integrity manifest, and nothing that must not ship. |

Tests run **per module**, targeting the code that changed, which keeps feedback fast and results easy to attribute.

## Build discipline

- **Announce, then build.** Builds run one at a time, hidden, in a fixed environment, with a fixed degree of
  parallelism.
- **Frozen snapshot.** The source is frozen for the duration of a build. If it changes mid-build, the build fails.
- **Validate only after compiling,** and never while another build is running.
- **Failures produce artifacts, not retries.** A failed build leaves a diagnostic archive. That archive is read before
  anything is run again.
- **Releases are additive.** A new version never overwrites the previous one. Every installer ships with its SHA-256
  hash.

## From a player's report to a fix

```mermaid
flowchart LR
    A["Run fails on<br/>player's PC"] --> B["Hub shows the cause<br/>in plain language"]
    B --> C["Player clicks<br/>Send diagnostic"]
    C --> D["Report arrives in<br/>admin panel (scrubbed)"]
    D --> E["Exact cause:<br/>what stopped, where, why"]
    E --> F["Offline reproduction<br/>+ regression test"]
    F --> G["Fix, compile,<br/>validate"]
    G --> H["Signed update →<br/>Update now"]
```

The diagnostic report is written for two readers:

- **the player** gets a short explanation of what stopped;
- **the developer** gets the error, the location in the code, the last message the player saw and the most likely
  explanation.

All of it comes from that run's own logs.

## AI-assisted workflow

FastAwakening is developed with [Claude Code](https://claude.com/claude-code) as a day-to-day pair programmer:

- **Explicit operating rules.** A rules file in the private repository spells out what the assistant may do on its own
  and what needs the owner's yes. For example:
  - committing and pushing source changes needs no approval;
  - deploying to production does;
  - so do spending in-game resources and creating accounts.
- **Handoff documents.** Long-running work is summarized in a living handoff, so any session can pick up where the
  last one stopped without re-deriving context.
- **Second opinions.** For hard diagnostics, an independent model reviews a sanitized, read-only summary of the
  evidence. It never sees keys, customer data or personal diagnostics.
- **Safety first.** The assistant does not drive emulators, compile, publish or touch accounts just to explore the
  code. Live operations happen only when they are explicitly requested.

## Release checklist (abridged)

1. Source committed and pushed.
2. Directed tests pass for every touched module.
3. Each edition builds from a frozen snapshot.
4. Validators pass on the compiled output.
5. Installers are built and hashed. Previous versions are kept.
6. Silent-install test.
7. Signed manifest published; players get *Update now*.
