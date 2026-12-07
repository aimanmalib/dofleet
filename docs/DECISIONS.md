# Design decisions

Why dofleet works the way it does, and what testing it against a live DigitalOcean account changed. The numbers
match the changelog, the tests and the commit messages.

## D1 (23 Nov 2026): a new tool, not a cleanup
dofleet replaces a set of private scripts that wrapped the same calls `doctl` already makes. Cleaning those up would still have
left a weaker doctl, so dofleet was written from scratch around one job doctl does not do: short-lived droplets that get
deleted on time. It shares no code or history with the old scripts.

## D2: expiry lives in DigitalOcean tags, not a local database
`dofleet` + `dofleet-exp-<unix time>`. Any machine with the token can reap; nothing to lose if the laptop dies.
`reap` refuses droplets without the `dofleet` marker tag, so a stray `dofleet-exp-*` tag on a hand-made droplet is ignored.
Undo: `dofleet extend NAME --keep` removes the timer.

## D3: httpx directly instead of pydo (the official Python client)
dofleet uses about 15 endpoints. A thin client keeps the install small and lets the tests run against an
`httpx.MockTransport` fake with no network. Revisit if the endpoint list grows past what one file can hold.

## D4: setup templates are shell scripts, not cloud-config YAML
Composable with `#include`, readable by anyone, no YAML dependency. cloud-init runs a `#!/bin/bash` user_data as-is.
Placeholder values are limited to a safe character set because they are pasted into shell.

## D5: design rules
1. Bilingual: every user-facing string in `locales/en.json` + `locales/ms.json`; a test fails when keys or placeholders differ.
2. Product-grade UX: menu for non-CLI users, plan + cost shown before anything is created, typed confirmation above a cost limit.
3. Change without code: presets, fallback chains, timers, limits and language live in `data/presets.toml`,
   overridden by the user's `config.toml`; setup scripts are files.
4. Small modules (each under 400 lines), decisions recorded, undo noted per decision.

## D6: region order beats size order in fallback
A user who asks for Singapore would rather get the AMD twin in Singapore than the basic size in Bangalore.

## D7 (23 Nov 2026): red team against a real account, and what changed
Measured on a real DigitalOcean account (sgp1, 3 droplets created and deleted, total cost under $0.10):
- **Lockout:** account with no SSH key + `harden` (PermitRootLogin prohibit-password, password auth off) = the emailed root
  password is useless and the box is unreachable. Fix: upload the local public key when the account has none; with no key
  anywhere keep root + password login on (`root_login`, `password_auth` template vars). Test: `test_up_without_any_key_*`.
- **"Ready" too early:** port 22 opened about a minute before cloud-init finished (ops user missing). Fix: poll
  `cloud-init status` over SSH; `unknown` (no working key) falls back to the port check.
- **Duplicate droplets:** POST /droplets was retried on 5xx. A 5xx on create can still create droplets. Fix: POST retries on 429 only.
- **`down '*'`** would delete droplets made by hand. Fix: patterns skip unmanaged droplets unless `--any`; exact names/ids always work.
- **Volumes:** attaching at create did not mount anything (filesystem stayed empty, nothing in `df`). Fix: our own mount step
  (`_volumes.sh`), run before the template. Selective destroy works but is asynchronous (volume gone 30 to 90 s later).
- **Key name leaked the host name** (`dofleet-ip-<host ip>`). Fix: name = hash of the key.
Verified on the droplet: cloud-init `done`, sudo without password, ufw active, fail2ban active, `passwordauthentication no`,
password login refused, root by key works; desktop: xrdp active, 3389 reachable, generated password matches /etc/shadow and is
not in cloud-init-output.log; volume mounted at `/mnt/<name>`. Not verified: a full graphical RDP session.

## D8: the author's own setup stays out of this repo
The author runs `reap` from cron on a server and keeps a private preset for a disaster-recovery drill (a box with two 100 GB
volumes). Those live in a separate private config, not here, so the tool and its defaults stay generic.

## D9 (23 Nov 2026): run, budget, Functions reaper, MCP, bake, GitHub Action, GPU rule
All seven were exercised on the live account the same day:
- `run tiny --sync --pull --env`: 2.3 min end to end, output streamed, result file pulled, droplet gone. Found: a second
  run seconds after a key upload got 422 "already in use" because the key list lags; keys are now looked up by MD5
  fingerprint (`GET /account/keys/<fp>`), which matched `ssh-keygen -E md5`.
