# HANDOFF

Snapshot of where the work stands, so a fresh session can pick up without re-deriving
context. **`v1.3.1` stops silent restore from dropping `state.json` at logout.** `v1.3.0`
added an Open at Login checkbox.

If the log has moved past that, only the round-by-round narrative below is behind — the design
invariants in [AGENTS.md](AGENTS.md) and the open items in [TODO.md](TODO.md) are maintained
separately and still apply. Check `git log --oneline` first either way.

Read [AGENTS.md](AGENTS.md) first — it holds the safety rules and the design invariants. This
file is only "what just happened, and what is next".

---

## Where things stand

Everything found across the review rounds is fixed, and the items that had been parked as
deliberate deferrals are now closed too. **One functional gap is left, by choice** — see
"Next up".

| Round | Outcome |
|-------|---------|
| First review (25 findings) | 22 fixed, 3 deferred |
| Second review (11 findings, after the first round) | 11 fixed |
| Manual test matrix (7 scenarios, real auth dialog) | 7/7 passed |
| Remaining-work round (single instance, caffeinate, quoting) | 3 closed |
| Keep Awake verification | passed |
| Display question (three attempts) | settled by the lock-screen test |
| README audit against the code | 5 corrections, no code changes |
| Deferred-items round (boot daemon, dist/, versioning, entitlement) | 4 closed |
| Boot cleanup, real install and restart | verified, all three paths |
| Quality checklist (exit cleanup, battery safety) | exit cleanup clean; battery guard added |
| Per-mode session limits | duration, thermal state and battery thresholds; inline menu bar panel |

Narrative of every change: [WALKTHROUGH.md](WALKTHROUGH.md) — the most recent round is §10.
Everything still open, all of it by choice: [TODO.md](TODO.md).

```
0a4c5e2  Add Open at Login and release LidClosed 1.3.0 (#4)
9540ac8  Prepare protected macOS signing and release drafts (#3)
5b215c9  Release LidClosed 1.2.1 (#2)
b54a262  Add live timer changes and clock deadlines for LidClosed 1.2.1
1806be8  Release LidClosed 1.2.0 and automate future releases (#1)
137a8df  Publish GitHub releases when the bundle version changes
682b765  Add session limits and menu bar panel for LidClosed 1.2.0
b71af1b  Point the handoff at the battery guard commit
da087e5  Add a battery guard for Lid Closed Mode
4f1fa49  Make the handoff self-orienting for a fresh session  (v1.0.0)
fca48d9  Record the logout-gap analysis before deferring it
1aaa18a  Record the boot cleanup verified on real hardware
a87e17c  Close the deferred items: boot cleanup daemon, installer hardening
fae9171  Purge the last traces of the reverted display claim
8ecba91  Correct the README against the code
8d6d78e  Restore the complementary display behaviour, settled by the lock screen
5479a2c  Reconcile the deferred-item count in HANDOFF
0473858  Bring the handoff docs in line with the finished state
56e5a5a  Grey out Keep Awake while Lid Closed Mode is on
8aa9f8e  Revert the display-sleep claim: measured, pmset disablesleep covers it too
47fdb11  Add scripts/state.sh for inspecting live state
c5f6724  Report both protections in the status line
453eca3  Correct a wrong claim: the two mechanisms are complementary, not redundant
54f16f0  Close remaining TODO items: single instance, caffeinate option, quoting
```

Read the display-related commits as a sequence, not individually: `453eca3` claimed the two
mechanisms are complementary, `8aa9f8e` and `56e5a5a` reversed that on the strength of a
mismeasured idle test, and `8d6d78e` restores it after the lock-screen test settled the
question. **`453eca3`'s conclusion is the correct one.** WALKTHROUGH.md §8 has the full account.

## What changed most recently

**Silent restore fix (v1.3.1).** Found during the TODO.md §1.1 logout test on 2026-11-30:
unprivileged `pmset disablesleep 0` exits 0 while refusing, so `attemptSilentRestore()`
deleted `state.json` and left sleep disabled with no owner. It now re-reads `pmset -g` and
keeps the marker unless sleep is really back. The same test showed a `sudo launchctl submit`
probe dies at logout, so the `/dev/console` = `root` measurement for option C is still open
and needs a real LaunchDaemon. The session guard (one-minute timer, battery limit after
unplugging) was verified on hardware by the developer the same day.

