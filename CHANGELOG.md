# Changelog

## 0.1.4 (7 Dec 2026)

- The GitHub Action is now named "dofleet DigitalOcean droplets" so it can be listed on GitHub Marketplace. Marketplace names
  must not match any GitHub account, and `dofleet` is taken by another one. Workflows keep `uses: aimanmalib/dofleet@<ref>`; nothing else changed.

## 0.1.3 (7 Dec 2026)

- The `desktop` preset now opens a working desktop. Its setup changed every `port=` line in `/etc/xrdp/xrdp.ini`, including
  the session sections, so each RDP login connected back to xrdp itself and closed at once (the password was accepted, then
  the window shut). Only the listening port in `[Globals]` changes now. Found and checked with a real RDP login; a test covers it.
  Droplets made with 0.1.2 or earlier: `sudo apt-get install --reinstall -o Dpkg::Options::=--force-confmiss xrdp` after moving
  `/etc/xrdp/xrdp.ini` aside, then `sudo systemctl restart xrdp`, or create a new one.

## 0.1.2 (23 Nov 2026)

Documentation only; no code changes.

- The design decisions moved to `docs/DECISIONS.md`. The 0.1.1 PyPI page linked the old location, which no longer exists.
- README: Glama score badge and a Work with Sasa Teguh card.

## 0.1.1 (23 Nov 2026)

- `reap` and the Function reaper delete the empty `dofleet-exp-*` and `dofleet-detached-*` tags that deleted droplets and
  volumes leave behind. DigitalOcean keeps a tag forever, so every droplet used to add one to the account for good. Only
  tags nobody carries and whose time is over an hour past are touched; other tags stay. A token without tag scopes still reaps.
  After upgrading, run `dofleet install-reaper` again so the Function gets the new code.
- `notify_cmd` can carry `{message}` and `{level}` placeholders. `reap` sends `info` for droplets whose timer ran out,
  `warn` for droplets deleted because the month budget was reached, and `critical` when a delete fails (a failed delete
  used to send nothing). Messages now say why it happened and what to do. Configs without placeholders work as before.
- GitHub Action: it failed to load on GitHub ("Unrecognized named-value: 'github'") because an input description held
  an expression; fixed and run for real (up, outputs, down, run). The runner's SSH key no longer stays on the account
  after each run (it was one key per job); a key that was there before the step is left alone.
- `dofleet mcp` starts without a token, so MCP clients and directories can list its tools; each tool call then reports
  the missing token. Tool arguments now have descriptions that include the policy (allowed presets, longest timer).
- `dofleet cost` says how old DigitalOcean's month-to-date figure is when it is over an hour old (`usage_age_h` in JSON).
- PyPI page: links to other repo files point at GitHub, project links (issues, changelog), Python version classifiers.

## 0.1.0 (23 Nov 2026)

First version. Rewritten from scratch; it shares no code with the private scripts it replaces.

- `up` with presets, sold-out fallback across sizes and regions, cost shown before confirm, wait until the port answers
- Expiry timers as droplet tags, `reap` for cron, `extend`
- `ls` with spend so far and time left, `cost`, `sizes`, `down`, `restart`, `ssh`, `whoami`
- Setup templates: harden, docker, desktop (XFCE over RDP)
- English and Bahasa Melayu output, `--json` everywhere, numbered menu
- Block storage volumes (`volumes` / `--volume`): mounted on boot, deleted with the droplet, orphans reaped
- Accounts without an SSH key: local public key uploaded; with no key at all, root password login stays on
- "Ready" waits for cloud-init to finish (over SSH); setup failures are reported
- `run`: one job on a fresh droplet (copy up, run, copy back, delete), exit code passed through
- Month budget (`budget_usd`, `budget_action`): blocks creates, reaper can stop the fleet; GPU sizes need a timer
- `install-reaper`: the reaper as a scheduled DigitalOcean Function (no local cron needed)
- `mcp`: MCP server so AI agents can borrow droplets under a policy, without the token
- `bake` / `up --baked` / `snapshots`: boot from a finished setup in about 40 s
- GitHub Action (`action.yml`) for CI jobs and pull request previews
- `gpu` preset; per-droplet known_hosts (DigitalOcean reuses IPs); SSH key looked up by fingerprint
- Logo, light/dark banner, social preview, real demo GIF in the README; security model section
- Second red team: extend/MCP scoping, detached-volume clock, committed spend in the budget, reaper re-check before delete,
  new-before-old reaper install, safe tar extraction, Action input hardening (design decisions, D10)
- Safety: glob patterns in `down` skip droplets dofleet did not make (`--any` to include); create is never retried after 5xx;
  `reap` keeps going when one delete fails and treats 404 as done; `notify_cmd` hook