- budget: `budget_usd = 0.001` refused the create before any API write.
- Functions reaper: namespace + python:3.12 action + `SCHEDULED` trigger. A droplet with a 1 min timer was deleted by the
  Function at 21:15:47 while the host cron had last run at 21:10, so the Function did it. The namespace key is only
  returned on create, so install deletes and recreates the `dofleet` namespace (idempotent). The reaper code is a
  standalone stdlib file because the runtime has nothing else.
- MCP: a real `claude -p` session created `tiny`, ran a command, deleted it, and was refused `desktop` by policy.
  Hand-written JSON-RPC (no SDK dependency); the agent only sees droplets tagged `dofleet`.
- bake: snapshot of a 10 GB droplet took 34 s; `up --baked` was ready in 40 s (vs about 150 s) with the harden setup intact.
- GitHub Action: `scripts/action.sh` run locally with Actions-style env created and deleted `pr-42` and wrote ip/name outputs.
  Inputs reach the script as env vars, never pasted into shell. Not yet run on GitHub itself (repo is private).
- GPU: this account has no GPU sizes, so the error now says so (`err.size_unknown`) instead of "sold out".
Other finds: Rich swallowed `[tor1, nyc2]` in error text as markup (now escaped); DigitalOcean reuses IPs, so every
droplet gets its own known_hosts file instead of a shared one.