**Open at Login (v1.3.0).** A checkbox in the panel footer registers the app bundle with
`SMAppService.mainApp`; Quit moved to a power button in the panel header. It is a plain login item, not the `SMAppService` privileged helper
ruled out in TODO.md §2.1. If macOS reports `requiresApproval`, the toggle opens System
Settings → Login Items. Not covered by tests: it calls the real service, and registering a
login item from `swift test` would change the developer's machine.

**Panel status icon.** The header shows a moon while idle, a laptop for Lid Closed
Mode, and a cup for Keep Awake. Both symbols appear together when both modes are
active. An externally managed sleep setting shows a warning symbol.

**Active timers.** Saving a changed duration starts a full new countdown. A clock
timer ends at the next occurrence of the chosen local time. Keep Awake keeps its
existing child. Lid Closed Mode asks for administrator approval, then updates the
root marker under the existing lock. Its helper computes relative durations at that
point and rejects a clock deadline that has passed. Battery and thermal settings
remain next-session preferences.

**Release workflow.** Pull requests and pushes to `main` run the macOS tests.
The release preparation branch replaces automatic public releases with a protected, signed PKG draft workflow. See [the runbook](docs/MACOS-RELEASE.md) for the separate approval and clean Mac acceptance gates.

**Version display.** The panel footer reads the release version from the bundle.
The installer preserves the version in `Resources/Info.plist` and records the build
number and commit separately. Older tags no longer override the version on new builds.

**Menu bar panel (2026-11-07, working tree).** The two mode switches and their summaries
are shown in one native popover. **Edit limits** expands the form inside the selected card.
Saving updates that mode's next-session preferences; drafts survive collapsing or dismissing
the panel. The old modal form was removed. The panel was exercised in an isolated AppKit
preview, with mock power commands: both modes saved independently, invalid battery input
stayed inline, and Keep Awake updated the current state and deadline without closing the panel.

**Session limits (2026-11-07, working tree).** The menu saves separate duration, thermal,
and unplugged battery thresholds for each mode, applied at the next start. Keep Awake
stops its `caffeinate` child in the app. Lid Closed Mode stores the active limits in the
root-owned marker and uses the existing minute-by-minute daemon. The helper checks the
initial conditions before enabling, validates and serializes privileged changes, and
handles the previous timestamp-only marker. Old and missing helpers still support the
original mode; custom limits are refused until the new guard is available.

The suite passed 69 tests. An isolated native dialog accepted a valid custom duration and
kept the form open on invalid input. A helper run against mock system commands verified
activation, all three restore conditions, legacy markers, external ownership, and boot cleanup.
The release bundle and new helper were installed and the guard loaded. See “Next up”
for live verification of the session limits on hardware.

Historical v1.1.0 behavior:


**Battery guard (2026-10-14).** A second LaunchDaemon,
`com.akwnnwastaken.LidClosed.batteryguard`, runs the helper's new `battery-guard` subcommand
every minute. If LidClosed's marker is present and the Mac is on battery at 20% or below, it
gives sleep back. The helper's `enable` refuses in that state. On the app side the only changes
are a refresh on wake, so the icon does not lie after the guard fires, and a log line. Two
things that are easy to get wrong:

- **It acts while the app is running** — the reverse of `cleanup`'s liveness guard, and on
  purpose (AGENTS.md invariant 15).
- **It is a separate daemon, not a `StartInterval` on the cleanup daemon.** A timer on
  `cleanup` would be TODO.md §1.1's rejected option B.

The previous round, kept for context:

Lid Closed Mode no longer calls `pmset` directly when the full installation is present. It goes
through a **root-owned helper** (`/Library/PrivilegedHelperTools/…`), and a **LaunchDaemon**
runs that helper once at every boot to undo an override a previous session never restored.
That closes the app's last functional defect: a restart used to leave the Mac unable to sleep
until LidClosed was launched again.

Three things about it that are easy to get wrong:

- **The helper's `root:wheel` ownership is a security boundary.** The app invokes it through an
  admin prompt, so a user-writable helper would hand root to any process running as the user.
  It lives under `/Library` because that is `root:wheel` and not group-writable, unlike
  `/Library/Application Support`.
- **The `pmset` fallback is deliberate.** No helper installed — a hand-built copy, a `cp -R`
  install — and the app behaves exactly as it did before the daemon existed.
