# Security

FastAwakening runs on players' PCs, talks to their game accounts and is a paid product. Security therefore has two
goals:

1. **Protect the player:** their PC, their game account and their data.
2. **Protect the product:** licenses must not be forged, shared or bypassed.

This page describes each protection: what it does and what it does not do. It deliberately leaves out how each
protection is implemented. Publishing that would only help someone trying to defeat it.

## Threat model

| Threat | Who | Main defenses |
|---|---|---|
| Forged or generated license keys | Pirates | Public-key signatures, vendor-only private key |
| One license shared across many PCs | Buyers sharing keys | Machine binding, online activation, server-side limits |
| Fake license server or replayed answers | Pirates, crack tools | Signed server responses bound to a one-time challenge |
| Modified app files (patches, cracks) | Pirates | Native compilation, signed integrity manifest, fail-closed startup |
| Unlocking a higher edition | Buyers of cheaper editions | Edition fixed at build time; other editions' code is not shipped |
| Malicious or corrupted update | Network attackers, broken downloads | HTTPS only, signed manifest, hash check before running |
| Leaking player data through support | Accidents | Local-first diagnostics, scrubbing, player-initiated sending |
| Bot damaging the game account | The bot itself | In-engine safety rules (no purchases, no touching locked items, no repeated uncertain actions) |

## Licenses

- **Signed with public-key cryptography (Ed25519).** Every license is signed by the vendor's private key, and the app
  ships only the public key. A valid license cannot be produced without the private key, which never leaves
  vendor-controlled machines.
- **Bound to the machine.** Activation ties a license to the player's PC. Moving to a new PC goes through a controlled
  transfer instead of copying files.
- **Checked online.** The app confirms the license with the licensing service. The server can enforce activation
  limits, expire monthly licenses and revoke abused keys.
- **Edition-aware.** A license names its edition, and the app accepts only licenses for its own edition.
- **Graceful for honest players.** Licenses already sold are never cut back silently. A changed limit is decided
  explicitly, never pushed as a side effect of an update.

## Talking to the server

- **HTTPS everywhere.**
- **Signed responses.** Every check carries a one-time challenge (nonce). The server signs its response together with
  that challenge, and the app rejects any response whose signature does not verify. Two things follow:
  - a fake server cannot hand out "valid" answers;
  - a recorded genuine answer cannot be replayed later.
- **Minimal data.** The server gets only what it needs to validate a license. That means no game account credentials,
  no screenshots and no personal files.

## The app itself

- **Native compilation.** The Python app ships as native machine code, with no readable source or bytecode. This raises
  the cost of reverse engineering. It does not make it impossible, so it is one layer among several.
- **Signed integrity manifest, fail-closed.** At startup the app checks its own files against a signed manifest. If
  anything was modified, added or removed, it refuses to run instead of continuing in an unknown state.
- **Hardened sensitive values.** Sensitive constants are not stored as plain text inside the executable.
- **No secrets in the client.** The shipped app contains public keys only. No private keys, server credentials or admin
  tokens are ever bundled. Each release build verifies this automatically.
- **Editions are physically separate.** Code for features outside an edition is removed at build time, so there is
  nothing to unlock.

## Updates

1. The hub asks the licensing service whether a newer version exists.
2. The update manifest (version, download address and SHA-256 of the installer) is **signed**, and the app verifies the
   signature.
3. The installer is downloaded **over HTTPS only** and checked **byte for byte against the signed hash**. A mismatch is
   discarded, and nothing runs.
4. Only then does the installer run. It keeps the existing license, so players never re-enter keys.

## Player privacy

- **Diagnostics are local-first.** A failed run writes its report to a folder on the player's PC. Nothing is sent
  automatically.
- **Sending is the player's choice.** The *Send diagnostic* button uploads the report to support, and only when
  clicked.
- **Scrubbed before it leaves.** License keys, tokens, passwords and similar secrets are removed from logs and settings.
  Files that hold credentials are left out entirely.
- **Limited intake.** The service accepts diagnostics only from licensed installs, with size and daily limits.
  Diagnostics are visible only in the vendor's admin panel.
- **Third-party tokens stay local.** The optional Telegram alert uses the player's own Telegram bot. Its token is
  stored only on the player's PC and never written to logs.

## Protecting the game account

The bot plays as carefully as a cautious human would:

- it **never buys anything** and never confirms purchase dialogs;
- it **never touches locked or equipped items**;
- it **spends resources only when the player explicitly chose a routine that does so**, and the Honor Arena routine,
  for example, refreshes missions only while the refresh is free;
- it **closes pop-ups through their close button**, instead of tapping whatever is on screen;
- it **never repeats an action whose effect it could not confirm**. It looks again first.

## Development practices

- **Secrets never enter the repository.** Private keys, credentials, customer databases and personal sessions are kept
  out of version control. The signing key is backed up, encrypted.
- **Keys are never regenerated to work around a problem.** Replacing the signing key would invalidate every license
  already sold, so it is treated as a last resort that needs the owner's explicit decision.
- **Production changes need explicit approval.** Changes to the live licensing service are deployed only after the
  owner says yes.
- **Every release is validated after compiling** and before it reaches players. See [ENGINEERING.md](ENGINEERING.md).

## Reporting a vulnerability

Please report suspected vulnerabilities privately through GitHub's **"Report a vulnerability"** button on this
repository's *Security* tab, not as a public issue.