## D10 (23 Nov 2026): second red team (independent reviewer) and fixes
An independent review (code only, no conclusions handed over) reported 15 findings; the two high ones and one medium were
reproduced on the fake API before fixing (verify script: extend glob tagged a hand-made `web-prod`; an MCP agent deleted a
human's `db`; a missing argument crashed the MCP server). Fixed, each with a regression test:
- `extend` only acts on dofleet droplets and never adds the `dofleet` tag (a timer would hand a foreign droplet to the reaper).
- MCP agents only see droplets they created (`dofleet-mcp` tag; `scope = "all"` to widen); any exception becomes an error reply;
  extend checks the budget. Verified live: the agent could not exec on or delete `human-db`, and could on its own `agent-box`.
- Orphan volumes: age counted from a `dofleet-detached-<time>` tag set when a sweep first sees the volume detached, not from creation.
- Budget includes what running droplets will still cost (to their timer or month end) and is checked again after a dearer fallback.
- Reapers re-read each droplet just before deleting (an `extend` in between wins); the Function treats 422 as "already going".
- `install-reaper` creates the new namespace first and removes the old one only after it works. Measured: labels must be unique
  per account (422 "label already in use"), so new namespaces get `dofleet-<unix time>`; the fake API now enforces that too.
  `--every` must map to a valid cron (5m..30m, 1h..12h, 1d).
- `run`: droplets are tracked as soon as they exist (cleanup even if waiting fails); results unpacked with tarfile filter
  "data" (test with a `../../escaped.txt` member); `--env` names validated. Volume names get a random suffix.
- GitHub Action: `version` via env, `args` for run = one shell string, `down --missing-ok` instead of `|| true`, the runner key
  is always added (`DOFLEET_UPLOAD_KEY=always`), a generated password is masked and kept out of step outputs.
Not changed: the desktop password still travels in user data (readable by processes on that droplet); documented in README.

## D11: logo, banner, demo
Mark = a droplet holding a countdown ring; the amber dot marks time already gone. Colours avoid DigitalOcean's blue on purpose
(no confusion with their brand). Wordmark and tagline are outlined paths (Space Grotesk, OFL) because GitHub does not load
fonts inside SVG. `scripts/make-assets.py` rebuilds banner-{light,dark}.svg and social.png. The demo GIF is a real recording
(asciinema + agg), with spinner time compressed; nothing in it is staged.

## D12 (23 Nov 2026): README header
One square logo (112 px, PNG 512 with a dark-theme variant), an `<h1>`, one badge row, a bold English tagline with the Malay
one in italics, and a credit line, the same layout as the author's other projects. The wide banners stay in `assets/`.
The PyPI page picks up a header change with the next release.

## D13 (23 Nov 2026): the budget check is only as fresh as DigitalOcean's usage figure
While recording the launch video, `budget_usd = 1.20` did not block a `quick` batch: `/customers/my/balance` reported 1.14 earlier
and 0.00 minutes later, with `generated_at` 19 hours old. dofleet trusted the figure it was given, so the droplet was created
(deleted within 3 minutes). Not fixable on our side: there is no fresher source for month-to-date usage. Changes: README says the
budget is a guard, not a real-time meter; `cost` prints the age of the figure when it is over an hour old (`usage_age_h` in JSON).
Committed spend of running droplets (D10) is still computed live, which is what actually stops a runaway batch.

## D14 (23 Nov 2026): reap notifications carry a level
A routine reap of a one-minute test droplet (created while verifying the Functions reaper, D9) reached the operator as a red
alert: `notify_cmd` got the message as its only argument, and a server-wide notifier that defaults to `critical` cannot tell an
expected cleanup from a problem. The delete itself was correct. A failed delete, which leaves a droplet running and costing
money, sent nothing at all. Changes: `notify_cmd` takes `{message}` and `{level}` placeholders (plain token replacement, so
braces in droplet names pass through; no `{message}` = message appended, so old configs keep working); levels are `info`
(timer ran out), `warn` (budget kill), `critical` (one or more deletes failed, one separate message). Messages say what, why
and what to do, in English and Malay. The argv is built in `dofleet/notify.py`, standard library only, so host checks can load
it on its own. The Functions reaper webhook is unchanged. What reap deletes is unchanged.

## D15 (23 Nov 2026): the reaper also removes the timer tags it leaves behind
Measured on the test account: 25 tags, 18 of them empty `dofleet-exp-<time>` tags from droplets deleted the day before.
DigitalOcean keeps a tag after the last resource carrying it is gone, so each droplet added one to the account for good
(a CI job per pull request would add hundreds). `reap` and the Function reaper now delete `dofleet-exp-*` and
`dofleet-detached-*` tags when DigitalOcean counts no resources on them, no droplet or volume listed in the same run carries
them, and their time is at least an hour past. The time rule is what makes it safe: deleting a tag strips it from everything
that has it, and new droplets and `extend` only ever write a future time while a sweep stamps the current one, so nothing
can be adding such a tag during the delete. Other tags (`dofleet`, `dofleet-preset-*`, anything of yours) are never touched.
Housekeeping only: a token without tag scopes, or a failed delete, skips it and the reap carries on.
Verified live: a non-dofleet droplet carrying `dofleet-exp-1000000000` showed `resources.count` 1 and kept its tag while the
18 empty ones went; after the droplet was deleted the count dropped to 0 and the next run removed it.
Also in 0.1.1: the gate built its wheel check from `unzip -l | grep -q` pipes, which failed at random under `pipefail`
(`SIGPIPE`, exit 141, one run in four on the host); it now lists the wheel once. The version is written in four places
(pyproject, server.json twice, `__init__`); a test now fails when they differ, after the release notes had listed only two.

## D16 (23 Nov 2026): the GitHub Action, run on GitHub for the first time
D9 had only run `scripts/action.sh` locally with Actions-style variables. The first real run (workflow `action self-test`,
manual, using the `DIGITALOCEAN_TOKEN` secret only for the run) failed before any of our code ran: GitHub refused to load
`action.yml` because an input description contained `${{ github.event.number }}` ("Unrecognized named-value: 'github'").
Every user of `aimanmalib/dofleet@main` would have hit that. Expressions are fine in defaults and in `runs`, not in
descriptions; a test now checks that. The second run passed: `up` set the ip and name outputs, `down` deleted the droplet,
and `run` executed `uname -a` on a fresh droplet and deleted it (2.8 min). It also showed a leak: each job left its runner
SSH key (`dofleet-<hash>`) on the account, so a busy repository would collect hundreds. The step now records whether the
key was on the account before it ran and removes it on exit only if the step added it and dofleet named it
(`scripts/action_key.py`, standard library only). The droplet keeps the key, so later steps can still SSH in.
Same day: `dofleet mcp` no longer exits when there is no token (directories such as Glama start the server to list its
tools); calls report the missing token instead, and the argument descriptions now carry the policy limits.

## D18 (7 Dec 2026): the desktop preset, logged into for the first time
D7 and D9 checked that `desktop` reached "ready" and that port 3389 answered; nobody had opened a session. The first real
login (FreeRDP in a container, against a fresh droplet) accepted the password and closed the session within two seconds.
xrdp's log showed why: the session module connected to port 3389, xrdp's own port, instead of the Xorg session. The setup's
`sed` set every `port=` line in `xrdp.ini` to the RDP port, and `[Xorg]` needs `-1` (the session manager picks the port). The
edit is now limited to the `[Globals]` section; with the default file restored and that edit applied, the same login showed
the XFCE desktop. A test runs the rendered edit on a sample `xrdp.ini` and checks that only the listening port changed.
"Ready" still means the setup finished, not that a desktop session works; a login check would need an RDP client on the
machine running dofleet, which most do not have.

## D19 (7 Dec 2026): the Action's Marketplace name
GitHub Marketplace refused `name: dofleet` in action.yml: a Marketplace name cannot match an existing action, user or
organisation, and a GitHub user called `dofleet` exists. The action is now named "dofleet DigitalOcean droplets". The name
only labels the listing and the step in the Actions log; workflows refer to the repository (`aimanmalib/dofleet@<ref>`).