- **There are two markers now.** `state.json` in the user's home is what the app reads;
  `/var/db/com.akwnnwastaken.LidClosed.active` is what the daemon reads, because at boot no
  user home is guaranteed to be available.

`./scripts/uninstall.sh` is new and is now the documented way to remove things: it restores
sleep first, while the helper still exists.

## Verification status

- `swift build` debug and release: clean, zero warnings.
- `swift test`: **69 tests** passing. Covers the `pmset -g` parser; the full transition table
  (activate success/cancel/failure/external-override, deactivate
  success/cancel/failure/unowned, silent restore success/failure/unowned, external-change
  syncing, state file contents); helper routing and all three fallback cases; privileged-command
  quoting, including a round trip through a real `/bin/sh` with hostile arguments; the
  `caffeinate` keeper; the single-instance lock; every reachable status line; and session-limit enforcement, including the helper's
  time, thermal, and battery decisions and refusal to start without a compatible guard.
- Manual scenarios against the real authentication dialog: enable with password, enable
  cancelled, disable with password, disable cancelled (×4), `kill -9` then relaunch recovery,
  external `pmset` change, and external override not being claimed.
- Keep Awake verified through the real menu, including that its `caffeinate` child exits by
  itself after `pkill -9` on the app.
- Single-instance lock verified with two real instances: the second logs
  `Another instance is already running` and exits without triggering recovery.
- Helper and boot daemon verified on real hardware, through an actual restart — see the section
  below for the log evidence and the exact procedure.
- Established by measurement, because none of it could be assumed: AppleScript really returns
  **-128** on cancellation; hardened runtime does **not** break `do shell script`;
  `MainActor.assumeIsolated` back-deploys to macOS 13; `SleepDisabled` persists in
  `/Library/Preferences/com.apple.PowerManagement.plist` across reboots; an ad-hoc signature is
  **forgeable** without a certificate; an orphaned `caffeinate` child is **not** reaped when its
  parent dies, which is why `-w <pid>` is mandatory; and `pmset disablesleep` does **not** hold
  the **display** on — established with the lock screen, after an idle test said otherwise.

### Boot cleanup, verified on real hardware (2026-08-09)

Installed with `./scripts/install.sh`, switched Lid Closed Mode on, confirmed
`boot marker: present`, then restarted **without** switching it off. All three code paths
appeared in one run:

```
22:04:45  logger[63323]  cleanup: LidClosed is running, leaving the override alone
22:16:34  logger[63941]  cleanup: LidClosed is running, leaving the override alone
22:21:46  logger[593]    boot cleanup: restored system sleep left disabled by a previous session
```

- The first is a manual `cleanup` with the app live — the liveness guard.
- **The second is `launchctl bootstrap` during the install**, with lid-closed mode switched on.
  The guard is what stopped that from restoring sleep under a running app that still believed
  it owned the override. The hazard was real, not theoretical.
- The third is the boot run. `pid 593` is the giveaway: launched by launchd early in boot,
  before login. Afterwards `./scripts/state.sh` read `lid closed: off` and
  `boot marker: none`.

The self-heal on the app side was confirmed in the same run. `state.json` lives in the user's
home and the daemon cannot touch it, so it survived the reboot; macOS relaunched the app at
login as pid 1564, `recoverStaleState()` found sleep already enabled, and it cleared the stale
marker **without prompting** — which is the designed behaviour, not a missed prompt.

To repeat the test:

```bash
./scripts/state.sh   # confirm "boot marker: present" BEFORE restarting
                     # if it reads none, the pmset fallback was used and the test proves nothing
/usr/bin/log show --last 30m --style compact --predicate 'process == "logger"' | grep -i cleanup
```

Note `/usr/bin/log`, not `log` — see the zsh trap in AGENTS.md.

## First thing to do in a new session

Do not assume the machine is idle — the developer uses this app.

```bash
./scripts/state.sh
```

An active override owned by a running instance is a normal working state, not a leak. It now
also reports which build is installed, and whether the helper, daemon and boot marker are in
place. AGENTS.md has the escape hatch if something is genuinely stuck.

---

## Next up

