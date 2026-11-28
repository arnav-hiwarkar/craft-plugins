# Maintainer guide (one maintainer allows each listing)

No bot and no CI. One maintainer handles each PR:

1. `craft-ext catalogue check --repo . --only <id>` (online). It must pass with no errors. It checks
   schemas, vendor and namespace, OSI licence, public source and matching licence, tag → commit,
   every asset's size and SHA-256, and that the archive manifest equals the record. It also flags paid
   wording.
2. Quick look (the parts automation cannot prove):
   - Is the source plausibly what was built? Glance at the repo at that tag.
   - Is it free to use, with no paywall, trial, licence key or "pro" upsell?
   - Do the permissions make sense for what it says it does? For native plugins, take a closer look:
     they have full access to the user's computer.
   - Does the vendor impersonate someone?
3. Merge, then publish:
   ```sh
   craft-ext catalogue build --repo .
   craft-ext catalogue sign --repo . --key ~/.config/craft/catalogue.key   # key never committed
   git add dist && git commit -m "Publish catalogue serial N" && git push
   ```
   Re-run build + sign at least every 3 weeks: signed metadata expires after 30 days.

## Re-signing

Signing depends only on the owner's key, on the owner's machine (`~/.config/craft/catalogue.key`).
Nothing else can sign, so the owner re-signs at least every 3 weeks:

1. Build the tool from craft-extensions (branch `catalogue-tool` until it merges into `plugin-beta`):
   `cargo build --release -p craft-ext-cli -j 3`, which produces `target/release/craft-ext`.
2. From this repository:
   ```sh
   craft-ext catalogue resign --repo . --key ~/.config/craft/catalogue.key --offline
   git add dist && git commit -m "Publish catalogue serial N" && git push forgejo main && git push github main
   ```
   `resign` reads the current serial, builds, signs, then runs `craft-ext catalogue verify --repo .
   --after-serial <previous>` against the trusted keys compiled into the tool (signature, a higher
   serial, at least 25 days to expiry). If any step fails it puts `dist` back to its previous bytes and
   exits non-zero; commit nothing then. It never runs git.

`--offline` skips the repository and download checks and prints a warning. Keep it only while
film-looks is a placeholder whose repository is not yet published; drop it once the online build passes.
`craft-ext catalogue verify --repo . [--after-serial N]` checks a published index on its own.

## Reports and the kill list

- Reports arrive as issues from the **Report plugin** form. Any report labelled `security` or
  `malware`, or three reports from different accounts, gets the `needs-review` label.
- After triage, add a `[[revocation]]` to `revocations.toml`, then build + sign:
  - `advisory`: a warning in apps;
  - `block-new`: no new installs, enables, updates or rollbacks to matching releases;
  - `disable`: the kill list. Matching releases stop in every app on the next refresh (at start and
    every 6 hours), including local installs with the same id or digest.
- Account takeover: `block-new` (or `disable` for shipped malware) on the vendor, then a note in the
  issue, then a recovery release is checked like a first listing.

## Keys

`craft-ext catalogue keygen --repo <dir> --out <file>` creates a key and prints the public half for
`craft_ext_core::catalogue::TRUSTED_KEYS`. Apps hold two key slots so a replacement can ship before the
old key is retired. If a key leaks, ship an app update with only the new key, then re-sign.