**Verify the session guard on hardware.** Quit the installed app, run
`./scripts/install.sh` from a real terminal, and check that `./scripts/state.sh` reports
`session guard: loaded`. Start a one-minute Lid Closed session and verify that system sleep
returns by the next guard run without a prompt. Repeat with a battery limit above the
current charge (start plugged in, then unplug). Check a real macOS thermal transition
separately. The guard logs through `logger`:

```bash
/usr/bin/log show --last 1h --style compact --predicate 'process == "logger"' | grep -i "session guard"
```

Then, as before:

One item, deliberately not started: **logout while the Mac stays on** still leaves the override
in place, because nothing reboots and the daemon only runs at boot.

TODO.md §1.1 now carries the full analysis rather than a summary — what happens step by step,
why the root requirement makes it awkward, four candidate designs (A–D) with their real costs,
a recommendation, and the one measurement that has to come before any code. It was deferred on
2026-08-09 with no decision taken between the options. **Read that section before touching
this, and do not start without asking** — the cheap-looking option is the one that quietly
makes security worse.

---

## Decisions already made — please do not re-litigate

A fresh reviewer tends to flag these as bugs. They are choices, with reasons.

- **The boot daemon is a one-shot, not a persistent service.** `RunAtLoad` with no `KeepAlive`
  covers every route by which the Mac goes down, because the setting is still there on the way
  back up. A root process running continuously with the ability to change power settings is a
  larger standing risk than the residual it would remove.
- **The helper writes a second marker instead of reusing `state.json`.** At boot there is no
  guaranteed user home to read. Not redundancy.
- **The session guard is a root one-shot every minute, and it acts while the app is running.**
  Chosen over app-side checks because restoring sleep needs root and nobody can authenticate
  with the lid shut. It takes no input, so it is not the persistent IPC service rejected
  above. An old marker keeps the original 20% unplugged battery limit.
- **`cleanup` refuses to act while a LidClosed process is alive.** This is not defensive
  padding: `launchctl bootstrap` during a re-install runs it immediately, and without the guard
  it would restore sleep under a running app that still believed it owned the override.
- **The two mechanisms are complementary and both stay available.** `pmset disablesleep` does
  not hold the display on; `caffeinate` does. Settled by locking the screen — with only
  lid-closed mode active the display turns off, with only Keep Awake active it stays on.
  **Do not use an idle-timeout test to re-check this.** Two earlier sessions got opposite wrong
  answers, the second because `UserIsActive` assertions (`rcd`, `powerd`'s `lidopen`) had held
  the display on for tens of minutes and do not show up under `PreventUserIdleDisplaySleep`.
  See WALKTHROUGH.md §8 and the trap in AGENTS.md.
- **Keep Awake was briefly greyed out while lid-closed mode was on, and that was reverted.** It
  rested on the mismeasurement above. Do not reintroduce it without the lock-screen check.
- **The IOKit assertion inside `PowerManager` was removed on purpose.** It asserted only
  `PreventUserIdleSystemSleep`, which `pmset disablesleep` already covers, and did nothing for
  lid-close sleep — so requiring both to agree created a state where sleep was disabled with no
  way to turn it off.
- **Cancelling Enable shows no alert; cancelling Disable does.** Cancelling an enable changes
  nothing and the menu already reads Inactive. Cancelling a disable leaves the Mac unable to
  sleep, which is surprising and must be reported.
- **Recovery does not skip when the owning pid is still alive.** Pids are recycled, and wrongly
  skipping recovery is the worse failure. The second-instance problem that would otherwise
  create is solved by `InstanceLock` instead.
- **The two mechanisms keep separate lifecycles.** `PowerManager` has ownership tracking and
  recovery because it mutates a persistent system setting; `AwakeKeeper` has neither because
  `caffeinate -w` cleans itself up.
- **`caffeinate` keeps `-dimsu` including `-u`.** Its five-second expiry is understood: it acts
  as a one-shot display wake, and `-d` does the sustained work.
- **Ad-hoc signing is kept, but is not claimed as a security control.** Root ownership of the
  installed bundle and the helper is the mitigation. Do not "strengthen" the docs back toward
  saying signing prevents tampering.
- **No `SMAppService` helper, no notarization.** Deliberate scope limits, with the consequences
  written down in TODO.md §2.
- **`install.sh` and `uninstall.sh` do nothing when run non-interactively.** A safety property,
  not an oversight — `install.sh` previously defaulted to running `sudo` in a pipe.
