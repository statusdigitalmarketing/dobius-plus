# Lessons Learned — Dobius+

> This file is READ at the start of every session and APPENDED TO whenever a mistake is made or a non-obvious pattern is discovered.
> It accumulates institutional knowledge across sessions. Never delete entries — only mark outdated ones.

---

<!-- New lessons are appended below this line -->

### [Deployment] — 2026-04-30
- **MISTAKE**: Released v1.0.3 with the auto-updater wired up, but Brett's app silently failed to update. The bug: `latest-mac.yml` referenced `dobius-plus-1.0.3-arm64-mac.zip` while the actual uploaded file was `Dobius+-1.0.3-arm64-mac.zip`. The download URL 404'd, so `electron-updater` aborted silently with no user-visible error.
- **FIX**: `electron-builder` defaults the `artifactName` to use `${productName}` ("Dobius+") for filenames, but writes `latest-mac.yml` URLs using `${name}` ("dobius-plus") from `package.json`. They never match unless you pin `artifactName` explicitly. Added to `electron-builder.yml`:
  ```yaml
  mac:
    artifactName: ${name}-${version}-${arch}-mac.${ext}
  dmg:
    artifactName: ${name}-${version}.${ext}
  ```
  After this, the YAML's `url:` fields match the actual filenames. v1.0.4+ ships clean. v1.0.3 was patched by re-uploading renamed copies via `gh release upload --clobber`.
- **CONTEXT**: This is silent — there is no warning at build time, no error in the published release, nothing in `electron-updater`'s logs unless you enable verbose logging. The only way to detect it is to fetch `latest-mac.yml` from the release and HEAD-check each `url:` field.
- **DETECTION**: `python3 -c "import urllib.request; print(urllib.request.urlopen('https://github.com/statusdigitalmarketing/dobius-plus/releases/latest/download/latest-mac.yml').read().decode())"` — confirm each `url:` line is a filename that exists in the release assets list (`gh release view vX.Y.Z --json assets --jq '.assets[].name'`).

### [Build] — 2026-04-30
- **MISTAKE**: `electron-builder` v26 doesn't auto-sign the DMG container. The .app inside is signed and notarized via the build, but double-clicking the DMG itself triggers a Gatekeeper warning because the wrapper isn't signed. Caught by Brett seeing "Apple could not verify..." after his first install attempt.
- **FIX**: Manual post-build step — `codesign --sign <hash> --timestamp <dmg>`, then `xcrun notarytool submit --wait`, then `xcrun stapler staple`. See RELEASING.md step 3. Until automated, this MUST happen for every release or first-time installs will hit the warning.
- **CONTEXT**: The .app inside the DMG passes Gatekeeper because notarization stapled to it. But macOS's `spctl -a -t install` evaluates the DMG container separately. `electron-builder` v26 has no built-in toggle to sign the DMG; it's a known limitation.
- **DETECTION**: `spctl -a -vvv -t install dist-electron/dobius-plus-*.dmg` — should report `accepted, source=Notarized Developer ID`. If it says `rejected, source=no usable signature`, the DMG wasn't signed.

### [Configuration] — 2026-04-30
- **MISTAKE**: Used `notarize: { teamId: "..." }` (object form) in `electron-builder.yml`. electron-builder v26 changed the schema — `notarize` is now a boolean only. Build failed with `notarize: should be a boolean`.
- **FIX**: Use `notarize: true`. Team ID comes from the `APPLE_TEAM_ID` env var, not the YAML.
- **CONTEXT**: This is a v25 → v26 breaking change. The `notarize` object form was the recommended config for v25 and earlier; older docs/blog posts still show that.
- **DETECTION**: Build error message mentions `notarize: should be a boolean`. Or grep electron-builder.yml: `grep -A2 "notarize:" electron-builder.yml` — if it has nested fields, it's the old format.

### [Configuration] — 2026-04-30
- **MISTAKE**: Used `mac.identity: "Developer ID Application: Status Consulting Firm LLC (Z349CC556Z)"` (full cert name) in `electron-builder.yml`. Build failed with `Please remove prefix "Developer ID Application:" from the specified name`.
- **FIX**: Strip the prefix — `identity: "Status Consulting Firm LLC (Z349CC556Z)"`. electron-builder picks the right cert when both Apple Distribution and Developer ID Application certs exist for the same team. (Note: when calling `codesign` directly, this same name is *ambiguous* and you must use the SHA hash. Different tools, different conventions.)
- **CONTEXT**: electron-builder enforces this naming convention. The cert in Keychain shows the full name, which is misleading.
- **DETECTION**: Build error message mentions `remove prefix "Developer ID Application:"`. Grep: `grep "identity:" electron-builder.yml` — value should NOT start with "Developer ID Application:".

## Pre-populated rules — audit 2026-06-13

> Appended, not overwritten; only rules not already present above. These runtime/build gotchas were documented in the root `CLAUDE.md` but were missing from this lessons file. Each is a standing rule.

- **Never use null bytes (`\x00`) in `execFile` args** — Node throws `ERR_INVALID_ARG_VALUE`. Use a text separator like `||SEP||` instead (see `git-service.js` commit-log format).
- **Dev process name is `"Electron"`**, not the app name — use `tell process "Electron"` in AppleScript during dev. The display name only applies to packaged `.app` builds.
- **`build-and-install.sh` MUST `rm -rf` the old `.app` before `cp -R`** — asar overwrite issue. Do not "optimize" that step away.
- **All terminal tabs stay mounted (CSS `display:none`)** — unmounting a tab kills the xterm buffer + the underlying PTY.
- **Native modules need `electron-rebuild`** (`node-pty`, `better-sqlite3`) after any dependency change, or the app fails to load the native addon at launch.
- **Remove the `remote-debugging-port` switch before shipping** (it enables CDP for Playwright/testing). Not currently present in `main.js` — treat this as a pre-ship check, keep it absent in release builds.
- **`~/Library/Application Support/Dobius/config.json` is managed by `config-manager.js` — do NOT hand-edit.**
- **The working tree currently has a large in-flight dashboard feature uncommitted** (Costs/Prompts/Search/ChangeFeed + a file-change service). Review and branch deliberately before building over it; don't blow it away.

## Asana queue (Auto Mode) — 2026-06-14
- **Asana `/tasks` query cannot combine `project` + `assignee`.** Asana returns HTTP 400 "Must specify exactly one of project, tag, section, user task list, or assignee + workspace". `fetchNewTasks` in `electron/asana-queue.js` must query by **project only** (`?project=<gid>&completed_since=...&opt_fields=<incl. assignee>`) and filter to the lane assignee **client-side** (`t.assignee?.gid !== gid`). Reintroducing `&assignee=` in that URL silently breaks every Auto Mode poll.
- **Auto Mode runs in the INSTALLED app, not dev.** Any `electron/` change (e.g. the token fallback or the query fix) only takes effect after `./build-and-install.sh`. The installed app reads the Settings PAT via `asanaToken()` (`process.env.ASANA_PAT || getAsanaQueue().pat`) — a Finder-launched app has no env PAT, so the config `pat` fallback is required.
- **Verify the queue end-to-end via the bridge**, not just config: `POST http://127.0.0.1:8421/asana/fetch` with `{ "projectName": "<allowlisted name>" }` and the token from `userData/voice-bridge-token`. `ok:true` + non-empty `tasks[]` means detection works through the live app. `seen[]` in `config.asanaQueue.autoMode` filling to `MAX_TASKS_PER_TICK` (3) confirms a poll actually dispatched.

### [Architecture] — 2026-06-12
- **MISTAKE**: `work-registry.js` `rehydrate()` restored persisted items from `config.workRegistry.items` verbatim, including `status: 'running'`. A `running` item cannot survive a process restart (its PTY/tab is gone and rehydrate never recreates a watcher), so it sat `running` forever. The concurrency cap in `registerWork` counts running items (`running.length >= maxConcurrentAgents`, default 1), so a single phantom-running item from a prior session permanently blocked ALL new Conductor/iMessage work dispatch with `concurrency cap: 1/1 agents already running` for a tab that no longer existed.
- **FIX**: In `rehydrate()`, reconcile any persisted `status === 'running'` item to `'interrupted'` (stamp `completedAt`/`lastUpdate`/`finalReport`), then `persist()`. Do NOT fire a final-report iMessage on rehydrate (would spam on every launch) — it's a silent status fix. The cap then counts only genuinely-running (current-session) items.
- **CONTEXT**: Classic stale-persisted-state bug. Any state that means "a live process exists" (running/active/in-flight) must be reconciled on load, because the process it referred to died with the previous session. Applies to anything persisted that implies a live OS resource.
- **DETECTION**: `grep -n "status === 'running'" electron/work-registry.js` — rehydrate must reconcile, not just `items.set(e.workId, e)`. Verified via before/after ship-test in /tmp: a seeded `running` item blocked `registerWork` (ok:false) pre-fix, registered fine (ok:true) post-fix, while the cap still blocked a genuine second concurrent agent.

### [Build] — 2026-06-12
- **MISTAKE**: App crashed on launch with `Uncaught Exception: ReferenceError: completed is not defined` at `electron/voice-bridge.js:638`. The CLI helper scripts (`CLI_*_SCRIPT`) are authored as JS **template literals** (backtick strings). Line 638 was `STATUS="${3-completed}"` (bash default-value expansion). Inside a backtick string, JS parses `${3-completed}` as the interpolation `${3 - completed}`, evaluates it at module load, and `completed` is not a JS variable, so the whole main process throws before the app window can open.
- **FIX**: Escape the `$` so it stays literal bash: `STATUS="\${3-completed}"`. Any bash `${...}` brace-expansion inside these template-literal scripts MUST be backslash-escaped. The already-correct siblings (`\${1-}` line 696, `\${1-list}` line 802) show the intended pattern.
- **CONTEXT**: Bare `$1`, `$@`, `$#`, `$*` are safe (no brace, JS ignores them). Only `${...}` is dangerous because JS treats `{` as the start of an interpolation. This bites whenever you add a bash default/substitution to a CLI helper.
- **DETECTION**: `grep -nP '(?<!\\)\$\{[0-9@*#]|(?<!\\)\$\{[A-Za-z0-9_]+:?-' electron/*.js` — finds UNescaped bash brace-expansions inside JS strings. Every hit must have a preceding backslash.

### [Build] — 2026-06-12
- **MISTAKE**: After the v1.0.22 build (built 09:47), EVERY terminal tab opened blank and would not start; new sessions and `claude --resume` both came up empty. Root cause: electron-builder's asar-unpack step stripped the execute bit on node-pty's `spawn-helper` Mach-O binary (bundled at `app.asar.unpacked/node_modules/node-pty/build/Release/spawn-helper` as `-rw-r--r--` instead of `-rwxr-xr-x`). node-pty execs spawn-helper to launch the shell behind each PTY; with no +x the exec fails (EACCES), the pty opens but the shell never starts, so the tab is blank. Source `node_modules` copy was correct (0755) — only the packaged copy was broken, which is why it built fine and ran broken.
- **FIX**: Two parts. (1) Immediate: `chmod +x` the installed app's spawn-helper (no app restart needed — spawn-helper is exec'd fresh on each pty.spawn). (2) Permanent: added `build/after-pack.cjs` electron-builder `afterPack` hook that `chmod 0755`s spawn-helper after packing and before signing, so the signature seals the correct mode. Wired via `afterPack: build/after-pack.cjs` in `electron-builder.yml`. Hook throws if spawn-helper is missing (better to fail the build than ship blank terminals).
- **CONTEXT**: Applies after any `npm install` / `electron-rebuild` / version bump that triggers a fresh electron-builder pack. The bit can drop again on any rebuild without the afterPack guard. Known electron-builder + node-pty packaging interaction, not specific to one Electron version.
- **DETECTION**: `test -x "/Applications/Dobius+.app/Contents/Resources/app.asar.unpacked/node_modules/node-pty/build/Release/spawn-helper" && echo OK || echo BROKEN` — run after every build. Also: `ls -la <that path>` should show `-rwxr-xr-x`.

### [Performance] — 2026-06-12
- **MISTAKE**: Clicking into the Dashboard crashed the MAIN process (EXC_BREAKPOINT/SIGTRAP, v1.0.22). Root cause: `DashboardView` mount calls `dataLoadAllSessions()` -> `loadAllSessions()`, which fanned `parseJsonl(file, 5)` across ALL ~/.claude transcript files at once (6,773 files, 927MB). `parseJsonl`'s `limit` arg did NOT limit reading: it `fs.readFile`'d the WHOLE file, `JSON.parse`'d every line, then sliced the last 5 at the very end. One 24MB transcript = +95MB parsed in memory; all of them concurrently = multiple GB = main-process heap OOM = V8 fatal. JS try/catch and uncaughtException handlers CANNOT catch a V8 heap-OOM abort, which is why it surfaced as a bare SIGTRAP crash report with no logged reason.
- **FIX**: (1) `parseJsonl` now reads only a bounded TAIL of the file when `limit > 0` (new `readTail()` reads backward in 64KB chunks, 4MB cap) instead of the whole file. Verified identical last-5/last-100 output vs the old full read, with +0MB vs +95MB memory on a 24MB file. (2) `loadAllSessions` flattens all files into one list and processes them through a new `mapLimit(items, 24, fn)` bounded worker pool instead of nested unbounded `Promise.all` (also prevents EMFILE from thousands of simultaneous opens). (3) Added `setupCrashLogging()` in main.js (uncaughtException/unhandledRejection/render-process-gone/child-process-gone -> userData/crash.log) so the NEXT failure leaves a readable reason. Honest limitation: native (node-pty/sqlite) aborts and V8 heap OOM still produce a system .ips and bypass the JS handlers; the real defense for those is not loading GB into memory (fix 1+2).
- **CONTEXT**: Any IPC handler in the main process that reads/parses unbounded amounts of `~/.claude` data is an OOM risk that grows as transcript history grows. A `limit` parameter is only real if it bounds the I/O, not just the returned slice.
- **DETECTION**: `grep -n "readFile" electron/data-utils.js` — any whole-file read feeding a `slice(-limit)` is the anti-pattern. Also: `du -sh ~/.claude/projects` (927MB at time of bug) shows how much the old loader tried to hold at once.

### [Architecture] 2026-08-01 (tear-off PTY ownership on window close)
- **MISTAKE**: When fixing the tear-off audit, I gated a tear-off window's PTY kill on ownership read at the `'closed'` event (`getTerminalWebContentsId(id) === myWcId`). Codex proved that at `'closed'` the window's `webContents` is ALREADY destroyed, so the owner lookup returns `null`, `null === myWcId` is false, and normally-closed tear-offs SKIPPED their kill and leaked the PTY. A prior attempt reading ownership at `'close'` (webContents still alive) worked for user closes but `win.destroy()` (timeout/quit paths) skips `'close'` entirely, so that snapshot never ran.
- **FIX**: The correct predicate at `'closed'` is "kill iff NO live window still owns it": `if (getTerminalWebContentsId(tearOffTabId) === null) killTerminal(tearOffTabId)`. `getTerminalWebContentsId` returns `null` when the entry is gone OR `webContents.isDestroyed()`. This one check covers every case: normal close (owner destroyed, so null, so kill), aborted tear-off with the SOURCE window still open (source alive, non-null, spare it, so it never kills the source's live tab), and orphan (source also closed, null, kill). No `'close'` snapshot needed.
- **CONTEXT**: Electron destroys a window's `webContents` by the time the `'closed'` event fires (confirmed by Codex web-search of Electron 40 docs). Any close-time logic that needs to read the closing window's own `webContents` must run in `'close'` (still alive), NOT `'closed'`. But `win.destroy()` skips `'close'`, so logic that MUST run on every teardown (including destroy) belongs in `'closed'` and must not depend on the closing window's live webContents. Also: "owns" a cross-window PTY means `entry.webContents.id`, set on both `createTerminal` and `reassignTerminal` (claim). Registration-based ownership (a tear-off window is registered before it has CLAIMED) is wrong: an in-flight/unclaimed tear-off does not yet own the PTY, so keying `getTearOffTabIdsForProject` exclusion on it let the primary skip killing an unclaimed torn tab and orphan it.
- **DETECTION**: `grep -n "on('closed'" electron/window-manager.js` then check any `webContents` read inside a `'closed'` handler (it reads a destroyed object). For PTY ownership: `grep -n "getTerminalWebContentsId\|reassignTerminal" electron/*.js`.

### [Architecture] - 2026-09-03
- **MISTAKE**: v1.0.65 (`beb6191`) made `activeClaudeAccountId` a real pointer
  that sets `CLAUDE_CONFIG_DIR` per terminal, without noticing that Claude Code
  scopes session transcripts to the config dir. Users who had clicked the old
  cosmetic Switch button had a stale pointer that went LIVE on update, orphaning
  all session history. `claude --resume <id>` returned "No conversation found"
  for every session, while `electron/data-utils.js:7` (`CLAUDE_DIR` hardcoded to
  `~/.claude`) kept listing those same sessions in the Sessions tab and feeding
  them to auto-resume.
- **FIX**: Treat an account profile as a login boundary only. Symlink the shared
  setup from each profile into `~/.claude` (`electron/account-profile-share.js`),
  keeping only `.claude.json` per-profile. Call it at app start, at
  `accounts:initProfileDir`, at `accounts:activateClaude`, and critically at the
  terminal spawn choke point in `terminal:create` where `accountEnv` is built,
  which is the ONLY place that decides `CLAUDE_CONFIG_DIR`.
- **CONTEXT**: Whenever a feature changes which DIRECTORY a child process reads
  its state from, audit every other module that reads the same state by a
  hardcoded path. A split between "what the UI lists" and "what the CLI can
  open" presents to the user as data loss even though nothing was lost.
- **DETECTION**: `grep -rn "CLAUDE_CONFIG_DIR" electron/` and compare against
  `grep -n "CLAUDE_DIR\|PROJECTS_DIR" electron/data-utils.js`. If a spawn sets
  the config dir but a reader hardcodes `~/.claude`, they will disagree.

### [Process] - 2026-09-03
- **MISTAKE**: Wrote a filesystem migration whose guards used `path.resolve()`
  and assumed two different path strings meant two different directories. A
  profile dir that was a symlink into `~/.claude` would have had the real
  `projects` dir renamed aside and replaced by a self-referential symlink,
  making 3.9GB of transcripts unreachable with ELOOP.
- **FIX**: Guard every destructive fs operation with `fs.realpathSync` on both
  sides and bail when they resolve to the same inode. Pre-scan for collisions
  (`countCollisions`) so a directory migration is all-or-nothing rather than
  partially draining and leaving a split tree.
- **CONTEXT**: Applies to any code that moves, links, or deletes under a
  user-supplied or config-supplied path. Five Codex rounds were needed here and
  each one found a real High; the first three rounds all missed the ones the
  next round caught.
- **DETECTION**: `grep -n "renameSync\|symlinkSync\|rmdirSync\|rmSync" electron/*.js`
  then confirm each call site resolved its paths with `realpathSync` first.

### [Process] - 2026-09-03
- **MISTAKE**: Deleted a live session's transcript. After creating a test fork
  with `claude --resume <id> --fork-session`, I identified "the fork" as
  `ls -t *.jsonl | head -1` and deleted it. `ls -t` sorts by mtime, and the
  CURRENTLY RUNNING session is always the most recently written file, so the
  newest entry was the live session, not the fork. About 960KB of that
  session's on-disk history was destroyed. Not recoverable: Claude Code appends
  by path (it recreated an empty file immediately), no process held the deleted
  inode, there is no Time Machine destination, and the only APFS local
  snapshots are `com.apple.os.update-*`.
- **FIX**: Never identify a file to delete by recency. Identify it by CONTENT.
  For a fork, grep for the unique marker string the test prompt asked the model
  to emit, and explicitly exclude the source session id:
  `grep -l "MY_TEST_MARKER" *.jsonl` then skip the original. Also check
  `$CLAUDE_CODE_SESSION_ID` before deleting anything under `~/.claude/projects`,
  since that is the session doing the deleting.
- **CONTEXT**: Applies to any cleanup of generated artifacts while the
  generator is still running. The live process is always the freshest file.
- **DETECTION**: `grep -n "ls -t\|sort -rn\|head -1" ` in any script that
  then calls `rm`. Deleting whatever sorted first is the anti-pattern.

### [Build] - 2026-09-14
- **MISTAKE**: Added `asarUnpack:` to electron-builder.yml by string-replacing
  on the first two entries of `files:` and appending after them. YAML has no
  list terminator, so the remaining `files:` entries (`electron/**/*`,
  `node_modules/node-pty/**/*`, `package.json`) became members of `asarUnpack`
  and the package lost its entry point. The `--dir` build failed, and I did not
  notice because `npx electron-builder ... | tail -25` reports tail's exit code.
- **FIX**: Insert new top-level keys by anchoring on the NEXT top-level key
  (`\npublish:\n`), then parse the file (`yaml.safe_load`) and assert the lists
  you did not mean to touch. Never pipe a build into `tail` without
  `set -o pipefail` or writing to a log and echoing `$?` separately.
- **CONTEXT**: Any YAML/TOML config with lists; any background build whose
  success is judged by a truncated tail.
- **DETECTION**: `python3 -c "import yaml;d=yaml.safe_load(open('electron-builder.yml'));print(d['files'],d.get('asarUnpack'))"` and `grep -n "| tail" ` on build invocations.

### [Git] - 2026-09-14
- **MISTAKE**: Ran `git add -A` while a background packaged build was writing
  into `dist-shiptest/` in the working tree, staging a 168MB Electron
  Framework binary. Codex flagged it as a P1 before the push would have been
  rejected by GitHub's 100MB limit.
- **FIX**: Build outputs used for ship-tests live in a gitignored dir
  (`dist-shiptest` now is). Stage explicit paths, or run `git add -A` only
  when no build is in flight, and read `git diff --cached --name-only` before
  committing.
- **CONTEXT**: Any repo where ship-tests produce artifacts inside the tree.
- **DETECTION**: `git diff --cached --name-only | grep -E "^dist|\.app/"`

### [Architecture] - 2026-09-14
- **MISTAKE**: Wrapped `ipcMain.on` by registering a fresh closure and keeping
  a `WeakMap<originalFn, wrapper>` so `off()` could translate. That breaks
  EventEmitter's contract three ways: the same fn on two channels shares one
  map slot, a duplicate registration overwrites the slot so the older one can
  never be removed, and a pending `once(fn)` cannot be cancelled by `fn`
  (the map holds Node's internal once-wrapper, not `fn`).
- **FIX**: Do what EventEmitter does. Give the wrapper `.listener = fn`, and
  implement removal as a per-channel scan of `rawListeners(channel)` from
  newest to oldest matching `w === x || w.listener === x ||
  w.listener?.listener === x`. Test with the REAL `node:events` EventEmitter:
  on/off, on twice/off twice, once+emit x3, once+off+emit, `this` binding.
- **CONTEXT**: Any monkeypatch of an EventEmitter's `on`. Electron's ipcMain
  is one.
- **DETECTION**: `grep -n "WeakMap" electron/*.js` near any `.on =` override.

### [Architecture] - 2026-09-14
- **MISTAKE**: An event-loop drift watchdog treated a Mac going to sleep as a
  stall: an 8h nap logged "blocked ~28800s" AND consumed the 30s report
  budget, so a real 3s stall right after wake went unrecorded. A 10-minute
  plausibility cap did not fix the short-nap case, because powerMonitor's
  'resume' is delivered asynchronously and the first tick after wake can run
  before it.
- **FIX**: Set a `suspended` flag on 'suspend' (which always precedes the
  sleep), treat any tick while suspended, or any gap over the cap, as a clock
  jump: log it under the watchdog's own kind, reset the baseline, and never
  touch the report budget. Clear the flag on 'resume'.
- **CONTEXT**: Any timer-drift heuristic on a laptop.
- **DETECTION**: `grep -n "lastReportAt" electron/stall-watchdog.js` and
  confirm a clock-jump path returns before it is written.

### [Architecture] - 2026-09-14
- **MISTAKE**: Reasoned about merging a profile's plugins INTO the shared
  store (subset manifests, byte-identical collisions, "shared wins") without
  first checking that the shared store worked. It did not: its manifests
  pointed at a dead home directory and 15 caches were missing, so the
  "identical" files were marketplace clones and the "superset" manifest was a
  list of broken installs. The collision warning I was trying to silence was
  protecting the only account whose plugins loaded.
- **FIX**: Before designing a merge, run the consumer's own health check on
  BOTH sides (`claude plugin list` under each config dir) and read the
  literal paths in the manifests. A store that lists more is not a store that
  works. Then ask whether a documented mechanism already does the sharing
  (here `CLAUDE_CODE_PLUGIN_CACHE_DIR`) before building one.
- **CONTEXT**: Any "make X available everywhere" request over state that was
  migrated between machines or users.
- **DETECTION**: `grep -c "/Users/" ~/.claude/plugins/*.json` and compare
  against `$HOME`; `CLAUDE_CONFIG_DIR=<p> claude plugin list | grep -c failed`.

### [Architecture] - 2026-10-06
- **MISTAKE**: The mobile server's launch path was one `startMobileServer()` call with no retry and no log line. Tailscale assigns the 100.x address after login items start on a reboot, so the start answered "No Tailscale connection found", nothing tried again, and Sam's phone was dead until he opened Settings and flipped the switch (his task: "make sure the mobile server ALWAYS DEFAULTS TO ON"). The default was also `enabled: false`, so a fresh install started off.
- **FIX**: Anything that depends on a network interface or another app being up must retry on a timer until it succeeds or the user says stop, and must log the first failure. `electron/mobile-autostart.js` (createAutoStart: 5s for two minutes, then 30s, unref'd timer; createStartGate: one shared in-flight start, stop bumps a lifecycle so a start still awaiting MagicDNS discards itself). Default on. The Settings switch binds to the preference (`status.enabled`), never to `running`, or the user cannot turn off something that is retrying.
- **CONTEXT**: Codex found three pre-existing races the retry made likely: a stop during the DNS await could not cancel the start, Settings and the retry could build two servers on one port (the second listen rejected and a leaked heartbeat then read `wss.clients` on null), and `ws` re-emits the HTTP server's 'error' on the WebSocketServer where an unhandled 'error' throws out of emit before our own listener runs, so a busy port 8420 was an uncaught exception rather than a failed start.
- **DETECTION**: `grep -n "once('error'" electron/mobile-server.js` must be paired with a `wss.on('error'` listener; any `await` inside a start function must be followed by a `stillCurrent()` check before resources are created.

### [Deployment] - 2026-10-06
- **MISTAKE**: `./release.sh patch` bumped and pushed 1.0.77, then died inside electron-builder: notarytool HTTP 403 "A required agreement is missing or has expired". Apple had a new Developer Program License Agreement waiting for the account holder; nothing in the preflight checks for it, so the version bump landed on main with no release behind it.
- **FIX**: Only the account holder can fix it: sign in at developer.apple.com (and App Store Connect) as sahil.nihal09@gmail.com, accept the pending agreement, then re-run `./release.sh patch` (a fresh bump; the unreleased bump commit is harmless, its tag was never pushed). Before a release, `xcrun notarytool history --apple-id "$APPLE_ID" --team-id Z349CC556Z --password "$APPLE_APP_SPECIFIC_PASSWORD" | head -3` is a cheap probe: it fails with the same 403 when an agreement is pending.
- **CONTEXT**: v1.0.77 (mobile server auto-start). Users stayed on 1.0.76; the auto-updater saw nothing because no release was published.
- **DETECTION**: `grep -n "agreement" dist-electron/builder-debug.yml` after a failed build; `gh release view v<version>` says "release not found".


### [Architecture] - 2026-10-11
- **MISTAKE**: Added a startup "upgrade in place" that re-runs the managed Claude hook installer (`enableClaudeHooks` in `electron/main.js`) on launch. The installer's `stripStatusHooks` dropped any hook GROUP that contained a Dobius command, so a user command living in the same group (hand-merged, or added by another tool) would have been deleted from `~/.claude/settings.json` automatically, with no click. Codex rated it Critical.
- **FIX**: Strip at the COMMAND level: keep the group, filter out only commands carrying a Dobius marker, drop the group only if it is left empty. Anything that edits a shared config file must remove exactly what it owns.
- **CONTEXT**: A destructive path that was tolerable behind an explicit Settings click becomes dangerous the moment it runs automatically. Re-audit every helper an auto-run path calls.
- **DETECTION**: `grep -n "groups.filter\|isStatusGroup" electron/main.js`; any filter that removes a whole group because one member matches is the anti-pattern.

### UI/UX: 2026-10-20
- **MISTAKE**: The History hover card's rAF "follow the row" loop called `setHoverAnchor(rect)` in the same frame that a scroll handler had already called `setHoverAnchor(null)`. React had not committed the close and the effect cleanup had not cancelled the rAF yet, so the plain set reopened the card at the new position and it stayed stuck open (`src/components/Project/ConversationCard.jsx`). Found only by the ship-test, not by review.
- **FIX**: A background loop that only UPDATES an open overlay must use a functional update that keeps a closed state closed: `setHoverAnchor((prev) => (prev ? r : prev))`.
- **CONTEXT**: Any rAF/interval/observer that writes state an event handler can also clear. Effect cleanup runs after commit, so for one frame both writers are live.
- **DETECTION**: `grep -n "requestAnimationFrame" -A8 src/components`; a non-functional set inside a rAF loop next to a close path is the pattern.

### Security: 2026-10-20
- **MISTAKE**: `encodePathLikeClaude('..')` returned `'..'`, so every `path.join(PROJECTS_DIR, enc, id + '.jsonl')` with a renderer-supplied projectPath could escape to `~/.claude` (deleteSession, loadTranscript, lastAssistantMessage, context, hover). All three Codex lenses flagged it on the new hover IPC; it predated that IPC.
- **FIX**: `safeProjectSegment` in both encoders and in resolveTranscriptPath's stripped form: a dots-only segment gets a `-` prefix and can never name a real dir.
- **CONTEXT**: Validating the sessionId regex is not containment. The projectPath half of the join needs it too.
- **DETECTION**: `grep -n "path.join(PROJECTS_DIR, enc" electron/data-service.js`; each enc must come from an encoder that calls safeProjectSegment.

### Git: 2026-10-20
- **MISTAKE**: Used `git stash push <file>` then `git stash pop` to test old code. Pop restored the file's working-tree changes but not its STAGED state, so the index silently reverted to HEAD. A later `git show :<file>` "round-1 version" was really HEAD, and a regression test looked like it failed for the wrong reason.
- **FIX**: To run a test against an older version, copy the file aside (`cp f /scratch/f.cur`), write the old version in, run, copy back. Or `git stash pop --index`. Then check `git diff HEAD --stat`, not `git diff --stat`.
- **CONTEXT**: Matters whenever you prove a new test catches the old bug.
- **DETECTION**: `git diff HEAD --stat` after any stash dance; compare against what you expect changed.

### Testing: 2026-10-21
- **MISTAKE**: Harness teardown sent SIGTERM to the dev Electron on port 9224 and assumed it died. Two dev Electrons ignored it and kept running, so the next harness could not bind 9224 and the probe silently drove the OLD instance (its userData dir already deleted, its in-memory config still live), which looked like a new bug.
- **FIX**: After teardown, verify with `pgrep -fl "dobius-plus/node_modules/electron/dist"` (must print nothing) and `kill -9` those PIDs if needed. The pattern only matches the dev Electron in node_modules, never /Applications/Dobius+.app.
- **CONTEXT**: Any harness run. A probe that "fails" on state it did not create is talking to a stale instance.
- **DETECTION**: `pgrep -fl "dobius-plus/node_modules/electron/dist"`

### UI/UX: 2026-10-21
- **MISTAKE**: Every folder picker used `properties: ['openDirectory']` with no parent window. macOS then shows no New Folder button, so on a fresh Mac (only Desktop/Documents/Downloads) "New Project" had nothing sensible to pick; and the projects folder (settings.projectScanDir) was settable only from Settings inside a project window, which a fresh Mac cannot reach.
- **FIX**: `pickFolder(event, opts)` in electron/main.js: sheet on the sender window, `openDirectory` + `createDirectory`. The launcher has its own projects-folder button (IPC window:pickProjectsFolder) and an empty state offering both actions.
- **CONTEXT**: Test first-run flows with an empty HOME: `HOME=<scratch>/home DOBIUS_USERDATA_DIR=... npx electron --inspect=9239 .` and stub `dialog.showOpenDialog` over the main inspector (Runtime.evaluate with includeCommandLineAPI for `require`) so no native dialog steals Sam's focus.
- **DETECTION**: `grep -n "showOpenDialog" electron/*.js` (all should go through pickFolder)

### Git: 2026-10-26
- **MISTAKE**: Ran a ship-test probe with no arguments (`node probe.mjs`), so its `${OUT}/x.png` became `undefined/x.png` inside the repo; `git add -A` in the next commit shipped it (4535cb0, pushed with v1.0.81).
- **FIX**: Probe scripts must exit when their output arg is missing, and before any `git add -A` run `git status --short` and read every `??` line. Prefer `git add <paths>`.
- **CONTEXT**: Any scratchpad script that writes screenshots relative to a CLI arg.
- **DETECTION**: `git ls-files undefined/ && git status --short | grep '^??'`

### Testing: 2026-10-26
- **MISTAKE**: Seeded harness tabs without `projectPath`, so their PTYs spawned in `~` and main's tear-off guard (`getTerminalsForProject(projectPath).includes(tabId)`) refused every tear-off. It looked like the tear-off was broken.
- **FIX**: Seed tabs as `{ id, label, labelLockedByUser: true, projectPath: repo, kind: 'terminal' }`. This is also why "seeded tabs open in ~".
- **CONTEXT**: Any harness test of tear-off, dock, or per-project terminal logic.
- **DETECTION**: `grep -n "projectPath" <seed script>`

### Testing: 2026-10-28
- **MISTAKE**: Fixing Codex's "queued raw key skips stillOk after the gap", I also added `!it.stillOk()` to the delayed Enter in `electron/chat-service.js` drainSubmits. That broke chat-service test 4, which pins the opposite rule on purpose: a paste that already went out must get its Enter even if the phone that sent it dropped, or its text sits half-typed and gets glued onto the next message.
- **FIX**: Gate the paste and raw keys on stillOk. Never gate the Enter of a paste that already went out (comment at the check says why).
- **CONTEXT**: Any change to the submit queue guards. Read the test names before adding a guard: several encode deliberate asymmetries.
- **DETECTION**: `node --import ./electron/__tests__/chat-service-register.mjs ./electron/__tests__/chat-service.test.mjs`

### Process: 2026-10-28
- **MISTAKE**: Ran three Codex lenses in parallel with no fallback plan. The only Codex login on this Mac (`~/.codex/auth.json`, promax) hit its usage limit mid-run; two lenses died with "You've hit your usage limit" and the output files still looked like normal runs until the tail was read.
- **FIX**: Read each lens output's TAIL for `ERROR: You've hit your usage limit` before treating a lens as clean. When Codex is out, run the unfinished lenses with independent Claude reviewers (same brief file) and record in the commit that Codex still owes the pass before release.
- **CONTEXT**: Every Codex bugbot round. `~/.codex-profiles` does not exist here, so there is no second login to switch to.
- **DETECTION**: `grep -l "usage limit" <scratchpad>/codex-chat/*.out`

### Testing: 2026-10-28
- **MISTAKE**: Added a test to `electron/__tests__/selector-parser.test.mjs` that imported `selectorFingerprint` from `../chat-service.js`. It passed when run with `--import ./electron/__tests__/register.mjs`, but `npm test` runs that suite BARE (`test:selector`), and chat-service pulls in terminal-manager -> config-manager -> `electron`, so the whole gate failed with "does not provide an export named 'app'".
- **FIX**: Keep pure helpers in the pure module (`selectorFingerprint` now lives in selector-parser.js, re-exported by chat-service). Always confirm with `npm test`, not just the single suite with a stub loader.
- **CONTEXT**: Which suites get the electron stub is decided per script in package.json, not by the test file.
- **DETECTION**: `grep -n "test:selector\|test:chat" package.json` and check the imports of a bare-run suite for anything that reaches `electron`.

### UI/UX: 2026-10-28
- **MISTAKE**: The phone selector card kept its answer token in a ref (`selTokenRef`) that the WS handler overwrote the moment a new prompt arrived, while React had not yet rendered the new card. A tap on the still-visible card A was sent with prompt B's valid token and would have approved a command the user never saw (Codex round 9, Critical, three lenses).
- **FIX**: Keep the token ON the state object that renders the card (`selector.token`) and have each button pass the card it was rendered with (`chooseOption(selector, n)`). A result updates the token only if the card on screen is still the one tapped.
- **CONTEXT**: Any value that authorizes an action on what is DISPLAYED must travel with the render, never in a ref written ahead of it. Desktop ChatPane already did this; the phone port did not.
- **DETECTION**: `grep -n "Ref.current = .*token\|TokenRef" mobile/*.jsx src/components/**/*.jsx`

### Process: 2026-10-28
- **MISTAKE**: Waited for this session's Codex lenses with `until [ $(pgrep -f "codex exec ...") -eq 0 ]`. Other Claude sessions on the machine run `codex exec` too, so the loop never ended after this session's four lenses had finished.
- **FIX**: Have each lens write a done marker (`...; echo done > rN-lX.done`) and wait on those files.
- **CONTEXT**: Every parallel Codex run on this Mac; several projects' sessions run Codex at once.
- **DETECTION**: `grep -rn "pgrep -f \"codex exec" <scratchpad>`

### Architecture: 2026-10-28
- **MISTAKE**: To keep a 64KB replay tail from starting inside an escape sequence, `activityForTab` (electron/chat-service.js) first skipped FORWARD to the next ESC. That ESC was the `\x1b[0m` AFTER the spinner text, so the spinner itself was dropped. The first version of the test also put the cut in the filler, not in the escape, so it passed against the broken code.
- **FIX**: Back the cut up to the ESC that starts the sequence (`raw.lastIndexOf('\x1b', start)` within 512 chars). Assert the test geometry itself (`raw.slice(-65536).slice(0,3) === '31m'`) before asserting the behaviour, then sabotage the guard to confirm the test fails without it.
- **CONTEXT**: Any "start at a safe boundary" fix on a byte tail. Skipping forward discards real content; backing up only replays a little more.
- **DETECTION**: `grep -n "indexOf('\\\\x1b')" electron/*.js`

### Git: 2026-10-28
- **MISTAKE**: Ran `git stash -q && npx eslint ...; git stash pop` to compare lint against HEAD while new files were marked intent-to-add (`git add -N`). `git stash` FAILED on the intent-to-add entries ("not uptodate. Cannot merge"), so it created nothing, and the unconditional `git stash pop` then tried to pop an OLD, unrelated stash (`pre-release-untracked-ios`). It refused only because those untracked iOS files already existed.
- **FIX**: Never stash to get a baseline. Lint or test the HEAD version directly: `git show HEAD:<file> | npx eslint --stdin --stdin-filename <file>`. If a stash is ever unavoidable, chain the pop on the stash's success and check `git stash list` first.
- **CONTEXT**: The repo carries old stashes, so a pop after a failed push silently targets someone else's work. `git add -N` (used to put new files in `git diff` for Codex) is what makes stash fail.
- **DETECTION**: `git stash list` before and after; grep scripts for `git stash.*;.*git stash pop`

### Security: 2026-10-28
- **MISTAKE**: Built the error reporter's privacy layer (`electron/error-reporter.js` scrub) as a blocklist over free-text error messages: pair the quotes, strip paths, match secret shapes. Codex Bugbot broke it in every one of 18 rounds (nested V8 JSON quotes, escapes, apostrophes in names, truncation, a secret pass swallowing a quote, a cookie header erased by the quote span, home paths eating `: password=`), and each fix created the next hole.
- **FIX**: For free text, prefer rules that are safe BY CONSTRUCTION over parsers: one span from the first quote character to the last (to the end if odd or truncated) instead of pairing; replace a credential's content but KEEP its quote characters so later passes see the same boundaries; set aside "safe" tokens only when nothing else could be their edge. Order passes so no pass can destroy context another needs (credentials before quotes; paths last). Decide the residual policy up front (what is accepted, where the data goes) and state it in the code, or the review loop never converges.
- **CONTEXT**: Anything that uploads logs leaves the machine. Here it goes to a private org repo via the user's own gh login, which is why file names and single code words are accepted residuals.
- **DETECTION**: `grep -n "redactQuotes\|ACCEPTED" electron/error-reporter.js`

### Architecture - 2026-10-29
- **MISTAKE**: The phone question card re-joined Claude's wrapped rows by guessing from the WORDS at each break (`/` in a word, a dot before an extension, a trailing dot then lowercase, all-caps extensions...). Codex broke it nine rounds running (`Quarterly Rep`+`ort.pdf`, `Report.`+`PDF`, `backup.`+`SQLITE3`, then `echo cleanup`+`rm -rf build` joined into one command, hiding a delete). A hand-written wide-character table and a frame-rule check against nearby rows lost the same way (U+2329, CJK, U+1160, LRM on a space).
- **FIX**: Decide by WIDTH, measured by the terminal emulator itself. Claude's TUI only breaks a row at a space when the next word would not fit, so a row is a wrap only if it ends within 10 columns of the frame edge AND its successor's first word could not have fit; everything else keeps its break. `electron/screen-render.js` reports each row's true end column (`ends`) and first-word width (`firstWords`) from the cells; a cell is blank by its BASE character. The frame's rule must be as wide as the whole screen's widest row. Separators (blank, rule, glyph-only rows) are hard breaks, never paragraph splits (a split hid prompt rows: security review).
- **CONTEXT**: Any time a display re-derives structure the source already knows (widths, wraps), ask the source (the emulator) instead of re-guessing from text. A heuristic that needs a new clause every review round is the wrong model, not an incomplete one.
- **DETECTION**: `grep -n "rowWidth(" electron/selector-parser.js` (production paths must go through colOf/firstWordOf; rowWidth is the plain-array fallback only)

### Security - 2026-10-29
- **MISTAKE**: The strict Host rule for `/pair` lived in an `expApp.use` middleware keyed on `req.path === '/pair'` (`electron/mobile-server.js`). Express routing is case-insensitive and ignores a trailing slash by default, so `POST /PAIR` or `/pair/` reached the pair handler with the loose check (caught by the automated security review, not by Codex or me).
- **FIX**: Put a route-specific guard INSIDE the matched handler (`expApp.post('/pair', ...)` first line), never in a middleware that string-compares `req.path`.
- **CONTEXT**: Any per-route policy (auth, Host strictness, rate limit) applied by path comparison in middleware has the same bypass.
- **DETECTION**: `grep -n "req.path ===" electron/*.js`

### Process - 2026-10-29
- **MISTAKE**: A probe loop `for path in /pair /PAIR; do curl ...` in zsh overwrote `PATH` (zsh ties the lowercase `path` array to it), so curl, rm and the harness teardown all failed with "command not found".
- **FIX**: Never name a zsh variable `path` (also avoid `cdpath`, `fpath`, `manpath`). Use `u` or `route`.
- **CONTEXT**: Bash tool commands run under zsh here.
- **DETECTION**: `grep -nE "for path in|\bpath=" scratchpad/**/*.sh`

### Architecture - 2026-10-30
- **MISTAKE**: Assumed Claude Code's prompt in a Dobius tab is always the same kind of screen. It is not: with `"tui": "fullscreen"` (Sam's settings, or the `tengu_pewter_brook` rollout when unset) Claude runs in the ALTERNATE buffer with mouse tracking on and handles click, drag-select, Backspace-over-selection and copy itself; the default renderer draws in the NORMAL buffer with no mouse support at all, which is what Brett sees. A probe that runs plain `claude` on Sam's Mac tests the wrong renderer.
- **FIX**: Probe both with `claude --settings '{"tui":"default"}'` and `'{"tui":"fullscreen"}'`. Anything that edits Claude's prompt from Dobius (src/lib/prompt-edit-term.js) stands down unless `buffer.active.type === 'normal'` and `term.modes.mouseTrackingMode === 'none'`.
- **CONTEXT**: Any terminal-side feature that reads or drives Claude's TUI.
- **DETECTION**: `grep -n "mouseTrackingMode" src/lib/*.js src/hooks/*.js`

### Architecture - 2026-10-30
- **MISTAKE**: The prompt-box reader treated only `''` and `' '` as blank, so it never recognised Claude's prompt row: Claude draws `❯` followed by U+00A0 (no-break space), not a space. Every gesture silently did nothing in the first live run while all unit tests passed.
- **FIX**: Blank = `''`, `' '` or `' '` (src/lib/prompt-edit.js), with a test pinned to the real bytes. Dump the real cells (`getChars()` code points per cell) before writing a screen parser's fixtures.
- **CONTEXT**: Also: xterm 6 (unicode v6 widths) draws an emoji one cell wide where Claude counts two, so a prompt containing emoji is already drawn out of step with Claude's caret. The prompt editor refuses such prompts.
- **DETECTION**: `grep -n "u00a0" src/lib/prompt-edit.js`

### Testing - 2026-10-30
- **MISTAKE**: Edited src/hooks/useTerminal.js while a harness tab ran a real `claude`; Vite HMR remounted TerminalPane, which kills the tab's PTY and the claude in it, and the next probe drove a bare shell.
- **FIX**: After any edit under src/hooks or src/lib that TerminalPane imports, reload the harness page and start claude again before probing (`p10-reload.mjs` pattern: reload, then type the claude command).
- **CONTEXT**: Every harness ship-test of terminal behaviour.
- **DETECTION**: `pgrep -fl 'claude --settings'` returns nothing after an HMR update.

### Process - 2026-10-30
- **MISTAKE**: Harness teardown killed the CDP listener PID read once, then removed the userData and released the shared harness lock. A second Electron main from the same `npm run electron:dev` (concurrently parent still alive) was still listening on the CDP port, and another agent's Vite took 5173 seconds later while it was up.
- **FIX**: Kill the `concurrently` parent of YOUR worktree too (`ps aux | grep "[<worktree-name>]/node_modules/.bin/concurrently"`), then re-run `lsof -nP -iTCP:<cdp> -sTCP:LISTEN` AND confirm zero processes from your worktree path BEFORE `rm -rf <ud>` and releasing the lock.
- **CONTEXT**: Shared-lock harness runs with several agents on one machine (Brett batch, 1.0.88).
- **DETECTION**: `ps aux | grep "[d]obius-plus-<branch>" | grep -v codex`

### Security - 2026-10-30
- **MISTAKE**: A free-form `DOBIUS_CLAUDE_HOME=<path>` for redirecting an isolated instance's settings.json writes was aliased back onto the real `~/.claude` in three Codex rounds (symlink, different case on a case-insensitive volume, `..` through a symlink, a dangling link).
- **FIX**: Make it a switch (`DOBIUS_CLAUDE_HOME=1`) that places the throwaway home at `<DOBIUS_USERDATA_DIR>/claude-home`, the one place that cannot be the real home, and re-check by dev+inode before each write.
- **CONTEXT**: Any harness redirect of a write away from a shared real file. Do not accept a path when a fixed location inside the harness's own scratch works.
- **DETECTION**: `grep -n "DOBIUS_CLAUDE_HOME" electron/main.js`

- **MISTAKE**: In /openTab's `tabAlive` (electron/bridge-open-main.js) I wrote `!(getWindowEntryByWcId(id)?.closing ?? true)` to mean "a window exists and is not closing". A window entry whose `closing` is simply unset gives `undefined ?? true` = true, so every live tab read as dead and the harness dropped from 36/36 to 16/36. Three Codex lenses had just answered "No bugs found." on that exact line; only the ship-test caught it.
- **FIX**: Spell the two conditions out: `const win = getWindowEntryByWcId(...); return !!win && !win.closing`. `?? default` on an optional-chained boolean conflates "no object" with "property unset".
- **CONTEXT**: Any guard that combines "exists" and "flag not set" on a value whose flag is only ever set to true (window-manager sets `closing = true`, never false). Re-run the harness after every guard change, even one Codex cleared.
- **DETECTION**: `grep -n "?\.[a-zA-Z]* ?? true" electron/*.js src -r`

### Architecture - 2026-10-30 (2.0.0 integration)
- **MISTAKE**: Five features built on separate branches each read Claude's screen and the tab's input their own way, and only met on release/2.0.0. /openTab found Claude's input box as the LOWEST rule/❯/rule match, so a chained statusLine drawing a box under the prompt (possible once the model line kept the user's status output) and a numbered card ("1. Review README") both fooled it; and it counted keys only at terminal:write, while prompt editing holds a person's input in its own queue behind an image paste.
- **FIX**: The input box is the one holding the terminal CURSOR right of the ❯ (screen-render reports `modes.cursor`; prompt-edit's promptFrame already worked this way). Input a renderer holds back is reported to main the moment it is accepted (`terminal:inputHeld`), not when it drains.
- **CONTEXT**: Any new reader of Claude's screen or of a tab's input. A selector ALSO parks the cursor on its ❯ row, at column 0 or 1, so the caret test needs the column too, not just the row.
- **DETECTION**: `grep -rn "promptBoxText\|promptFrame\|terminal:inputHeld" electron src --include=*.js`

### Architecture - 2026-10-30 (2.0.0 follow-ups, left as is)
- **MISTAKE**: Not a mistake yet, deliberately deferred: two window-readiness signals (window:tabsReady for docks and /openTab, store tabsReady/markTabsReady for New Tab requests) and several window-focus helpers (bringToFront in bridge-open-main.js, focus paths in window-manager.js and main.js) do overlapping jobs. Selector-parser.js, prompt-edit.js and bridge-open-tab.js each define their own prompt/rule constants.
- **FIX**: Follow-up after 2.0.0: one readiness signal per window, one bring-to-front helper, and one module for Claude's prompt/rule shapes. Only what the integration fixes needed was shared (the caret rule, the bridge-opened first tab).
- **CONTEXT**: Integration review of release/2.0.0; judged too risky to unify this late.
- **DETECTION**: `grep -rn "tabsReady\|bringToFront\|RULE_RE\|PROMPT_ROW_RE" electron src`
### API - 2026-10-30
- **MISTAKE**: `electron/mobile-server.js` handled `authorizeTab` / `input` / `submitPrompt` with a bare `break` on any bad request (unknown tab id, unauthorized, oversized). The orchestrator client could not tell delivered from dropped and printed SENT for an afternoon of relays to short ids that never arrived.
- **FIX**: every write request is answered (`electron/mobile-tab-ops.js`): `ack` after the PTY write, `opError` with a code otherwise, and `uncertain: true` when the text may have landed anyway. Refusals use type `opError`, never `error`: the phone's Board alerts on every `error` frame. Docs: `docs/mobile-ws-protocol.md`.
- **CONTEXT**: Five Codex rounds were almost all about classifying outcomes as sent / not sent / unknown. Anything after the paste that is not a proven erase is unknown; a cancel must be written before its counters move; a replaced PTY's counters prove nothing. Never put an `await` between a queue's drain loop ending and its cleanup: a caller resumed in that microtask queues onto a queue that is then deleted.
- **DETECTION**: `grep -n "break; *//\|) break;" electron/mobile-server.js` for silent drops in new WS handlers; `npm run test:tabops`.

### Architecture - 2026-10-30 (2.0.0 accepted residual: holds are for /openTab only)
- **MISTAKE**: Starting from one real bug (the bridge could not see input prompt editing holds), I extended hold state to order Chat and command-bar sends too. Seventeen Codex rounds followed, each fix adding machinery (a held wait in chat-service, prompt-only pastes, drop generations, send ids, end and cut marks, tombstones) that the next round broke. chat-service.js went from 267 to 563 lines, and every Chat send goes through it. Round counts going up with machinery going up is the signal to stop, not to fix the next finding.
- **FIX**: Cut back (coordinator decision; the long version is kept on `release/2.0.0-heavy`). prompt-edit-term reports holds per tab and window; `/openTab` is the ONLY consumer and treats a held tab as someone typing. Chat keeps chat-service's own serialized queue, and the command bar writes directly.
- **CONTEXT**: Accepted residual: while prompt editing holds input (an image still saving, an edit running, normally well under a second), a Chat or command-bar send can land ahead of it. Worst case the text order in the prompt is swapped, or a pending image path lands after the message was sent. `/openTab` can never press Enter over held input. Do not build ordering for this. When a review loop stops converging, weigh the bug against the code it takes before fixing the next finding.
- **DETECTION**: `grep -rn "terminal:inputHeld\|heldInput" electron src` should show only bridge-open-main.js, preload.js and useTerminal.js; `wc -l electron/chat-service.js` should stay near 340.

### Architecture - 2026-10-30 (2.0.0: a bare claude's own record)
- **MISTAKE**: Tab-to-session linking guessed from process start time against transcript birth for years (`resolveFreshSessionId`), and declined whenever two unlinked bare claudes shared a project. New Tab now auto-starts Claude, so that is the normal case: one idle tab stopped every other tab in the project from linking, so History had no tab name, Chat stayed stuck and auto-resume could not restore it. The exact answer was on disk the whole time: `<configDir>/sessions/<pid>.json`, already read for the Waiting status.
- **FIX**: `presenceSessionId` (claude-presence.js) is consulted first in `resolveFreshSessionsForTabs`. Pid and start time must match, the id must be a UUID, and the transcript must exist in the project. A tab with a valid record is settled there, link or no link: it is no rival for timing and never falls to it. Links made this way are tagged `presence` and pass auto-resume's gate. Timing remains only for Claude versions without the file. Verified on 2.1.314 with a throwaway config dir, a dummy key and a real `claude`: the record's sessionId changes on `/clear`, so the `sessionMovedPast` workaround applies only to timing matches.
- **CONTEXT**: `claude --resume A` followed by `/clear` still reports A: argv wins for those tabs and the record is not consulted there. Not changed. Any new heuristic about Claude's state: look in that record first.
- **DETECTION**: `grep -n "presenceSessionId\|provenTabs" electron/*.js`; `npm run test:presence`.

### Architecture - 2026-10-30 (2.0.0: /openTab read its own echo as a dialog)
- **MISTAKE**: `promptBoxText` refused any screen with "Do you want to" above the input box. Claude echoes a submitted card above its box, so the card "Do you want to schedule a call tomorrow?" sent fine and was reported `submitted:false`, still in the prompt.
- **FIX**: With the caret in the box, rows above it are transcript and are not checked. A real dialog replaces the input box, so its caret is never in one. With no cursor position the old check stands. Below the box the footer and selector checks stand.
- **CONTEXT**: Text matching on anything above the prompt is matching the user's own words.
- **DETECTION**: `grep -n "dialogOnScreen" electron/bridge-open-tab.js`

### Performance - 2026-10-31 (2.0.0: idle CPU from the Tabs sidebar)
- **MISTAKE**: `data:getAllProjectTabs` polls every 5s per window and called `loadAllSessions`, which parsed the tail of every transcript on every call: 8s of wall clock and 9s of CPU with 10,300 files, about 130% of a core at idle.
- **FIX**: `transcriptCache` in data-service.js keeps what a tail told it, per file, while size and mtime hold. Clock, settings and caller choices (status, age, project names, hidden paths, excludeAutomated) stay outside it. `getAllProjectTabs` shares one session load in flight and for 3s; its rows are built per caller. Runs 1 and 2 went from 7.5s to under 0.2s, and rss fell.
- **CONTEXT**: The cache walks every file on every scan, so a least-recently-used cap would miss on every scan: past the cap it stops adding. Only a full scan may evict, since a scoped scan sees one project. parseJsonl answers [] on ANY error, so a tail that parsed to nothing is never cached. Strings in it must be detached (`detached()`): a slice keeps its parent alive for the life of the cache.
- **DETECTION**: `npm run test:sessioncache`; `grep -n "transcriptCache\|sharedAllSessions" electron/data-service.js`

### Testing - 2026-10-31 (a stand-in that agrees with you proves nothing)
- **MISTAKE**: My stand-in claude wrote `procStart` from local `ps`, so the ship-test passed while every real record was rejected on this Mac: Claude writes that field under TZ=UTC with no zone. The sidebar's Waiting status had the same bug from the day it shipped and never showed outside UTC. The same harness also inherited `CLAUDE_CONFIG_DIR` from the session that launched it, so one run wrote a stand-in record into a real profile's sessions dir (removed when the stand-in stopped; nothing else landed there). Codex caught the zone by reading the binary, not by reading the diff.
- **FIX**: Parse `procStart` as UTC. Before trusting a fixture or stand-in for a third-party file format, compare it with a REAL file on this machine: `scratchpad/.../real-check.mjs` read 22 live records and accepted all 22. A harness with a throwaway HOME must also `unset CLAUDE_CONFIG_DIR CODEX_HOME`.
- **CONTEXT**: Any stand-in that writes a format the real program owns. Any harness launched from inside a Claude session.
- **DETECTION**: `grep -n "procStart" electron/claude-presence.js`; `env | grep -E "CLAUDE_CONFIG_DIR|CODEX_HOME"` before launching a harness.

### Process - 2026-10-31 (a review loop that grows the code is the bug)
- **MISTAKE**: Two 2.0.0 branches ran away under the Codex loop. Sidebar status reached 27 rounds and 2,400 lines of process heuristics; the integration fixes reached 17 rounds and about 640 lines of hold ordering around a 50-line fix (`electron/chat-service.js` went from 267 to 563 lines). Every round was real, and every fix opened the next finding.
- **FIX**: Measure the diff, not the verdict. When findings keep coming from the previous round's fixes, stop, save the state on a backup branch, and cut back to the smallest design that keeps the real fix. Both cuts then converged in a few rounds (sidebar under 800 lines; `chat-service.js` 339). Scope the reviewer to it and cap the rounds; findings outside the scope come to a person as candidates and are not built.
- **CONTEXT**: Any Codex-until-clean loop. Rising line count and round count with narrowing scenarios means the design is wrong, not that the code needs one more fix.
- **DETECTION**: `git diff --shortstat <fix-commit> HEAD -- <core files>` at round 5, and each round after.

### Process - 2026-10-31 (parallel branches pass alone and fail together)
- **MISTAKE**: Seven features were each Codex clean on their own branch. Merged, three lenses independently found the bridge could press Enter over a cancel held by prompt editing, and a window opened for a card started two tools. A later pass found idle tabs blocking session links once New Tab auto-started Claude.
- **FIX**: After merging, review the WHOLE branch with lenses aimed at interactions, wiring and duplicates, then run one packaged test with every feature on at once. Merge one branch at a time with the suite between merges.
- **CONTEXT**: Any release built from parallel worktrees. Also: a package.json conflict hunk can hold a script definition beside the test chain; check every chained script is defined after resolving.
- **DETECTION**: `node -e "const s=require('./package.json').scripts;for(const c of s.test.split(' && ')){const n=c.replace('npm run ','');if(!s[n])console.log('undefined',n)}"`

### Architecture - 2026-10-30 (account headroom) [OUTDATED: auto-move was cut 2026-10-31; the code it names is gone, it survives on feat/account-headroom-automove]
- **MISTAKE**: The first auto-move design keyed a limit event on the transcript's newest record alone. `claude --resume` leaves the transcript ending in the PREVIOUS process's limit record (on the account the tab just left) until something new is written, and its screen redraws the old "You've hit your 5-hour limit" line, so every move, manual move or relaunch would have looked like a fresh limit and moved the tab again (independent design review, High).
- **FIX**: A limit counts only if it happened to the claude running now: `limit.at >= getTerminalClaudeInfo(id).startedAt` (`decideAutoMove`, electron/account-headroom.js). Claude's limit record is `type:'assistant', isApiErrorMessage:true, error:'rate_limit'` with text "You've hit your <5-hour|session|weekly|Opus|Sonnet> limit · resets ...", verified on transcripts from 2.1.251 to 2.1.293.
- **CONTEXT**: Anything that reacts to the END of a transcript after a resume, or to Claude's screen after a respawn.
- **DETECTION**: `grep -n "processStartedAt" electron/account-headroom.js`

### Process - 2026-10-30 (account headroom) [OUTDATED: auto-move and its log kind were cut 2026-10-31]
- **MISTAKE**: The auto-move audit lines went through `logLine` as an ordinary kind, and a renderer warning storm in the harness (3000+ duplicate-key warnings from the Settings font picker) used up the per-minute budget, so two of three audit lines never reached error.log. Only the ship-test showed it.
- **FIX**: An audit trail that must survive is a priority kind (`accounts.auto-move` in error-log.js PRIORITY_RE) and a non-fault for the reporter (error-reporter.js SKIP_KIND), with both pinned by tests.
- **CONTEXT**: Any new log kind whose loss would hide an automatic action from the person.
- **DETECTION**: `grep -n "PRIORITY_RE\|SKIP_KIND" electron/error-log.js electron/error-reporter.js`

### Testing - 2026-10-30 (account headroom)
- **MISTAKE**: Not a mistake: a recipe. Account features cannot be ship-tested against the real profiles, Keychain or ~/.claude.
- **FIX**: Run the harness with `HOME=<scratch>/home` (fake ~/.claude, ~/.claude-profiles, transcripts) and CLAUDE_CONFIG_DIR unset, fake profiles holding a `.claude.json` (oauthAccount.emailAddress) and a `.credentials.json` with a `claudeAiOauth` key (loginState reads 'in' without the Keychain), PATH starting with a stand-in `claude` node script that writes DOBIUS1 usage records and transcript lines. A stand-in must park the cursor on its prompt row right of the ❯ or promptBoxText never sees the box. Never click the Running sessions "Move" button in such a harness: the process scan still sees the REAL sessions on the Mac. The shell must find the stand-in first: set ZDOTDIR to a .zshrc that prepends it, and have the first probe read `whence -p claude` back before anything else runs.
- **CONTEXT**: scratchpad/brett/accounts/h (seed.mjs, bin/claude, p1-p12 probes, up.sh/down.sh).
- **DETECTION**: `pgrep -fl "accounts/h/bin/claude"` after teardown must print nothing.

### Testing - 2026-10-30 (account headroom) [OUTDATED: auto-move was cut 2026-10-31; the stillOk-inside-the-queue lesson still applies to chat-service]
- **MISTAKE**: The auto-move continue passed `submitPromptToTab` a `stillOk` that read `inputHeld`. After the 2.0.0 merge that dep had to become /openTab's `inputBusy`, which is `submitPending(tab) || held`. Inside the submit queue `submitPending` is true because of this very submit, so every automatic "continue" cancelled itself ("the submit was interrupted"). All unit tests passed because the fake submit never called `stillOk`; three Codex lenses read that line and did not flag it. Only the harness re-run after the merge caught it.
- **FIX**: A `stillOk` runs INSIDE the queue: never read "is a submit pending" from it. The fake `submit` in account-headroom-service.test.mjs now evaluates `stillOk` while `inputHeld` reads true, as main does.
- **CONTEXT**: Any guard handed to chat-service. And re-run the end-to-end ship-test after every merge from the release branch, not just `npm test`.
- **DETECTION**: `grep -n "d.submit(" electron/account-headroom-service.js`

### Architecture - 2026-10-30 (account headroom) [OUTDATED: the $PPID reporter was cut 2026-10-31; a tab's conversation now comes from Claude's own sessions/<pid>.json (presenceOf)]
- **MISTAKE**: Identified a tab's conversation from `claude --resume <id>` in argv (and from recent-link heuristics for a fresh `claude`). `/clear` and `/resume` change the conversation inside the same process and argv keeps naming the old one, so Codex broke every guard built on it for three rounds (a limit on the new conversation's screen plus the old transcript's limit record would revive and "continue" the abandoned conversation).
- **FIX**: Ask the process. The statusLine reporter writes `$PPID` into its record header, and `$PPID` IS the claude process (verified live on 2.1.314 with `claude --settings` through a pty, no prompt sent). The newest record with that pid names the conversation it is on now (`reportedSession`, electron/account-headroom-service.js). With no such record there is no automatic move. A wrong source of truth is what makes guards pile up: replacing it let `anotherSessionSince` be deleted.
- **CONTEXT**: Anything that must know which conversation a live Claude is in. `tab-context.resolveSessionForTab` still has the argv limitation for its other callers.
- **DETECTION**: `grep -n "reporterPid" electron/*.js`

### Testing - 2026-10-31 (account headroom)
- **MISTAKE**: `promptBoxText` requires `modes.bracketedPaste`, and the headroom service rendered a tail of the PTY buffer. Claude turns that mode on once at startup, so on any tab with a few hundred KB of output since then the box read as unreadable, every long-running tab looked like it held a draft, and auto-move and Move all would have skipped exactly the tabs that hit limits. The stand-in claude never produced that much output, so nine ship-tests passed; Codex lens 3 found it in round 17.
- **FIX**: The caller knows a claude runs in the tab, so the replay starts with the mode on (`\x1b[?2004h` + tail, electron/main.js). Confirmed against a real 2.1.314 frame with 300KB of filler: null before, the box text after.
- **CONTEXT**: Any reader of a TAIL of the PTY buffer. Modes set once at startup are not in it. Stand-ins prove the flow, not the volume.
- **DETECTION**: `grep -n "renderScreenLines(" electron/*.js`, and ask of each what mode it assumes.

### Testing - 2026-10-31 (account headroom) [OUTDATED: limitIsOwn was cut with auto-move 2026-10-31]
- **MISTAKE**: Added "this process must have been reporting the conversation before the limit" and read that from when a poll first SAW the report. One report file is overwritten per conversation and polled every 15s, so a limit within the first poll interval looked older than the report and the tab never moved. The harness caught it (the stand-in hits its limit seconds after a move); Codex rated it Medium in the same round.
- **FIX**: `limitIsOwn`: `--resume` in argv vouches for a process that has not left that conversation; otherwise the time this pid was first seen on its CURRENT conversation (only each pid's newest report counts, and coming back starts the clock again).
- **CONTEXT**: A timestamp read by polling a file that gets overwritten is "seen by", never "happened at".
- **DETECTION**: `grep -n "limitIsOwn\|onConversation" electron/account-headroom-service.js`

### Process - 2026-10-31 (account headroom cut)
- **MISTAKE**: Twenty Codex rounds grew an opt-in auto-move to 2,376 app lines, each round's guard answering a finding on the previous guard, and nobody stepped back to ask whether the feature Sam asked for needed it. He asked for a usage panel and a one-click move. Cutting auto-move removed the hard part: limit detection, ps environment parsing, per-process reports, holds, the continue guard.
- **FIX**: Findings that come from the last round's fix, or code that keeps growing, mean stop and report. A fresh reader of a large diff finds a fresh edge case every time; convergence on a small diff means something, on a large one it does not.
- **CONTEXT**: Any review loop. The full version is kept on feat/account-headroom-automove.
- **DETECTION**: `git diff --shortstat main...HEAD -- . ':(exclude)electron/__tests__'` between rounds. Growth is the signal.

### Security - 2026-10-31 (account headroom cut)
- **MISTAKE**: `realpath(dir) === path.resolve(dir)` was the "is this folder an alias" check, but `path.resolve` removes `/.`, `..` and a trailing slash, while Keychain service names hash the CONFIGURED spelling. So `/profiles/b/.` passed as canonical, read the address written by a login through `/profiles/b`, and used a credential that belonged to someone else. Separately, `fs.writeFile` on `<final>.tmp.<pid>` follows a symlink planted at that predictable name, onto a credential file if that is what it points at, and `flushSync` wrote straight through the final path.
- **FIX**: Compare `realpath(dir)` with the literal configured string (NFC). Any other spelling reads as an unknown login, and `moveRefusal` fails closed on unknown. Files go through `writePrivateFileSync`: parent is a real dir this user owns, `O_CREAT|O_EXCL|O_NOFOLLOW` at 0600 under a random name, then rename, which replaces a link rather than writing into it. Reads use `O_NOFOLLOW`.
- **CONTEXT**: Anything comparing config dirs, and anything writing into userData.
- **DETECTION**: `grep -n "path.resolve(r.dir)\|writeFile(tmp" electron/*.js`

### Architecture - 2026-10-31 (account move)
- **MISTAKE**: The move ran in the renderer: pin the tab, respawn, wait a fixed 900ms, type `claude --resume` into the new shell, report success once typed. So every failure happened after the kill, and each guard (input counts, pin rollback, re-judging after the confirm) only narrowed a window the next review reopened. Nothing ever looked at what was really running, so a `.zshrc` exporting CLAUDE_CONFIG_DIR reported success on the wrong account.
- **FIX**: Main does it in one place: every check before anything is stopped, SIGHUP to Claude (the shell stays alive, so a Claude that will not stop changes nothing else), the resume through `loginShellSpawn` so nothing is typed, then success only from the new process's own environment and `sessions/<pid>.json`. The pin is set from that result, one move at a time, so there is nothing to roll back. Deleted: `terminal:inputCount`, `expectInputSeq`, `strictPin`, `freshShell`, every resumeSession change, `shared/session-tab.js`.
- **CONTEXT**: Any action that kills something it then has to rebuild. Order it check, act, verify from the system.
- **DETECTION**: `grep -n "accounts:move" electron/main.js`, and ask of any report of success what it actually read.

### Testing - 2026-10-31 (account move, real accounts)
- **MISTAKE**: Three bugs lived through about 25 Codex rounds and every stand-in run, and the first real logins found them in minutes: a tab on Claude's limit menu read as busy with a draft (record `waiting`, box unreadable), so Move all skipped the tabs it exists for; a Claude that never got a message has no transcript, so `--resume` printed "No conversation found" after 45s; and real records often carry only `seven_day`, so a live 99% read "usage unknown". A stand-in only does what its author imagined.
- **FIX**: Capture real frames as fixtures (`limit-menu-*`, `trust-prompt-*`). Then a word match on that frame was too loose, and the strict parser's top-edge regex failed on the real frame right after a resume, because Claude draws its effort badge on that same row. Only a second real capture showed it.
- **CONTEXT**: Anything reading Claude's screen or records. Prove it on a real frame at each moment it can appear, not one.
- **DETECTION**: `ls electron/__tests__/fixtures/ | grep 2.1.316`

### Process - 2026-10-31 (a commit in a chain with no gate)
- **MISTAKE**: 16fbdbf was committed with `test:headroomsvc` and `npm test` failing. The command ran the suites, printed their exit codes, then ran `git commit` on the next line with no condition. The sabotage check in the same command also "passed" against a suite that was already red, so it proved nothing.
- **FIX**: Make the commit conditional on the checks (`if [ $t = 0 ] && [ $b = 0 ]; then git commit ...; fi`), run the baseline before any sabotage and skip the sabotage when the baseline fails. Corrected in 689616c.
- **CONTEXT**: Any scripted run that tests and commits in one call. A printed `exit 1` above a commit hash is easy to read past. Also, an assertion on `events.at(-1)` breaks whenever a later step is added; find the event by what it is.
- **DETECTION**: `git log --format=%h | while read c; do git -c advice.detachedHead=false checkout -q $c && npm test >/dev/null 2>&1 || echo "red: $c"; done` on a branch before merging it.


### UI/UX - 2026-10-31 (header overlap: fixed the named symptom, not the layout)
- **MISTAKE**: Sam asked for icon-only Visual/Tasks/Speak "because there are overlap issues with the tab name and the terminal chat switcher". Making them icons freed ~150px but the overlap stayed: the TopBar title was `absolute left-1/2 -translate-x-1/2`, centered on the WINDOW, so it ran under "Dashboard" and the Terminal/Chat switch whenever the side groups were wider than the gap. Sam saw it in the test window before I had measured.
- **FIX**: The title is a `flex-1 min-w-0` item between two `shrink-0` groups; its parts truncate (branch first via flexShrink 4, tab 2, project 1) and it hides below 680px. Prove no overlap by measuring rects (left group right edge <= title left, title right <= right group left) at 600/700/930/1280, not by one screenshot.
- **CONTEXT**: Any absolutely centered element in a bar whose sides can grow. Remove the cause, then measure at the narrowest supported window (tear-off windows go to 600px).
- **DETECTION**: `grep -rn "absolute left-1/2 -translate-x-1/2" src/components`

### Architecture - 2026-11-01 (red tab dot: measure the hook, don't assume it)
- **MISTAKE**: The red "needs you" dot came only from Claude's Notification[permission_prompt], assumed to fire when the dialog opens. Measured on 2.1.316 it arrives ~6s later, so a prompt answered (or glanced at) in those seconds never showed red. Sam: "sometimes it works and other times it doesn't".
- **FIX**: PermissionRequest -> needs (fires ~30ms after PreToolUse, only for real dialogs, makes no decision when it prints only the marker). Measure hook timing with a real session in a pty: `claude --settings <file>` adding timestamped loggers for PreToolUse / PermissionRequest / Notification, plus `permissions.ask` for Edit/Write so a prompt appears even though the shared settings allow them.
- **CONTEXT**: Anything driven by Claude hook timing. The binary is bytecode; its strings list event names but not when they fire.
- **DETECTION**: `grep -n "PermissionRequest" electron/main.js`

### Architecture - 2026-11-01 (never splice bytes into a live PTY stream)
- **MISTAKE**: To clear red when a prompt is answered, a synthetic `OSC 777;dobius;working` was routed down the PTY output path. Five Codex rounds kept breaking it: a half-sent CSI/OSC cut in two, C1 controls, the trimmed replay buffer losing escape state, a deferred marker stranded or overriding a newer one.
- **FIX**: Status changes that do not come from the program travel beside the stream, never in it: terminal-status.noteInput updates main's tracker and `terminal:statusHint` tells the window, which applies it after `term.write('', cb)` so queued output is parsed first.
- **CONTEXT**: Any feature tempted to "just inject an escape sequence" into terminal output shared by desktop, phone and replay.
- **DETECTION**: `grep -rn "route(.*true)\|injectStatusMarker" electron/`

### Process - 2026-11-01 (a fix that shipped is not a fix that is running)
- **MISTAKE**: Sam reported the 2.1.2 red-dot fix as still broken. His live app was 2.0.0, started Oct 31 and never quit; 2.1.2 sat downloaded in `~/Library/Caches/dobius-plus-updater/pending`, and his settings.json still had only the slow Notification hook.
- **FIX**: Before debugging a "still broken" report, check what is actually running: the live process start time, `/Applications/Dobius+.app` CFBundleShortVersionString, the pending update, and the installed hook block. The update installs on quit; hooks reach a Claude session on its next start or resume.
- **CONTEXT**: Every bug report right after a release.
- **DETECTION**: `defaults read "/Applications/Dobius+.app/Contents/Info" CFBundleShortVersionString; ls ~/Library/Caches/dobius-plus-updater/pending`

### Architecture - 2026-11-01 (Codex hooks: route by session, never by the hook's env)
- **MISTAKE**: The obvious design for Codex tab dots used DOBIUS_TAB_ID inside the hook. Measured: Codex runs hooks under a shared app-server daemon (`~/.codex/packages/app-server-daemon`), whose environment is the tab that first started it, so every hook named that one tab. Hooks also have no tty, and Codex has no terminalSequence output.
- **FIX**: `dobius-codex-status` posts the hook's stdin head to the bridge; `electron/codex-status.js` maps session_id to the tab whose Codex TUI runs it (argv `resume <id>`, else the tab where Enter submitted that session's prompt, else the single rollout writer), re-checking the Codex pid on every event. `codex exec` sessions (originator codex_exec) are dropped in the helper before any network.
- **CONTEXT**: Anything that gets a signal from inside Codex. Since 0.166 a session keeps running in the daemon after its window quits (Ctrl+C only detaches), so a session whose process is gone is detached until `codex resume <id>`.
- **DETECTION**: `grep -rn "DOBIUS_TAB_ID" electron/codex-status.js` (must only appear in comments)

### Configuration - 2026-11-01 (Codex trusts a hook by its POSITION)
- **MISTAKE**: Removing our hook group the way stripStatusHooks does for Claude (filter it out) would shift the user's later hooks down one index. Codex keys trust as `<file>:<event>:<group>:<handler>` with a sha256, so the user's hook would silently stop running, including inside `codex exec` reviews (Codex design review, High).
- **FIX**: withCodexHooks rewrites our group IN PLACE; stripCodexHooks leaves an inert `true # dobius-codex-status off` placeholder wherever removal would shift something, and only drops trailing ones.
- **CONTEXT**: Any edit to ~/.codex/hooks.json. Trust lives in ~/.codex/config.toml `[hooks.state."<key>"] trusted_hash`, written when the user picks Trust all; Dobius never writes it. Untrusted hooks are skipped silently, `codex exec` included.
- **DETECTION**: `grep -n "CODEX_HOOK_OFF" electron/codex-status.js`

### Testing - 2026-11-01 (a harness tab starts Claude, and a real Codex can update itself)
- **MISTAKE**: Two Codex-dots ship-test runs went wrong. (1) Since 2.0 a window's first tab auto-starts `settings.newTabTool` (claude), so the commands typed into the harness tab went to a REAL Claude on the default account as prompts. (2) The first Codex launch showed its update prompt and the typed prompt answered it, so Codex ran `npm install -g @openai/codex` (0.162 to 0.166).
- **FIX**: Seed the harness config with `"settings":{"newTabTool":"shell"}`. Before typing into a Codex TUI, read the screen and stop on "Update available". Drive step by step (type/key/wait/watch/shot over CDP) rather than one blind script.
- **CONTEXT**: Every harness run that types into a terminal. Restore `~/.codex/config.toml` after any Codex trust test: trusting writes `[hooks.state]` entries keyed to the test hooks.json path.
- **DETECTION**: `grep -n newTabTool <harness>/config.json`

### Testing - 2026-11-01 (`claude --settings` ADDS to the user's settings)
- **MISTAKE**: A ship-test ran a real Claude with `--settings <isolated settings.json>` to exercise new status hooks. The tab went green at ~54s when it should have stayed red: `--settings` merges with `~/.claude/settings.json`, which still held the OLD Dobius block (untagged `done` on idle_prompt), so both blocks ran and the old one won.
- **FIX**: Run the probe with `--setting-sources local --settings <file>` so only the file under test supplies hooks. Then the red held through Claude's idle signal as designed.
- **CONTEXT**: Any test of hook behaviour on a Mac whose real settings already carry a Dobius block (every Dobius user).
- **DETECTION**: `grep -rn -- "--settings" scratchpad/*.mjs scratchpad/*.py | grep -v setting-sources`


### Configuration - 2026-11-01 (`/model` and `/effort` save themselves as the default)
- **MISTAKE**: A probe typed `/model claude-sonnet-5-5` and `/effort high` into a real Claude to see whether they switch a running session. They do, and they ALSO rewrote the shared `~/.claude/settings.json`: `model` changed from Sam's `fable` to the last one typed, and `modelSettings[<id>].effortLevel` was added ("saved as your default for new sessions"). Restored byte-identical from a snapshot.
- **FIX**: Snapshot `~/.claude/settings.json` before any probe that runs `/model`, `/effort` (or any slash command that persists), cmp afterwards, restore. In the product, say it: the Chat model menu's footer reads "Also your default for new sessions", since Claude has no session-only form.
- **CONTEXT**: The Chat model picker (Asana 1220098108555124) types these commands. Claude caches its model catalog at `<config dir>/cache/model-catalog/*-cc.json`, which is the clean source for the menu.
- **DETECTION**: `cmp ~/.claude/settings.json <snapshot>`

### Architecture - 2026-11-02 (a session lives where Claude started it, not where the shell is)
- **MISTAKE**: The Chat view sat on "Claude is starting up here" over a live conversation (Bryan, Asana 1220098108555131). A bare `claude` was linked only by the 15s scan, which accepted Claude's own record (`<configDir>/sessions/<pid>.json`) only if the session's transcript sat under the SHELL's directory; `resolveSessionForTab` never read the record itself; and the chat poll switched to Claude's current process directory whenever it left the saved project, so a linked session could still show "No messages".
- **FIX**: The record names Claude's own `cwd`: the scan looks there first and saves THAT folder as the link's project (it writes `cwdByTab`, which both callers save); `resolveSessionForTab` reads the record directly, under the scan's rules (one session one tab, single child); the chat poll keeps the session's project whenever its transcript is there.
- **CONTEXT**: Anything that maps a tab to a transcript. The fallback for a tab with no session now renders the SCREEN (`terminalScreenText`, the emulator at the tab's exact width, alt-screen state carried across buffer trims), never the stripped byte stream, which printed every spinner frame.
- **DETECTION**: `grep -n "sessionTranscriptBirth(cwdByTab" electron/data-service.js` (must not be the only folder tried)

### Testing - 2026-11-02 (`curl` and `fetch` are blocked by a hook; read Asana with a script file)
- **MISTAKE**: The context-mode plugin's hook blocks inline HTTP in Bash (curl, wget, node fetch) and points to a sandbox tool that may not be loaded in the session.
- **FIX**: For the Asana API, a small Python script file (urllib, ASANA_PAT from env) that prints only the needed fields and saves attachments to disk; `gh` for GitHub; `gh release download` + `cmp` to verify a release's DMG.
- **CONTEXT**: Release verification and Asana task reads.
- **DETECTION**: `ls scratchpad/asana_task.py`

### Testing - 2026-11-02 (a harness tab's `claude` is the REAL one unless the shell config says otherwise)
- **MISTAKE**: Putting a stand-in `claude` in `<userData>/bin` was assumed to win on PATH. In a harness tab `which claude` gave `~/.local/bin/claude`: the user's zsh config prepends it after Dobius sets PATH. Seeding a session link with a real session id would have resumed one of Sam's real sessions.
- **FIX**: Launch the harness with `ZDOTDIR=<scratch dir>` whose `.zshrc` prepends the stand-in's dir, and check `which claude` in a harness tab BEFORE seeding anything that types `claude`.
- **CONTEXT**: Any harness test of auto-resume, resume or New Tab, which type `claude` into a shell.
- **DETECTION**: `which claude` typed into a harness tab over CDP, written to a scratch file and read back.

### Testing - 2026-11-02 (a filtered test run hides a test file that does not even load)
- **MISTAKE**: `npm run test:chatsvc | grep -E "Assertion|passed"` printed nothing; a duplicate `const` had made the test file fail to compile, and the grep dropped the SyntaxError. It looked like silence, not failure.
- **FIX**: Check the exit code (`; echo exit=$?`) or require the summary line ("N passed") to appear, never only grep for failures.
- **CONTEXT**: Every filtered test run in this repo.
- **DETECTION**: `npm run -s test:<name> > out 2>&1; echo exit=$?`

### Process - 2026-11-02 (stop the task by its id after reading what it is)
- **MISTAKE**: TaskStop on the wrong background id killed a Codex review in flight instead of the harness.
- **FIX**: Before TaskStop, confirm the id against the command it was started with (the harness lines start with `cd <worktree>; H=...`).
- **CONTEXT**: Sessions juggling several harness and review tasks.
- **DETECTION**: read the TaskStop result's echoed command.

### API - 2026-11-02 (ps comm is the name a process was started with, not its file)
- **MISTAKE**: `isClaudeProcess` in `electron/bridge-open-main.js` required `ps -o comm=` to start with `/`. A tab starts plain `claude`, so comm is just `claude` and /openTab never recognised a normal session (Brett, Asana 1220127101442652).
- **FIX**: Only when comm is exactly `claude`, read the real program image with `lsof -a -p <pid> -d txt -Fn` (first `n/` line) and require Anthropic's signature: `codesign --verify --strict -R='anchor apple generic and identifier "com.anthropic.claude-code" and certificate leaf[subject.OU] = "Q6L2SF6YDW"'` (about 2s on 300MB, cache per path+inode+size+mtime). Judge by signer, never by folder: path patterns lost both ways (look-alikes passed, Homebrew @latest, npm claude.exe, XDG and symlinked installs failed). Do not resolve other names: `node` can resolve to `node-v22`.
- **CONTEXT**: Any check that judges a process by its executable path. Basename-only checks (terminalBusy, ptyProgramName) are unaffected.
- **DETECTION**: `grep -rn "comm.startsWith('/')" electron`

### Security - 2026-11-02 (an app window must never navigate away from the app)
- **MISTAKE**: No Dobius BrowserWindow had a `will-navigate` guard, so a plain markdown link (Notes, CLAUDE.md preview) replaced the window with that site, which then held the whole preload bridge (terminals, settings, shared keys). The sharedKeys handler papered over it by refusing torn-off windows, which only blocked Brett from saving his PAT.
- **FIX**: `electron/nav-guard.js` on `web-contents-created`: type 'window' only navigates to Dobius's own page; http(s)/mailto go to `shell.openExternal`; popups denied. Sensitive IPC also checks `event.senderFrame.url` with `isAppUrl`.
- **CONTEXT**: Any new BrowserWindow or IPC that writes secrets. Webviews ('webview') are left alone.
- **DETECTION**: `grep -n "installNavGuard" electron/main.js`

### Architecture - 2026-11-02 (never decode a ~/.claude/projects dir name into a path)
- **MISTAKE**: `loadAllSessions` / `searchTranscripts` fell back to `'/' + dirName.replace(/-/g, '/')` for folders outside the scan dir. The encoding is lossy (spaces, brackets, dots, slashes all become '-'), so Brett's resume ran `cd '//Users/Billions/1/Projects//Code//b2b/portal'` and failed; 351 of Sam's 500 listed sessions carried such paths.
- **FIX**: Each session's folder is its own transcript's top-level `cwd`, accepted only when it encodes back to its dir under one of Claude's encodings (`claudeDirNames`: all non-alphanumerics, Dobius's dot-keeping one, legacy slash-only). Read from the tail already parsed; fall back to a bounded scan of the first 8MB only when the tail has none. Filter project windows by encoding the filter, never by decoding the dir.
- **CONTEXT**: A per-dir raw-byte scan was tried first and dropped: two folders can share one dir name, nested tool-input cwds matched, and reading 4 huge transcripts whole (1.6GB) made the first History load 13-27s.
- **DETECTION**: `grep -n "replace(/-/g, '/')" electron/data-service.js`

### Security - 2026-11-03 (telling Claude's prompt box from a draft that imitates it)
- **MISTAKE**: Team delivery read "is Claude's input box empty?" off the rendered screen. A person's half-typed draft containing literal `────` / `❯ ` / `────` rows made an inner fake box that `promptBoxText` accepted, so a teammate's message would be pasted into the draft and Enter would send both. My first fix (only coloured rules count) had a NO_COLOR fallback I accepted as a residual; all three Codex lenses broke it next round. A second idea (refuse a box enclosed by rules) refused real prompts once a stale frame sat above.
- **FIX**: Claude 2.1.317 draws its box edges from column 0 and indents every typed row by 2 (verified by typing a draft into a real Claude in a pty, never submitting; fixture `electron/__tests__/fixtures/draft-fakebox-2.1.317-raw.bin`). Flat-box edges must match `EDGE_RE = /^─{8,}/`. The colour rule was dropped.
- **CONTEXT**: Verify a layout assumption on a real capture before building a guard on it. A residual "accepted" against a Critical is usually the next round's Critical.
- **DETECTION**: `grep -n "EDGE_RE" electron/bridge-open-tab.js`

### Security - 2026-11-03 (Claude leading the foreground group does not mean Claude reads the keys)
- **MISTAKE**: `claudeRunning` checked that claude leads the terminal's foreground process group. An editor Claude opens (Ctrl+G), a `!` command, a helper reading fd 3 or `/dev/tty`, or `sudo vim` (another uid, which macOS hides from lsof) all leave that true while something else reads the keyboard.
- **FIX**: `ttyReaderUnder` (bridge-open-main.js): walk every descendant, refuse if any is owned by another user, and refuse if lsof `-n -P -Fan` shows any readable descriptor on `/dev/<tty>` or `/dev/tty`. Run for team delivery only: some MCP wrappers (`zsh -lc`) keep the terminal open, which would stop /openTab sending forever. Checked on a live Claude session first: none of its descendants hold the terminal.
- **CONTEXT**: Five Codex rounds iterated this one guard (fd 0 only, then the walk cap, then other fds, then other uids). Every fix to a guard needs that lens re-run.
- **DETECTION**: `grep -n "ttyReaderUnder" electron/bridge-open-main.js`

### Database - 2026-11-03 (a receipt is a promise the message is on disk)
- **MISTAKE**: `receive()` recorded the dedupe entry and returned a signed receipt while the inbox cap could drop the new row, a crash between the row and the record let a later retry be routed twice or acknowledged with different content, and a failed record write stayed in the in-memory cache.
- **FIX**: The stored row carries the content hash and is the source of truth; the receipt goes out only after row AND record are written; a full inbox answers 503; the record cache updates after the write; start-up rebuilds missing records; nothing is typed until its record is on disk.
- **CONTEXT**: All three Codex lenses converged on this independently. When several reviewers find the same bug it is real; fix the shape, not the scenario.
- **DETECTION**: `grep -n "store.records.set(...staged)" electron/team-service.js`

### Process - 2026-11-03 (a PreToolUse hook blocks em dashes even inside a match string)
- **MISTAKE**: A python edit used an existing Settings.jsx comment containing an em dash as its anchor; the em-dash hook blocked the whole Bash call.
- **FIX**: Anchor on an ASCII-only neighbour (find the index of a nearby ASCII line and splice).
- **DETECTION**: `grep -nP '\x{2014}' <file>` before choosing an anchor

### Testing: 2026-11-04
- **MISTAKE**: Told Brett the windows-not-reopening bug was fixed in 2.1.7 from a ship-test that restarted the app without running a real update. `before-quit`'s update branch in `electron/main.js` recomputed the restore lists from live windows, but Electron closes every window before `before-quit` on `quitAndInstall`, so it read as all closed on purpose and kept only entries never opened this session. The `hadSomething && wouldWipe` guard only caught a fully empty result, so a missing folder or unopened tear-off replaced the real list. A clean setup like Sam's never showed it, and Brett's did.
- **FIX**: Save the lists in `performInstall` while the windows are open, add only while an install is pending, and never write them when nothing is open (`saveLiveRestoreListsForUpdate`, `addLiveWindowsToRestoreLists`). Test updates through real Squirrel with signed builds, seeded with a missing folder.
- **CONTEXT**: Anything on the update path needs a real update to prove it. Own app id, name and baked userData keep the rig off the live app (recipe in `.dobius/NOTES.md`).
- **DETECTION**: `node electron/__tests__/update-restore-list.test.mjs`

### Architecture: 2026-11-04
- **MISTAKE**: The App Review demo mode lived only on `feat/ios-demo-mode` while main rebuilt the phone app around per-Mac pairings. The approved build could not be rebuilt from main, and a merge conflicted in seven files because both sides had solved "which Mac is this request for".
- **FIX**: Ported it instead of merging: `DemoConnection` takes a pairing like `Connection`, and `isDemoPairing` needs both the demo address and the demo token. Now on main with a test.
- **CONTEXT**: What App Review depends on has to live on main. The Mac's QR also opens Safari now (`buildPairingWebLink`), so the App Store app is paired by typing the address and code or by the `dobiusplus://` link in the texted pairing message.
- **DETECTION**: `node electron/__tests__/mobile-demo.test.mjs`

### UI/UX - 2026-11-05
- **MISTAKE**: Uploaded bare simulator captures as App Store screenshots for iOS 2.2.1: three sample rows on a mostly empty dark screen, a keyboard over the terminal, a charging bolt, the iPadOS window grabber, and no frame or headline. Each passed my "nothing private shows" read-back, and Sam still called them garbage on the store page.
- **FIX**: Store images need a device frame, a one-line benefit headline and enough sample content to fill the screen. Check them as a row at thumbnail size, the way App Store Connect shows them, as well as for privacy. Use `--batteryState discharging` for the status bar override, and paint out the iPad corner grabber.
- **CONTEXT**: Applies to any App Store Connect upload. Screenshots show no upload controls while a version is Waiting for Review, so a bad set found after submitting costs a trip out of the review queue.
- **DETECTION**: `sips -g pixelWidth -g pixelHeight -g hasAlpha <file>` for the format, then look at the set side by side on one contact sheet before uploading.

### Deployment - 2026-11-05
- **MISTAKE**: Shipped the update-restart window fix in 2.2.1 and treated it as done. The app being replaced runs the shutdown, so every update from 2.2.0 to 2.2.1 still ran the bad code. Sam clicked Restart and his saved list became one deleted folder (`saved projects=1 [fleet-web] ... last quit: update restart`). A comment telling Brett to install the DMG instead protected nobody else.
- **FIX**: A fix to the outgoing app's behaviour also needs a repair in the incoming app. `electron/update-window-recovery.js` adds back what the list lost, from the backup each app writes just before installing, on the first launch of each version. It only adds windows.
- **CONTEXT**: Applies to anything in the update or quit path. Ask who runs the code: the old app or the new one. Test from a build of the real previous release, with a deleted folder in the saved list, because a clean list hides this bug.
- **DETECTION**: `grep "diag.restore" ~/Library/Application\ Support/dobius-plus/logs/error.log | tail -3`, then compare its saved list with `lastOpenProjects` in the newest `config.json.pre-update-*.bak`.

### Testing - 2026-11-05
- **MISTAKE**: The real-update rig built its frontend inside the scratchpad copy of the repo. The bundle held two copies of React (5 `react.transitional.element` markers against 3 from the repo build), the page threw `Cannot read properties of null (reading 'useEffect')` and every window was blank. Yesterday's rig only read window URLs, so it never noticed.
- **FIX**: Build the frontend in the repo and copy `dist` into the rig. Have the rig read rendered text or a screenshot, not just the URL. Why the scratch copy bundles two is not established.
- **CONTEXT**: A blank rig still passes any check that only reads config and window URLs. Also, a Mac restart empties the scratchpad under `/private/tmp`, so copy rig scripts out first.
- **DETECTION**: `grep -o "react.transitional.element" dist/assets/index-*.js | wc -l` should be 3 in the frontend you package.

### Testing - 2026-11-05
- **MISTAKE**: A harness cleanup killed whatever listened on port 5173 (`lsof ... -t | xargs kill`). `npx vite --strictPort` had failed because another project's dev server owned the port, so the harness window loaded that project's site and my cleanup killed its server. The "Never pkill -f vite, kill by listener PID" note in NOTES.md only moved the problem: a listener PID on a shared port can be anyone's.
- **FIX**: Before starting, refuse if the port is busy. On cleanup, kill a listener only after `lsof -a -p <pid> -d cwd` shows this repo. Read the page you are testing: the wrong site still answered with a window, and only the screenshot showed it.
- **CONTEXT**: Many tabs share this Mac, and Vite is pinned to 5173 for Electron dev.
- **DETECTION**: `lsof -nP -iTCP:5173 -sTCP:LISTEN` before a harness run, and look at vite's log for "already in use".

### Architecture - 2026-11-05
- **MISTAKE**: Today nudges were first written assuming one Dobius process per Mac. There is no `requestSingleInstanceLock` (see electron/account-switch-job.js), and a dev run (`npm run electron:dev` without DOBIUS_USERDATA_DIR) shares the real userData, so every timer job in main runs twice. A write-then-read-back pid file was still not exclusive (Codex, all three lenses).
- **FIX**: Anything that messages people from a timer runs only when `app.isPackaged`, takes a lock with `fs.openSync(file, 'wx')` (exclusive create), replaces a stale lock by renaming it aside, re-reads its state file every tick, and removes the lock on `will-quit` (`holdNudgeLock` in electron/main.js).
- **CONTEXT**: Applies to any new scheduled sender (notifications, texts, pushes, emails).
- **DETECTION**: `grep -n "setInterval" electron/main.js` and check each for a lock or isPackaged gate.

### UI/UX - 2026-11-05
- **MISTAKE**: A phone action button given `className="primary"` rendered full width: mobile/styles.css has a global `button.primary` (the pairing screen's big button) with width 100%.
- **FIX**: Use a component-specific class (`today-done`) for buttons inside cards.
- **CONTEXT**: The phone stylesheet styles bare element+class pairs globally.
- **DETECTION**: `grep -n "^button\." mobile/styles.css`

### Process - 2026-11-05
- **MISTAKE**: `node -e` and inline commands that call fetch or curl are blocked by a context-mode hook in this environment, and the blocked command takes its other steps down with it (a `mkdir -p` in the same command never ran, which later looked like an app bug: ENOENT opening the project).
- **FIX**: Put any HTTP or CDP probe in a script file and run it with `node file.mjs`; keep setup steps in their own command.
- **DETECTION**: a Bash result starting with "context-mode:".

### Architecture - 2026-11-06
- **MISTAKE**: The selector token counted EVERY output chunk, so Dobius's own tab-status hooks (OSC 777;dobius;working/needs, printed when a second AskUserQuestion queued behind the first) made the phone refuse taps as "The prompt changed" while nothing on screen had moved (Sam). Then, while exempting those markers, six Codex rounds each found a byte sequence where a hand-rolled "is this OSC-only" scan disagreed with xterm (C1 ST/OSC, palette OSCs, split ESC \, NUL/DEL in escapes, a BOM, respawns, tear-offs).
- **FIX**: electron/osc-only.js follows the DEC/xterm parser transitions across chunks and exempts a chunk only when it starts in ground state and holds nothing but complete OSC 0/1/2 or 777;dobius; strings, introduced and terminated in that one chunk. Every new PTY's first chunk is prefixed with CAN so the screen and the scan both start in ground. Repro: scratchpad queue-probe (real Claude 2.1.319, two parallel AskUserQuestion calls).
- **CONTEXT**: Any "this output is harmless" exemption to a safety token must be decided per chunk with no state trust carried over, because renderers restart (tear-off, respawn, reload) and cannot be kept in step otherwise.
- **DETECTION**: `grep -n "rawOutputSeq" electron/*.js`

### Git - 2026-11-06
- **MISTAKE**: The question-card fix branch was cut from local `main`, which already held merged but unreleased Today work (feat/my-day, feat/today-claude-pick). `git log main..fix` showed only the fix commits, so it looked self-contained, but merging it and running release.sh would have shipped Today, which Sam had said to hold.
- **FIX**: Before a release, compare against what is PUBLISHED: `git log origin/main..main`. To ship one fix alone, `git checkout -b release/x origin/main && git cherry-pick main..fix`, park the extra merges on a branch, then point main at the release branch.
- **CONTEXT**: release.sh only checks that main is not behind origin/main; being ahead with held work passes its preflight.
- **DETECTION**: `git log --oneline origin/main..main`

### Build - 2026-11-06
- **MISTAKE**: `npx electron-builder --win` run from the repo replaced node_modules/better-sqlite3/build/Release/better_sqlite3.node with the WINDOWS DLL (prebuild-install during its native rebuild), then failed on node-pty ("node-gyp does not support cross-compiling native modules from source"). Dev runs and the next Mac build would have loaded a Windows binary.
- **FIX**: Cross-build only in a clonefile copy (`cp -cR`), with `prebuild-install --runtime electron --target <electron> --platform win32 --arch x64` inside its better-sqlite3 and `-c.npmRebuild=false` (node-pty already ships win32 prebuilds). build/after-pack.cjs must skip non-darwin (spawn-helper is macOS only). If the repo was hit: `npx @electron/rebuild -f -o better-sqlite3`.
- **CONTEXT**: A test Windows installer built this way on 2026-11-06; it was never run on Windows.
- **DETECTION**: `file node_modules/better-sqlite3/build/Release/better_sqlite3.node` must say Mach-O.

### Build - 2026-11-06
- **MISTAKE**: The Windows CI step `npm run electron:build:win -- --publish never -c.npmRebuild=false` failed with `ENOENT ... .npmRebuild=false`: GitHub's default Windows shell is PowerShell, which splits `-c.npmRebuild=false` into `-c` and `.npmRebuild=false`, so electron-builder read a config file of that name.
- **FIX**: Run that step with `shell: bash` (.github/workflows/windows.yml).
- **CONTEXT**: Any dotted CLI flag (`-c.foo=bar`) in a Windows Actions step or a PowerShell tab.
- **DETECTION**: `grep -n "\-c\." .github/workflows/*.yml` and check the step's shell.

### Testing - 2026-11-06
- **MISTAKE**: The Windows smoke test typed its next command immediately after Ctrl+C. PowerShell (PSReadLine) was still redrawing its prompt and dropped the first keys, leaving an open quote, so every later step landed at a `>>` continuation prompt and four checks failed. Ctrl+C itself worked.
- **FIX**: Wait about 2s after Ctrl+C in a PowerShell tab before typing (scripts/windows-smoke.mjs). Read the screenshot before blaming the app.
- **CONTEXT**: Any automation driving a PowerShell tab.
- **DETECTION**: a `>>` prompt in a Windows smoke screenshot.

### Architecture - 2026-11-06
- **MISTAKE**: The Windows process lookup went through six Codex rounds, each breaking the last guard: a cached table naming a pid that Windows had since reused (for a shell or a Claude), a second table read pairing one process's session with another's folder, `cmd.exe` children started with `start` in their own console, `node -e`/`--title` making another script look like Claude, and POSIX quoting typed into PowerShell (typographic quotes count as quotes there; npm's .cmd launchers re-read arguments through cmd.exe).
- **FIX**: Identity is pid PLUS exact creation FILETIME everywhere: the tab's shell is pinned on first sight (must start just after the spawn), Claude's folder comes only from its record for the pid and FILETIME the caller resolved, and no timing-based session linking on Windows. Typed commands go through shared/sh-quote.js (`cdThen`, `toolCommand`, `shellArg`, `cmdSafe`). Claude's real `procStartFt` equals the CIM FILETIME exactly (verified on windows-latest, difference 0).
- **CONTEXT**: Any new Windows code that reads processes or types into a tab.
- **DETECTION**: `grep -n "winProcessTable\|shellPrograms\|descendants" electron/*.js` and check each caller verifies the shell row and FILETIME.

### Testing - 2026-11-06
- **MISTAKE**: Writing the escape `\u2028` (and `\u2029`) in an Edit or heredoc left the LITERAL line-separator character in `electron/team-service.js`, `team-deliver.js` and the team test. JavaScript treats U+2028 as a line terminator, so every regex literal containing one failed to parse ("Invalid regular expression: missing /") and the whole test file loaded zero tests.
- **FIX**: After writing any `\u2028`/`\u2029`, grep for the raw characters and convert them back to escapes with a script that uses `chr(0x2028)`, never by typing the character.
- **CONTEXT**: Handoff review fixes (feat/team-handoff), stripping Unicode line separators from card fields.
- **DETECTION**: `grep -rnP "\x{2028}|\x{2029}" electron src shared` must print nothing.

### Testing - 2026-11-07
- **MISTAKE**: A probe of Claude Code's `!` bash mode (python pty running a real `claude`, typing `!` as a key then bracketed-pasting `echo <marker>`, then Enter) did NOT stay in bash mode: the text went to the model as a prompt on Sam's default account ("thinking with high effort") until it was interrupted with Ctrl+C about 5 s later.
- **FIX**: Never probe input handling against a real `claude` with Enter unless a model call is acceptable. Inspect the screen BEFORE pressing Enter (bash mode shows its own prompt) and stop there. Do not type into a Claude prompt to run a shell command: run it in a shell tab instead.
- **CONTEXT**: Designing a Run button for commands sessions hand back (Tasks > Commands).
- **DETECTION**: a probe script that writes `\r` to a real claude pty after a paste.

### Git - 2026-11-07
- **MISTAKE**: Took a lint baseline with `git stash -q; npx eslint ...; git stash pop -q` while new files were staged intent-to-add (`git add -N`). The push failed ("Entry ... not uptodate. Cannot merge"), so nothing was stashed, and the pop then tried to apply an OLDER entry (stash@{0} "pre-release-untracked-ios"). It aborted without changing anything, but only by luck.
- **FIX**: Never stash for a baseline. Lint the committed version from stdin instead: `git show HEAD:<file> | npx eslint --stdin --stdin-filename <file>`. If a stash is ever needed, check `git stash list` before and after, and pop only an entry you just created.
- **CONTEXT**: gws fresh-Mac fixes; checking whether main.js lint errors were pre-existing.
- **DETECTION**: `git stash` inside a compound command with `pop` after it.

### Build - 2026-11-07
- **MISTAKE**: Narrowed the PATH that `Install gws` runs npm with to "the vetted node's folder + the discovered folders" (electron/gws-setup.js installGws), dropping the inherited PATH for safety. The discovered folders do not always include /usr/bin:/bin, so npm (and its install scripts) could not find sleep, mkdir or chmod. Unit tests passed; only the packaged ship-test caught it ("sleep: command not found").
- **FIX**: When replacing an inherited PATH with a curated one, always append the system folders `/usr/bin:/bin:/usr/sbin:/sbin` explicitly.
- **CONTEXT**: Codex round 8 asked for npm to never run with an untrusted inherited `node`.
- **DETECTION**: `grep -n "PATH: joinPath(" electron/*.js` and check each ends with the system folders.

### Git: 2026-11-08
- **MISTAKE**: Ran `git stash -q && eslint ...; git stash pop -q` to lint the base. With intent-to-add files (`git add -N`, shown as ` A`) in the tree, `git stash` failed, the `&&` skipped the lint, and the unconditional `git stash pop` then popped an OLDER unrelated stash (`pre-release-untracked-ios` from feat/voice-stt-server). It aborted only because its untracked files already existed.
- **FIX**: Never pair a conditional stash with an unconditional pop. Compare against the base with a worktree (`git worktree add /tmp/x HEAD`) or `git show HEAD:<file> | npx eslint --stdin --stdin-filename <file>`. If a stash is unavoidable: `git stash push -m tag && { ...; git stash pop; }`.
- **CONTEXT**: This repo keeps two old stashes; a stray pop can drop iOS build files or old work into the tree.
- **DETECTION**: `git stash list` before and after any stash; grep shell history for `stash -q &&`.

### Build: 2026-11-08 (phone settings)
- **MISTAKE**: Wrote a regex character class containing the escapes for U+2028 / U+2029 through the Write tool. The file got the literal line and paragraph separators instead of the escape text, which end a regex literal, so `node --check electron/phone-notifier.js` failed with "Invalid regular expression: missing /" (and apns.js had the same latent break).
- **FIX**: After writing any file whose source spells those two escapes, check for the literal characters and convert them back to escape text with a small script that builds the characters with `String.fromCharCode(0x2028)` (never type them).
- **CONTEXT**: Only those two code points are line terminators inside a JS regex literal; other escapes survived.
- **DETECTION**: `node -e "for (const f of process.argv.slice(1)) { const s=require('fs').readFileSync(f,'utf8'); if (/[\u2028\u2029]/.test(s)) console.log(f); }" electron/*.js mobile/*.js shared/*.js`

### Testing: 2026-11-08 (phone settings)
- **MISTAKE**: `npm ci` in a fresh worktree left `node_modules/node-pty/prebuilds/darwin-*/spawn-helper` without the execute bit, so `npm test` died in pty-shutdown.test.mjs with `posix_spawnp failed`, which looks like a code regression.
- **FIX**: `chmod +x node_modules/node-pty/prebuilds/darwin-*/spawn-helper` after installing in a new worktree, then run `npm test` again.
- **CONTEXT**: The main checkout's copy is executable; only the fresh install was not.
- **DETECTION**: `ls -l node_modules/node-pty/prebuilds/darwin-*/spawn-helper`

### Testing: 2026-11-08 (phone notifications ship-test)
- **MISTAKE**: None; a reusable recipe. Proving a phone notification's real payload needs a push service that can read it, and web-push encrypts end to end.
- **FIX**: Seed `pushSubscriptions` in the harness config with keys generated by a local stand-in (ECDH P-256 + 16-byte auth), serve HTTPS on 127.0.0.1 with a throwaway self-signed cert, start the harness with `NODE_EXTRA_CA_CERTS=<that cert>` (never disable TLS checks), and decrypt each POST with `http_ece.decrypt(body, { version: 'aes128gcm', privateKey: ecdh, authSecret })`. A shell tab printing `\033]777;dobius;working\007` then `...;done\007`, with another tab opened at once (so it is not the one on screen), produced `{"title":"proj","body":"Tab 1 finished","tag":"t<hash>","url":"./?open=..."}`.
- **CONTEXT**: The notifier skips a tab the person is looking at (focused window, tab on screen, input in the last 2 minutes), so an event in the visible harness tab may be suppressed on purpose.
- **DETECTION**: the stand-in's `push-received.jsonl`

### Build: 2026-11-08 (phone Tasks)
- **MISTAKE**: Planned to import `commandPlaceholder` from shared/handoff.js into the phone app. Its regex literal uses lookbehind (`(?<!`, `(?<=`), which WebKit parses only from iOS 16.4, and the phone app supports iOS 15. A regex literal an engine cannot parse is a SyntaxError for the whole bundle: nothing loads, not pairing, not the board. A feature flag cannot help, because parsing happens before any code runs. Codex's design audit caught it.
- **FIX**: shared/placeholder.js keeps the pattern as a `String.raw` source and compiles it on first use inside try/catch. Where it cannot compile, `commandPlaceholder` returns `undefined` and the phone uses the Mac's `hole` for that command (the Mac checks again before any Run). electron/__tests__/phone-tasks.test.mjs walks the phone's import graph and fails on any lookbehind outside that one source string.
- **CONTEXT**: Anything in shared/ that the phone imports is parsed by the oldest supported WebKit. Lookbehind, named groups with duplicate names, the `v` flag and other newer regex syntax all break it.
- **DETECTION**: `npm run test:phonetasks` (the import-graph test), or grep the built bundle: `grep -o ".\{20\}(?<[=!]" dist-mobile/assets/*.js` should show only strings, never a `/(?<` literal.

### Security: 2026-11-08 (phone Tasks)
- **MISTAKE**: A phone's terminals (a phone-created one, and now a phone Run's) have no owning window, and `terminal:create` accepted any id with no owner, so a window could create over `term-mobile-<n>` and take that PTY over. A queued `kill` from a phone revoked meanwhile still went through, because `kill` checked only the socket's authorized tabs, not the pairing. Both predate this branch; Codex lens A found them because a phone Run made such terminals matter more.
- **FIX**: `terminal:create` refuses ids starting `term-mobile-` (no window ever makes one), and the phone `kill` checks `knownToken(socket._authToken)` like every other write.
- **CONTEXT**: Any new phone message that changes something needs the pairing check right before it acts, not just the per-socket authorization set.
- **DETECTION**: `grep -n "case 'kill'" -A3 electron/mobile-server.js` and check for `knownToken`.

### Process: 2026-11-08 (phone Tasks)
- **MISTAKE**: In an isolated worktree agent, Bash commands that mention the word git inside a string (a test argument like `main...HEAD`), use shell variables in front of an interpreter (`python3 $S/x.py`), loop, or chain heredocs were refused by the worktree guard before running.
- **FIX**: Put multi-step work in a script file under the scratchpad and run it as one plain `node <file>` or `python3 <file>` with literal paths; keep git calls as their own plain commands.
- **CONTEXT**: Sabotage checks and Codex runs are the usual triggers; `sabotage.mjs` (swap a guard out, run the tests, restore in `finally`) worked as one plain command.
- **DETECTION**: a Bash result starting with "This agent is isolated in the worktree".

### Process: 2026-11-08
- **MISTAKE**: Writing a regex of invisible-character escapes into `shared/short-path.js` and a test through a Bash heredoc. The tool call's JSON decoding turned each backslash-u escape in the command text into the real character, so the source and `electron/__tests__/phone-tasks.test.mjs` ended up with literal zero-width and bidi characters. Raw strings and quoted heredocs do not help: the conversion happens before the shell sees the text.
- **FIX**: Build escapes from code points in the script (`String.fromCharCode(92) + 'u' + hex`), then scan the changed files for invisible characters before committing.
- **CONTEXT**: Invisible characters in source are a review and security hazard (they hide what a regex or test actually matches). The tests still passed, so nothing would have caught it.
- **DETECTION**: `node -e "const s=require('fs').readFileSync(process.argv[1],'utf8');console.log([...s].filter(c=>{const x=c.codePointAt(0);return (x>=0x200b&&x<=0x200f)||(x>=0x202a&&x<=0x202e)||(x>=0x2060&&x<=0x206f)||x===0xfeff||x===0xad||(x>=0xe0000&&x<=0xe007f)}).length)" <file>`

### Build: 2026-11-08
- **MISTAKE**: Fast-forwarded main to feat/phone-settings (built in an agent worktree) and ran the gates in the main checkout: `npm test` and `npm run build:mobile` failed with "Cannot find package '@capacitor/push-notifications'". The worktree had run `npm install` for the new dependency; the main checkout's node_modules never got it.
- **FIX**: After merging a branch that changed package.json or package-lock.json, run `npm install` (then `npx electron-rebuild -f -w better-sqlite3,node-pty`) in the checkout that will release, and re-run the gates before `./release.sh`.
- **CONTEXT**: Agent worktrees have their own node_modules. A release from the main checkout builds with whatever is installed there.
- **DETECTION**: `git diff --name-only HEAD@{1} HEAD -- package.json package-lock.json` after a merge; non-empty means install first.

### Deployment: 2026-11-08 (iOS release script)
- **MISTAKE**: The unattended App Store export used automatic signing with the App Manager API key (`-allowProvisioningUpdates -authenticationKeyPath ...`). It failed with "Cloud signing permission error" plus "Provisioning profile iOS Team Store Provisioning Profile ... doesn't include the Push Notifications capability". Adding `signingCertificate Apple Distribution` to the export options did not change it. The API key cannot use Apple's cloud-managed certificates, so Xcode fell back to its cached Team Store profile, made before push was added to the App ID (App Store Connect lists that profile INVALID).
- **FIX**: Sign the export by hand. `appStoreSigning()` in scripts/ios-release.mjs matches the local Apple Distribution identity to App Store Connect's certificate by SHA-1, picks an ACTIVE IOS_APP_STORE profile that holds it with `aps-environment production`, or POSTs `/v1/profiles` to make one, installs it as `<UUID>.mobileprovision` under `~/Library/Developer/Xcode/UserData/Provisioning Profiles`, and exports with `signingStyle manual`, `signingCertificate <sha1>`, `provisioningProfiles {bundle: uuid}`. A `--no-upload` run then passed `altool --validate-app`.
- **CONTEXT**: A profile holds `<date>` and `<data>` values, so `plutil -convert json` fails on it ("Invalid object in plist for JSON format"). Read it key by key with `plutil -extract <keypath> raw`: dates come back ISO 8601, data base64, arrays as their length.
- **DETECTION**: `grep -n "signingStyle" scripts/ios-release.mjs` should show `manual`. A failing export says `Cloud signing permission error`.

### UI/UX: 2026-11-08 (sidebar tab menu)
- **MISTAKE**: Guarded tab closes with a "closing" set checked at the START of `handleCloseTab`, then awaited a save before killing. Close Others, Cmd+W and the store's bulk closes never consult that set, so one of them could run during the await and the pending close then killed the last tab, which `removeTab` refuses to remove: a visible tab with a dead terminal (Codex sidebar round 2).
- **FIX**: Re-read `useStore.getState().terminalTabs` after the last await in `closeTabNow` and return without killing when the tab is gone or is the only one left. A guard that lives before an await only guards the paths that know about it.
- **CONTEXT**: Any destructive action that awaits (save, checkpoint, confirm) must decide on live state right before it acts.
- **DETECTION**: `grep -n "await" -A6 src/components/Project/TerminalTabBar.jsx | grep -n "terminalKill"`

### Testing: 2026-11-08 (Vite dev harness)
- **MISTAKE**: In a CDP probe, `await import('/src/store/store.js')` returned a DIFFERENT store instance from the app's (its flag read false while the app's was true), because after an HMR update Vite imports that module as `/src/store/store.js?t=<timestamp>`, even after a full page reload.
- **FIX**: Import the URL the page actually loaded: `performance.getEntriesByType('resource').map(e => e.name).filter(n => /\/src\/store\/store\.js/.test(n)).pop()`.
- **CONTEXT**: Any harness that reads app state by importing a module in a Vite dev page.
- **DETECTION**: `grep -rn "import('/src/" <probe scripts>`

### API: 2026-11-09 (dobius-send typed but never submitted)
- **MISTAKE**: `/tabSend` wrote a message in raw 256-char chunks with `\r` straight behind them and answered `ok:true`. Claude Code read the burst as one paste, so the `\r` landed inside it as a newline: a 2.5k multi-line brief sat unsent in the box while the caller was told it went.
- **FIX**: `electron/tab-send.js`: a bracketed paste, then Enter as its own write on a screen read with no output and no person input during the render, then confirm the box emptied. One path for idle and working Claude (a turn can start right after the paste). `ok` means confirmed taken.
- **CONTEXT**: Any code that types into a Claude Code TUI. Never put the Enter in the same write as the text, and never report success from "bytes written".
- **DETECTION**: `grep -rn "writeTerminal([^)]*'\\\\r')\|+ '\\\\r'" electron/`

### API: 2026-11-09 (lsof exit 1 is not "unknown")
- **MISTAKE**: `ttyReaderUnder` treated any lsof non-zero exit as doubt. lsof exits 1 when a listed process exits mid-scan (a Claude tool's shell finishing), so a working Claude read as "not at its prompt" and dobius-send took the raw path.
- **FIX**: On exit 1, use the partial output when every pid missing from it is really gone (kill 0 says ESRCH); an `ferr` / `nFD info error` line on any exit is doubt.
- **CONTEXT**: Any process-tree check run against a busy Claude session.
- **DETECTION**: `grep -n "lsof" electron/bridge-open-main.js`

### Testing: 2026-11-09 (hidden tab text in a harness)
- **MISTAKE**: Reading `.xterm-rows` innerText of a HIDDEN tab gave a garbled, 80-column frame mixing two renders, which looked like a send that never got answered.
- **FIX**: Make the tab visible first (click its `button[draggable="true"]`), then read or screenshot.
- **DETECTION**: a probe that reads `.xterm-rows` without first showing the tab.
### Process - 2026-11-09
- **MISTAKE**: Switched the main checkout from feat/ios-release to main (to merge and release) while three Codex lenses were still reviewing the iOS branch FROM that checkout. They ran `nl scripts/ios-release.mjs` after the switch, got "No such file or directory", and their round 8 verdicts were worthless; the round had to be re-run.
- **FIX**: Run every Codex review from a dedicated worktree of the branch under review (`git worktree add .claude/worktrees/<name> <branch>`, symlink node_modules), never from the main checkout, and never change the branch of a checkout a review or ship-test is using.
- **CONTEXT**: Reviews take 5 to 15 minutes; merges and releases happen in the main checkout in the meantime.
- **DETECTION**: `grep -l "No such file or directory" <scratchpad>/*/r*/[abc].out` after a round; any hit on a reviewed file means re-run it.

### Build - 2026-11-09
- **MISTAKE**: Pointed both `npm_config_userconfig` and `npm_config_globalconfig` at one empty file to stop `~/.npmrc` reaching the iOS build; npm aborted with `double-loading config ... as "global", previously loaded as "user"`.
- **FIX**: Two separate empty files (scripts/ios-release.mjs `noNpmrc()`). Proven with `env -i PATH HOME npm_config_userconfig=<a> npm_config_globalconfig=<b> npm config get node-options` printing `null` while a node-options line sat in the user file.
- **CONTEXT**: Any build step that must ignore the user's npm config.
- **DETECTION**: `grep -n "npm_config_userconfig" scripts/*.mjs`

### API - 2026-11-09
- **MISTAKE**: `scripts/ios-release.mjs` `itemsOf` read `/v1/reviewSubmissions/{id}/items?fields[reviewSubmissionItems]=state,appStoreVersion` and matched items by `relationships.appStoreVersion.data.id`. App Store Connect leaves the `relationships` object out entirely unless the request also has `include=appStoreVersion`, so the 2.2.14 release could never see its own item and stopped with "version 2.2.14 is not in review submission".
- **FIX**: add `include=<relationship>` to any App Store Connect read whose code looks at `relationships.<x>.data`. Proven live with a read-only GET before and after.
- **CONTEXT**: fake-client tests cannot catch this; only a live read can. The builds query already had `include=preReleaseVersion`, which is why that part worked.
- **DETECTION**: `grep -n "relationships?\.\w*?\.data" scripts/ios-release.mjs` and check that each matching request URL has `include=`

### Performance - 2026-11-09
- **MISTAKE**: `loadHistory` and `computeStatsFromHistory` (electron/data-service.js) parsed the WHOLE `~/.claude/history.jsonl` on every call, and the history watcher (watcher-service.js) makes every window call it on every prompt. With 14MB of history and 13+ windows that was ~1GB of heap per prompt; after 18 hours the main process died with SIGTRAP in `StringBytes::Encode -> NewFromTwoByte` (crash report Dobius+-2026-11-09-140341.ips, 2.2.10). Separately `isKnownProject` (main.js) ran `listProjects()` (readdir 1,063 dirs, stat 10,000+ transcripts) on every git:* call and queued ~230 git:status calls six minutes deep.
- **FIX**: electron/history-index.js reads history.jsonl in 1MB chunks once, then only appended bytes, shared by every caller (`singleFlight`). The known-project set is cached 30s with a generation counter. Measured: 1058MB to 2MB peak heap for 14 concurrent loads on the real file, identical output.
- **CONTEXT**: Any main-process read that a broadcast event (watcher, data:updated) fans out to every window multiplies by the window count. The stall watchdog's `in flight at recovery` counts and its heap numbers in error.log are what pointed here; read them first after any crash or "laggy" report.
- **DETECTION**: `grep -nE "parseJsonl\((HISTORY_PATH|[a-zA-Z]+)\)$|readFile\([^)]*'utf-?8'\)" electron/*.js` for whole-file reads, and `grep -n "main.stall" "$HOME/Library/Application Support/dobius-plus/logs/error.log" | tail` for what was in flight.

### Performance - 2026-11-09
- **MISTAKE**: To stop 14 windows each rescanning sessions on every history event, `loadAllSessionsShared` in `electron/main.js` kept a FINISHED scan for 2s and served it to identical asks. Codex then found one stale-answer path per round: Hide in Sessions within 2s, account activation importing transcripts, trashing a transcript in the Files panel. Each fix was another `forgetSharedSessionLoads()` call at one more mutator, and there was always another mutator.
- **FIX**: Share only a scan that is still RUNNING and delete the entry when it settles (`.finally` with an identity check). Duplicate asks during an expensive scan share it, which is when sharing matters; an ask made after any user action starts its own scan. No size cap: entries remove themselves, and a cap that falls back to unshared scans undoes the fan-out under load (Codex round 4). Measured in the harness: six concurrent loads 300ms, one alone 250-600ms.
- **CONTEXT**: Any cross-window cache of a derived answer. A time-to-live cache needs every writer to invalidate it; an in-flight share needs none.
- **DETECTION**: `grep -n "SHARE_MS\|_TTL_MS\|Date.now() - .*\.at <" electron/*.js` and ask, for each hit, which user actions change its inputs.

### Testing - 2026-11-09 (auto-move: which read sees a flipped fake)
- **MISTAKE**: A service test flipped Claude's presence record to idle on the SECOND screen read to simulate "the limit menu went away right before the move", but `tabInfo` reads presence BEFORE the screen, so the move's own check still saw `waiting` and the test failed for the wrong reason. Flipping on the first read then let `moveBlock` (busy/draft) refuse first and hide the auto check.
- **FIX**: Flip at the read the check under test actually consumes (looks===1), and make the other inputs (activity null, box '') neutral so only the check under test can refuse. Sabotage the check to prove the test sees it.
- **CONTEXT**: electron/__tests__/account-headroom-service.test.mjs; any test that changes a fake mid-call.
- **DETECTION**: `grep -n "looks += 1" electron/__tests__/account-headroom-service.test.mjs`

### Architecture - 2026-11-09 (a guard that never changes an outcome)
- **MISTAKE**: Added an auto-move hold keyed on "the fullest window is at 80%+"; it never changed a decision, because 80% used already fails the 20%-left rule. Dead logic that read as safety.
- **FIX**: Removed it. The hold that matters is "seen on its limit menu", held until the five-hour reset (else 5h), when the figures may still read low.
- **CONTEXT**: electron/account-headroom.js AUTO / autoHoldUntil. Before adding a guard, find an input where it flips the result; if none exists, it is not a guard.
- **DETECTION**: sabotage the guard; if no test fails and no input can be built that fails, delete it.

### Testing - 2026-11-09 (throwaway HOME hang, again)
- **MISTAKE**: Launched the packaged harness with a throwaway HOME although NOTES (2026-10-31) says safeStorage then has no keychain. team-main.js initTeam encrypts at boot, the main thread sat in SecItemAdd's keychain-create UI, CDP accepted connections but never answered, and a SecurityAgent dialog appeared on Sam's screen.
- **FIX**: Real HOME plus `DOBIUS_CLAUDE_HOME=1`, `ZDOTDIR=<harness>`, harness profiles and a stand-in that refuses config dirs outside them. If it happens: kill the app by its CDP listener pid and the SecurityAgent started at the same second.
- **CONTEXT**: Any packaged or dev isolated instance since team-main (2.2.0) touches safeStorage on every launch.
- **DETECTION**: `sample <main pid> 1 | grep makeLoginAuthUI`
### Architecture - 2026-11-09 (auto-move: a promise that must survive a relaunch)
- **MISTAKE**: Auto-move kept its cooldowns and holds in memory only (`autoTabs`, `holds` in `electron/account-headroom-service.js`). Restored tabs keep their ids and pins, so quitting and relaunching within 15 minutes let the same tab move again, back into the account it had just left on its limit (Codex round 5).
- **FIX**: Persist anything that backs a "never twice" or "never into X" promise (`<userData>/auto-move.json`, loaded on the first tick, saved after a tick that changed it, every loaded value validated and bounded). Ship-tested by a real relaunch of the packaged build.
- **CONTEXT**: Applies to any rate limit, cooldown or hold keyed by an id that outlives the process (tab ids, project paths, logins).
- **DETECTION**: `grep -n "new Map()" electron/*-service.js` and ask, for each, whether a relaunch resetting it breaks a promise the UI makes.

### Process - 2026-11-09
- **MISTAKE**: Posted the "shipped in 2.2.16" comment on Brett's Asana card 1220332151377656 with `mcp__claude_ai_Asana__add_comment`. The claude.ai Asana connector in this profile is signed in as **Bryan**, so the comment (story 1220368609105715) went out under Bryan's name, while the screenshots (attached with `~/.claude/scripts/asana-attach.sh`, which uses `$ASANA_PAT`) went out as Sam.
- **FIX**: Write to Asana only through `$ASANA_PAT` (Sam): `asana-attach.sh`, `asana-comment.sh`, or a urllib POST to `/tasks/<gid>/stories`. Read with anything, write as Sam. Before any connector write, check `get_me` names Sam.
- **CONTEXT**: Every outbound Asana comment is in Sam's name and voice. A comment under Bryan's name tells a stakeholder that Bryan did the work.
- **DETECTION**: `python3 -c "import urllib.request,json,os;r=urllib.request.Request('https://app.asana.com/api/1.0/users/me',headers={'Authorization':'Bearer '+os.environ['ASANA_PAT']});print(json.load(urllib.request.urlopen(r))['data']['name'])"` must print Sam Nihalani; the claude.ai connector's get_me does not.


### Architecture - 2026-11-09 (a second function with the same name silently wins)
- **MISTAKE**: Added `function notifyHeld(names, note, state)` inside `createTeamService` (electron/team-service.js) while a handoff `function notifyHeld(to, note)` already existed further down the same closure. Function declarations hoist and the LAST one wins, so every new call went to the handoff notifier and raised a "Team request not handed over" toast instead. `node --check` passed; only the new service test (events showed `handoff-held`) caught it.
- **FIX**: Renamed the new one `notifyInHeld`. Before adding a function to a large closure, grep the file for the name.
- **CONTEXT**: team-service.js is ~1000 lines in one closure; any long factory function has the same trap. No linter here flags duplicate declarations.
- **DETECTION**: `grep -oE "^  function [A-Za-z0-9_]+" electron/team-service.js | sort | uniq -d` (prints any duplicate, should print nothing).

### Testing - 2026-11-10 (test temp folders were never deleted)
- **MISTAKE**: Tests called `fs.mkdtempSync(path.join(os.tmpdir(), 'dobius-...'))` without removing the folder. account-headroom-service.test.mjs left ~108 folders per run and team-service.test.mjs ~155; after hundreds of runs (gates, Codex reviews, worktrees) the user temp dir held 100,593 dobius-* test entries (130k entries total) while swap was near full.
- **FIX**: `npm test` now runs under `scripts/test-tmp.mjs`, which points TMPDIR/TMP/TEMP at one folder per run, deletes it when the run ends, and sweeps folders left by killed runs. New tests that make temp folders use `tmpDir(prefix)` from `electron/__tests__/tmp.mjs`, which removes them on exit, so a file run on its own leaves nothing either.
- **CONTEXT**: Anything a test writes to os.tmpdir() outlives the run unless removed. Running a single file with `node --test` bypasses the npm wrapper.
- **DETECTION**: `grep -rn "mkdtempSync(path.join(os.tmpdir()" electron/__tests__ shared/__tests__ | grep -v tmp.mjs` (new uses should go through tmpDir), and `ls "$(getconf DARWIN_USER_TEMP_DIR)" | grep -c '^dobius-'` should stay near zero after `npm test`.

### Deployment - 2026-11-10 (release preflight aborted by a scratch file)
- **MISTAKE**: Started `./release.sh patch` in the background, then wrote `scratch-evidence.mjs` into the repo root for a harness screenshot while its preflight tests ran. Preflight aborted with "the tree changed while the tests ran", and the release had to be run again (nothing was published).
- **FIX**: While release.sh runs, write nothing inside the checkout. Harness drivers that need the repo's playwright-core go in the scratchpad and import `<repo>/node_modules/playwright-core/index.mjs` by absolute path.
- **CONTEXT**: Any write under the repo during the release (scratch scripts, LESSONS edits, dist-shiptest builds) trips the same guard.
- **DETECTION**: `git status --short` must print nothing before AND during `./release.sh`.

### Architecture - 2026-11-10 (a new resume path skipped the session claim)
- **MISTAKE**: The snooze return started `claude --resume <id>` through terminal:create's `launch.resume` without `claimSessionResume`. If the session had been resumed elsewhere while the tab was snoozed, two Claudes would run on one transcript. Both independent review lenses found it.
- **FIX**: terminal:create now claims the session before createTerminal (refused: plain shell; window gone or spawn failed: release). Every path that starts `claude --resume` must go through `claimSessionResume`.
- **CONTEXT**: History, auto-resume, the phone and account moves all claim; a new resume path is easy to add without it because nothing fails visibly.
- **DETECTION**: `grep -rn "resume" electron/main.js | grep -n "createTerminal"` and check each call site has a `claimSessionResume` before it.

### Testing - 2026-11-10 (harness teardown by broad pkill is blocked)
- **MISTAKE**: `pkill -f "node_modules/electron/..."` to stop the snooze harness was refused by the auto-mode classifier as interfering with other workloads (it could match the live app or other harnesses).
- **FIX**: Find the harness PIDs (`pgrep -f` candidates), keep only those whose env names the harness userData (`ps -E -p $p -o command= | grep -q <harness>/ud`), and kill those by PID.
- **CONTEXT**: Same reason as "never pkill -f vite" in NOTES: patterns match more than the harness.
- **DETECTION**: never `pkill -f` in a harness teardown; `grep -n "pkill -f" scratchpad scripts` should find none.

### Build: 2026-11-10
- **MISTAKE**: `electron/project-board.js` `oneLine` had raw U+2028/U+2029 inside a regex character class. They are JS line terminators, so the module failed to parse ("Invalid regular expression: missing /"). `node --check` was run on main.js but not on the new file, and nothing imported it until its test.
- **FIX**: Write the two separators as escapes inside regexes; `node --check` every new file before wiring it in.
- **CONTEXT**: Any sanitizer that strips line/paragraph separators is at risk when pasted from a tool that renders the characters.
- **DETECTION**: `grep -rnP '\x{2028}|\x{2029}' electron shared src`

### Performance: 2026-11-10
- **MISTAKE**: The first `dobius-project brief` read the hook's stdin with `head -c 65536`, which blocks until EOF. A hook (or a manual run) with an open stdin would hold every prompt until the 5 s hook timeout.
- **FIX**: Read line by line with `read -r -t 1` and stop at the first timeout or EOF.
- **CONTEXT**: Anything in UserPromptSubmit runs on every prompt in every session; its worst case is the prompt latency.
- **DETECTION**: `grep -n "head -c" electron/*cli*.js electron/voice-bridge.js`

### UI/UX: 2026-11-10
- **MISTAKE**: Split view's right pane never took typing (Sam: "split view doesnt allow me to inout into the window on the right hand side but grid view does"). A "defensive guard" effect in `ProjectView.jsx` moved `activeTabId` off `splitTabId` whenever they matched, so a click on the right pane (TerminalPane `activatePane` on mousedown) was undone a frame later and the left pane's auto-focus took the keyboard back. Grid has no such guard, which is why it worked.
- **FIX**: The right pane may be the active tab. The left pane is `splitPrimaryOf()` in `src/lib/tab-unread.js` (active tab, else `splitPrimaryTabId`, else the first other tab), kept by `setActiveTab` / `setSplitTab` and the sync effect. Proven in the harness by typing `echo $DOBIUS_TAB_ID | tee <file>` with the real keyboard after a click on each half, and by running the same probe against the old file (input went to the left tab).
- **CONTEXT**: A guard that "fixes" a layout collision by changing focus state fights every click on the thing it guards. Fix the layout (remember the other pane), not the user's selection.
- **DETECTION**: `grep -n "setActiveTab" src/components/Project/ProjectView.jsx` (no effect there should move the active tab off a pane the user can click)

### Architecture: 2026-11-10
- **MISTAKE**: The project board's orphan clock was first a `goneAt` field saved on each item. A stamp left from an earlier absence skipped the day of grace, setting it counted as a board change (every session got the brief again), and it only advanced on board changes, so a quiet project kept orphans for weeks.
- **FIX**: Keep "first seen gone" in memory (`goneSince` in `electron/project-board.js`), update it on every command including the per-prompt brief (`sweep`), drop on the first command after the day. A relaunch restarts every clock, which is the safe direction.
- **CONTEXT**: Bookkeeping nobody reads must not live in the persisted, change-detected state, or it causes saves, version bumps and broadcasts.
- **DETECTION**: `grep -n "goneAt" electron/project-board.js` (only the load-time strip should remain)

### Process: 2026-11-10
- **MISTAKE**: 2.2.23 shipped reviewed only by Claude subagents because "Codex is out until Nov 16" was carried through a context summary. When run, Codex found 5 High findings in the shipped diff (a planted `json.py` loaded by `python3 -c` in the generated CLI, a raw `tell` body reaching another Claude as markup, phone voice writing control bytes, a pin taken through a folder named like an extra-window id, realOf continuations piling up on a dead mount).
- **FIX**: Probe Codex (`echo "Reply with exactly: ok" | codex exec ...`) before every review gate; never trust an earlier "unavailable". Shipped the fixes as 2.2.24 after three Codex rounds.
- **CONTEXT**: Limits reset and logins differ; the probe costs about 500 tokens.
- **DETECTION**: before any release, `grep -c "codex exec" <this session's commands>`; zero means the gate was skipped.

### Security: 2026-11-10
- **MISTAKE**: Every generated `dobius-*` script ran `python3 -c` from the caller's folder, so a `json.py` in a project folder ran on `import json`. Fixing only `dobius-project` left 28 sibling calls (dobius-send, dobius-tab, dobius-team, dobius-open and the Conductor's) exposed. `-I` also drops `PYTHONIOENCODING`.
- **FIX**: `python3 -I -c` everywhere, and `sys.stdout.reconfigure(encoding="utf-8")` where output may be non-ASCII.
- **CONTEXT**: A fix for one caller of a pattern must sweep all callers (Codex found the siblings on the next round).
- **DETECTION**: `grep -n "python3 -c " electron/*.js` must print nothing.

### Security: 2026-11-10
- **MISTAKE**: Text from a tab or the phone reached terminals through raw `writeTerminal(... + '\r')` in `/handoff`, `/voice/intent` direct mode and `/tabSend`'s startup fallback. A carriage return in the text answers an open permission dialog; an `ESC [201~` ends a bracketed paste.
- **FIX**: All of them go through `sendToTab` (tab-send.js strips controls with `stripControls`, then every draft/dialog/typing guard), or refuse with 503 until it exists. Voice transcripts go through `voiceLine`.
- **CONTEXT**: Any new route that types into a tab must use sendToTab, never writeTerminal.
- **DETECTION**: `grep -n "writeTerminal(.*'\\\\r')" electron/voice-bridge.js electron/mobile-server.js`

### Architecture: 2026-11-10
- **MISTAKE**: Snooze parking for project board work went through three designs in review: a 60 s "snoozing" mark (claims dropped after a day when the tab came back with a new id), then an explicit `adopt` on resume (missed History resumes, failed saves, and a snooze taken back before the kill), then a lazy follow that let the per-prompt brief drop work on a stale session map.
- **FIX**: Work is live while its tab is alive, its session is snoozed, or its session runs in another live tab (looked up only while some open work's tab is gone); it follows the session on the next command; an orphan is dropped only by a change that just awaited its own lookup (never the brief's synchronous path).
- **CONTEXT**: State read by one path and written by another (snooze add, kill, create, History resume) needs a rule that holds for every path, not a hook on each.
- **DETECTION**: `grep -n "dropOrphans" electron/project-board.js`

### Security: 2026-11-10
- **MISTAKE**: Fixing the raw `writeTerminal(text + '\r')` in one route (/tabSend, then /handoff, then phone voice) left the same shape in its siblings: the Voice Conductor route, `/voice/intent` direct mode, scheduled-tasks.js, imessage-bridge.js, auto-mode.js and agent-spawner's first prompt. Each was found by a later Codex round, one at a time.
- **FIX**: Every "type a message into a tab" goes through `sendViaTabSend(tabId, text, { claudeOnly: true })` (voice-bridge.js to tab-send.js). A retrying caller retries only when the reply has no `typed: true`.
- **CONTEXT**: A raw Enter answers whatever dialog is open (a spoken "1" approves a permission prompt), and a typed-but-unconfirmed send retried blindly submits twice.
- **DETECTION**: `grep -rn "writeTerminal(.*'\\\\r')" electron/*.js` (only chat-service's guarded submit should remain)

### Testing: 2026-11-10
- **MISTAKE**: A board test counted reopened items by an id prefix. Board ids are random, so the live claim's id sometimes started with the same letter and the test failed about one run in six.
- **FIX**: Assert on text the test controls (task names, tab labels), never on a generated id.
- **CONTEXT**: Module mocks work here with `node --experimental-test-module-mocks` (Node 26); `tab-context-clear.test.mjs` tests resolveSessionForTab that way without real processes.
- **DETECTION**: `grep -n "startsWith('- \[\|\^- \\\[" electron/__tests__/*.test.mjs`

### API: 2026-11-11
- **MISTAKE**: Passed `liveTabIdFromPrinted(key, value, terminals = null)` straight to `JSON.parse(text, reviver)` in `electron/voice-bridge.js` readJsonBody. JSON.parse calls a reviver with a third (context) argument, so `terminals` became that object and `.filter` threw: every request with a printed tab id answered 400. The unit test passed because it called the helper directly with an array.
- **FIX**: Wrap it, `JSON.parse(text, (k, v) => liveTabIdFromPrinted(k, v))`, and test through readJsonBody itself (a fake EventEmitter request).
- **CONTEXT**: Any callback with an optional extra parameter is unsafe to hand to a built-in that passes more arguments (reviver, Array.map's index, replace's offset).
- **DETECTION**: `grep -rnE "JSON\.parse\([^,]+, [a-zA-Z]+\)" electron/`

### UI/UX: 2026-11-11
- **MISTAKE**: BrowserPane activated its tab only on the `<webview>` focus event. A freshly opened browser tab fires none while its page starts, so clicking it in split view left the terminal active and Cmd+W closed the terminal. Unit tests and an older browser tab both looked fine; only the harness run on a NEW browser tab showed it.
- **FIX**: Also watch document `focusout` (capture) and window `blur`, then on the next tick check `document.activeElement === webview`.
- **CONTEXT**: Ship-test the first seconds of a new pane, not only a settled one.
- **DETECTION**: `grep -n "addEventListener('focus'" src/components/Project/BrowserPane.jsx`

### Testing: 2026-11-11
- **MISTAKE**: Sabotage-checked `if (!a || b || c) return;` by turning it into `if (false && b || c) return;`. Operator precedence kept `c` live, the test still passed, and the sabotage proved nothing.
- **FIX**: Sabotage by removing the whole guard (`void now;`), then confirm the test fails.
- **CONTEXT**: A sabotage that does not disable the guard completely is not a check of the test.
- **DETECTION**: read the sabotaged line back before running the test.

### Git: 2026-11-11
- **MISTAKE**: Ran `git stash -q && ...; git stash pop` to lint a baseline while new test files were staged with `git add -N`. The stash push FAILED ("not uptodate. Cannot merge"), so the pop popped an OLD unrelated stash (`pre-release-untracked-ios`); it only survived because its untracked files already existed.
- **FIX**: Never chain `git stash pop` after a stash that may not have happened. For a baseline, use `git worktree add` or `git show HEAD:<file>`, never the stash.
- **CONTEXT**: Intent-to-add entries make `git stash` refuse; an `&&` chain still reaches a later `;` pop.
- **DETECTION**: `git stash list | head -3` before and after anything that stashes.

### Testing: 2026-11-11
- **MISTAKE**: Prompts for Codex built with an unquoted heredoc (`<<EOF`) ran every backticked word (`d:`, `state`) as a shell command, and the harness's unclean teardown left a whisper-server orphaned (parent 1) each run.
- **FIX**: Always `<<'EOF'` for prompt text. Whisper-servers Dobius starts are recorded in `<userData>/whisper-servers.json` and reaped by record (pid + start time + secret request path), never by matching ps text, which a model path can spell.
- **CONTEXT**: Codex broke two text-matching reapers in a row; only a record of what we started proves ownership.
- **DETECTION**: `pgrep -f "whisper-server.*--request-path /dobius-"` then `ps -o ppid=` after a harness run.

### Deployment: 2026-11-11
- **MISTAKE**: The 2.2.25 iOS step uploaded build 15, Apple processed it, then submit said "no processed build of ours newer than the live one: nothing to submit". Apple dated the build 19m50s after the upload finished; `inUploadWindow` (scripts/lib/ios-release-plan.mjs) only allowed `UPLOAD_LATE_MS` = 10 minutes, so `buildOfTag` refused the build the run itself had bound.
- **FIX**: `UPLOAD_LATE_MS` is 60 minutes. The tag is already pinned to the build's App Store Connect id through altool's delivery id; the date window is a second check. Test covers 20 minutes late (ours) and over an hour (not).
- **CONTEXT**: When the iOS step says "nothing to submit" right after "build N processed", compare `node scripts/ios-release.mjs status` upload dates with the tag's `uploaded-before`, then `node scripts/ios-release.mjs submit --dry-run`.
- **DETECTION**: `git for-each-ref --format='%(refname:short) %(contents:subject)' 'refs/tags/ios-*' | tail -2` vs the build's date in `node scripts/ios-release.mjs status`

### Process: 2026-11-11
- **MISTAKE**: Writing `\u2014` and `\u2028` regex escapes into a file through Write or a heredoc: the tool input is JSON-decoded first, so the em-dash hook saw a real U+2014 and blocked the write, and the U+2028 escape landed as a raw line separator that ended the regex literal (`SyntaxError: missing /`).
- **FIX**: Build such characters at runtime: `String.fromCharCode(0x2013, 0x2014)` inside `new RegExp(...)` (electron/whats-new-notes.js).
- **CONTEXT**: Any source that must mention a dash, separator or bidi character.
- **DETECTION**: `LC_ALL=C grep -rn $'\xe2\x80[\xa8\xa9]' electron src shared`

### Testing: 2026-11-11
- **MISTAKE**: Sabotage checks that replaced a guard with an EMPTY string could not be reversed by the same find-and-replace (count of "" is never 1), so two sabotaged guards stayed in the untracked files and leaked into the next sabotage run.
- **FIX**: Always sabotage with a unique marker (`/*SAB1*/`), restore by replacing the marker, then `grep -c SAB <file>` must print 0.
- **CONTEXT**: Untracked files cannot be restored with git, so the marker is the only way back.
- **DETECTION**: `grep -rn "SAB[0-9]*\*/" electron src scripts`

### Testing: 2026-11-11
- **MISTAKE**: The What's new ship-test waited 45s for a popup that never came: main sends it only to `BrowserWindow.getFocusedWindow()`, and the harness window was not natively focused (CDP makes `document.hasFocus()` true, which says nothing about native focus).
- **FIX**: Bring the harness to the front BY PID: `osascript -e 'tell application "System Events" to set frontmost of (first process whose unix id is <CDP listener pid>) to true'`. Never by the name "Electron".
- **CONTEXT**: Anything main gates on native focus (What's new, getFocusedWindow callers).
- **DETECTION**: `grep -rn "getFocusedWindow" electron/*.js`

### Architecture: 2026-11-11
- **MISTAKE**: dobius-send and team delivery judged a tab's prompt from main's rebuilt screen (the last 256KB of PTY output replayed through @xterm/headless). Claude repaints only what changed, so on a tab idle in a /loop for hours the prompt box edges were drawn before the tail began: `promptBoxText` returned null, sends were refused "not at its prompt" and team messages sat held 4 to 18 hours. Clicking the tab made Claude repaint, which is why it "fixed itself".
- **FIX**: When the tail shows no box, ask the owning window's own xterm (it received every byte) for its screen: `electron/window-screen.js`, answered in `useTerminal.js` inside `term.write('', cb)` so the answer includes all earlier output, with the per-row facts from `shared/screen-rows.js` (dim ghost suggestions are not typed text).
- **CONTEXT**: Any check that reads a long-lived tab's screen from a bounded tail. A tail is only a screen if it holds a complete frame.
- **DETECTION**: `grep -rn "renderScreenLines(" electron/*.js` and check each caller has a fallback for a null box.

### Testing: 2026-11-11
- **MISTAKE**: A sabotage check of the tab-send retry fix kept passing: the fix had two independent halves (keep the record before submit, re-set it after), either one sufficient, so removing one proved nothing. Earlier the same test also passed because it failed at the FIRST claudeRunning check, before reaching the path.
- **FIX**: Sabotage every independent half together, and assert the test reached the path (a call counter) before trusting a pass.
- **DETECTION**: when a sabotage run still passes, grep the fix for a second write of the same state.

### Architecture - 2026-11-11
- **MISTAKE**: After a restart about 20 Claude sessions came back as bare shells. Auto-resume never tried them: their `lastRunningAt` stamps were already 0 at launch (`diag.resume: ... no session was running here at the last quit`; config.json.pre-update-2.2.25.bak showed 13 stamped, the rest ZERO). Two writers cleared them: the 15 s session capture read a failed ps/pgrep (1 s timeouts on a loaded Mac) as "Claude stopped" because `getTerminalClaudeInfo` returns null for both, and `stopSessionTabCapture` cleared only the timer, so a tick already in flight kept probing after the quit's Ctrl+C and zeroed the stamps right before the restart.
- **FIX**: `getTerminalClaudeInfo(id, { unknown: true })` returns `CLAUDE_UNKNOWN` on a failed check; the capture tick and the quit reconcile leave those tabs untouched. The tick is single-flight and carries a generation that `stopSessionTabCapture` bumps; every write checks `current()` (same gen, not quitting, not quitting for update). The launch pass now logs one `diag.resume: launch:` summary plus every per-tab outcome.
- **CONTEXT**: Any "tabs did not come back after a restart" report: read `diag.resume` lines in error.log and the `config.json.pre-update-*.bak` stamps before theorising. A Mac's own zsh keeps typeahead (tested at 0 to 1 s), so "keys lost" needs that Mac's log.
- **DETECTION**: `grep -n "getTerminalClaudeInfo(t.id" electron/main.js` (every capture/reconcile call must pass `{ unknown: true }`)

### Architecture: 2026-11-11
- **MISTAKE**: The first fix for lost running stamps (PR 7) kept a stamp whenever a check "could not tell", with no limit. Codex: a person who stops Claude while every check is timing out keeps the stamp, and the restart brings back a session they ended.
- **FIX**: "Could not tell" is recorded (`uncertainSince` on the link, set at the first failed check, cleared by a confirmed check or a clear) and auto-resume trusts an uncertain stamp only if it was uncertain for under 2 minutes at the quit (`pickLaunchSessions`). The window is measured to the quit only when that quit came after the uncertainty began, else to the relaunch (a crash). A failed check is never decided from the foreground program's name (a shell in front can be a child of an `exec claude` root); a PTY root or child that ps reports gone (exit 1) is "no Claude". A child that vanished between pgrep and ps (ps exit 1) is skipped, not a failed check.
- **CONTEXT**: Any state that "preserves on uncertainty" needs an expiry or a record of when the uncertainty began, or a long outage turns into a silent yes.
- **DETECTION**: `grep -n "CLAUDE_UNKNOWN\|uncertainSince" electron/*.js`

### Performance: 2026-11-11
- **MISTAKE**: Each Codex round on PR 7 found another spelling of "a shell command that starts Claude", and each fix widened one regex (`STARTS_CLAUDE_RE` in electron/tab-send.js). Overlapping prefix alternatives (`env -S ...`, `VAR=value`, option-with-value groups) made it backtrack exponentially: a 197-character message took over 12 s, synchronously, in the main process.
- **FIX**: A linear scanner (`startsClaude`: a hand-written word splitter plus a loop over prefix words), a 2000-character cap, and a test that feeds inputs built to be slow with a time budget.
- **CONTEXT**: Any regex run on user or remote input in the main process must not nest quantified groups that can match the same text. Once a pattern grows past one or two alternations, write a scanner.
- **DETECTION**: `grep -nE "\(\?:[^)]*\\\\s\+[^)]*\)\*" electron/*.js`

### Release: 2026-11-11
- **MISTAKE**: The v2.2.27 release published with Mac files only. Its Windows CI run (release event) sat queued for 4+ hours with no job, so every Windows install (Jacob on 2.2.5) hit a 404 on latest.yml and could not update.
- **FIX**: After every release, confirm the Windows run started and that `latest.yml` and `Dobius-Plus-Setup-<v>.exe` are on the release (`gh release view v<v> --json assets`). A run stuck in the queue is cancelled and re-run (Sam runs it; the classifier blocks `gh run cancel` from a session).
- **CONTEXT**: Windows users only update from a release that carries latest.yml; a release without it leaves them on whatever they have.
- **DETECTION**: `gh release view "v$(node -p 'require(\"./package.json\").version')" --json assets --jq '[.assets[].name]|index("latest.yml")'`

### Testing: 2026-11-11
- **MISTAKE**: Appended a new check to the end of `electron/__tests__/resume-uncertain.test.mjs`, which ends with `process.exit(0)`. The block never ran and the suite still passed; a sabotage run printed no failure, which is how it showed up.
- **FIX**: Insert new checks above the file's `process.exit(0)`, and confirm the new PASS line prints before trusting a green run.
- **CONTEXT**: Script-style test files (not `node --test`) in this repo often end with an explicit exit to stop open handles; anything appended after it is dead.
- **DETECTION**: `grep -n "process.exit(0)" electron/__tests__/*.mjs` then check nothing but closing braces follows it.
### Performance: 2026-11-11
- **MISTAKE**: Chased the live app's 40 to 50% main-process CPU (37 tabs) with guesses and a 12-tab stand-in harness. The two suspects (phone spinner renders, context reads) measured cheap, and the harness idled at 7%: the cost depends on the real tabs, windows and transcripts. macOS `sample` only showed "JS timers" (no JIT symbols), and attaching an inspector to the live app is unsafe (SIGUSR1 may terminate an Electron main without a handler, killing every tab).
- **FIX**: Measure in the real app: POST /perfProfile (electron/perf-profile.js) profiles the main process from inside via node:inspector Session, no flag, no port, no restart. Run it under the real load and read topApp before changing code.
- **CONTEXT**: Any "Dobius is laggy / busy" report. Also: a smaller strip window for claudeTuiPresent was dropped after Codex showed a cut inside a long OSC title or column state changes the answer; cache unchanged buffers instead of reading less.
- **DETECTION**: `grep -n "perfProfile" electron/voice-bridge.js docs/bridge-perf-profile.md`

### Performance: 2026-11-12
- **MISTAKE**: After PR 6's unchanged-buffer cache, `claudeTuiPresent` still stripped up to 256KB of every CHANGED tab each second to read 4KB of visible text: 23.4 of 27.5 busy percent of main on the live 46-tab app. Windowing it (PR 9) took four Codex rounds because `stripAnsi` itself had two old worst cases the full strip hid by luck: every OSC searched the rest of the string for an ST (256KB of `ESC ] BEL` blocked main ~30s, in released builds too), and cursor motion expands 3 bytes into 401 characters (35M characters for 256KB of `ESC[B`). Then column sums past 2^53 drifted between per-character and per-run addition.
- **FIX**: `tuiVisibleTail` strips 16KB, 64KB, then the rest, each window cut right after a raw newline no ESC precedes (stripAnsi is at column 0 and outside every escape there), search capped at 64 tries. `stripAnsi` caches the next BEL/ST position, has a tail mode (pieces list, cached pads, plain-text runs) whose cost follows the input, and clamps columns at 1e9. Equivalence tests against the full strip on real fixtures and 20000 random strings, plus time-budget tests for each pathological buffer.
- **CONTEXT**: This partly supersedes the 2026-11-11 note that a smaller window "changes the answer": cut at a newline boundary it does not, except an OSC/DCS payload holding a raw newline (accepted). Any scanner that searches ahead with indexOf per token is quadratic on a run of unterminated tokens; any "expand" step needs an output bound.
- **DETECTION**: `grep -n "indexOf(" electron/*.js shared/*.js | grep -v "from)"` and check each one inside a loop for a cached or bounded search.

### UI/UX: 2026-11-12
- **MISTAKE**: The What's new dialog (`src/components/shared/WhatsNew.jsx`) is a flex column with `maxHeight` and `overflow: hidden`, and its scrolling body had only `overflowY: auto`. A flex child's default `min-height: auto` keeps it at its content height, so a long list pushed the Continue button out of the clipped box instead of scrolling. It fit with 3 versions and broke at 10.
- **FIX**: The scrolling child gets `flex: 1 1 auto; min-height: 0`, and fixed rows (header, footer) get `flex-shrink: 0`. Ship-test with the longest content, not the usual.
- **CONTEXT**: Every dialog or panel built as a column with a scrolling middle.
- **DETECTION**: `grep -rn "overflowY: 'auto'" src | grep -v minHeight`

### API - 2026-11-13
- **MISTAKE**: The phone server turned phones away with no record: a wrong Host got a bare 421 and a WebSocket with an unpaired key closed 4003, neither logged. Sam's phone reached this Mac (seen with lsof on :8420) and was dropped, and nothing on the Mac said why.
- **FIX**: `noteRefusal` in electron/mobile-server.js writes `diag.phone: refused <reason> from <ip>` (Host name sanitized, never a token), once a minute per reason and address, 64 remembered. diag.* is never sent to the error reporter.
- **CONTEXT**: Any server that refuses a client must say so somewhere the owner can read, or "it will not connect" cannot be diagnosed. Read `<userData>/logs/error.log` for diag.phone first when a phone will not connect.
- **DETECTION**: `grep -n "status(4[0-9][0-9]).end()\|close(40[0-9][0-9]" electron/mobile-server.js` and check each has a noteRefusal next to it.

### UI/UX - 2026-11-13
- **MISTAKE**: A `<code>` inside phone chat picked up `.chat-content p code` styling (border, padding) over a new single-class rule, drawing a box inside the command box.
- **FIX**: Use a `<span>` for text that should not look like inline code; do not fight the chat's code styles with specificity.
- **CONTEXT**: mobile/styles.css styles `code` under `.chat-content p` and `li`; anything rendered through markdown inherits it.
- **DETECTION**: `grep -n "chat-content p code" mobile/styles.css`

### Architecture - 2026-11-13
- **MISTAKE**: Phone chat command boxes were first built by rewriting the reply's markdown TEXT (regex per line, inserting a fenced block) before react-markdown parsed it. Three Codex rounds on PR 10 found 12 ways a line that looked like `! cmd` was really part of something else (fences of other lengths, table rows, quote and list lazy continuations, setext headings, multi-line code spans, links, emphasis, escapes, a reply's own ```dobius-cmd fence).
- **FIX**: mobile/command-blocks.js is a remark plugin: it splits only a top-level paragraph, only at a line whose rendered text equals its source line, and emits a `dobius-cmd` element a reply cannot produce itself. The parser decides structure; the plugin never guesses it.
- **CONTEXT**: Any feature that changes how part of a markdown reply renders must work on the parsed tree (remark/rehype plugin or a component override), never by editing the text first. Markdown structure cannot be recovered line by line.
- **DETECTION**: `grep -rn "ReactMarkdown[^>]*>{[a-zA-Z]*(" src mobile` (a function call wrapping the markdown text before it is parsed)

### Architecture - 2026-11-14
- **MISTAKE**: After a launch that typed 33 resumes, a quit and relaunch brought back only 11. The 15 s capture tick (main.js `setupSessionTabCapture`) zeroed `lastRunningAt` for every tab showing no Claude, including tabs whose launch resume was still queued behind the stagger; nothing re-stamped them before the quit, and the quit-time check (`finalReconcile`) probed tabs one by one inside a 2 s budget, so it reached only the first windows. The next launch read zero and logged "no session was running here at the last quit" for 28 tabs.
- **FIX**: `resumeOwedFor(tabId)` in auto-resume.js names the session a launch resume is still on its way to (undecided, preparing, queued, or typed and not yet seen, bounded at 10 min); the capture tick and the quit check skip the clear for it. The quit check probes 6 tabs at a time and logs how many it reached. Zero is NOT treated as "running": that would bring back sessions the person stopped on purpose.
- **CONTEXT**: Any check that reads "no Claude in this tab" as "the session stopped" must exclude a resume this app itself has not finished starting. Anything bounded by a deadline at quit must say in the log how far it got.
- **DETECTION**: `grep -n "clearSessionTabRunning(" electron/main.js` (every call that reads "no Claude seen" should be gated by `resumeOwedFor`; the closed-tab clear is deliberate and stays ungated)

### Testing - 2026-11-14
- **MISTAKE**: `electron/__tests__/claude-live.test.mjs` group 12 held stripAnsi plus claudeTuiPresent to 300ms of WALL time. At load 25 on 18 cores the current code took 302 and 326ms (best of 3), and `release.sh`'s preflight (`npm test >/dev/null`, so the failure is hidden) aborted 2.2.32 twice with nothing wrong. Scaling the budget by load average was the next try; Codex showed it admits the regression once the load drops (load average lags). A CPU bound on stripAnsi alone then missed a caller-side regression (claudeTuiPresent dropping the tail argument), which costs memory far more than CPU (1.8x CPU for ~35M extra characters).
- **FIX**: process.cpuUsage(), fastest of three, a fixed bound only where the gap is wide (stripAnsi: 70 to 150ms now vs 450 to 500ms old), a ratio against a function measured in the same run where it is narrow (claudeTuiPresent under 1.5x stripAnsi), and a source check for the structural property (every stripAnsi call in mobile-server.js passes TUI_TAIL).
- **CONTEXT**: Any perf guard that runs in the release preflight on this Mac must not use wall time. Sabotage-check each bound against the exact regression it guards, inside the real test run (the same bound measured 3.5x standalone and 1.8x in-test).
- **DETECTION**: `grep -rn "Date.now() - t0\|performance.now() - " electron/__tests__ | grep -i "assert"`

### Testing - 2026-11-14
- **MISTAKE**: A source check in `electron/__tests__/held-settled.test.mjs` sliced `fire` from `indexOf('const release = slot.release;')`. Round 22 changed that line, `indexOf` returned -1, `slice(-1)` kept one character, and every assertion on the slice (no bare giveUp, every return releases the gate) passed on nothing. It surfaced only because a new regex on the same slice failed.
- **FIX**: Assert the marker was found (`at > 0`) and that the slice has a plausible length before asserting anything about its contents. Sabotage the exact line each assertion guards, after every edit to the code under test, not only when the test is written.
- **CONTEXT**: Source-pattern tests are only as good as their anchors. A `str.slice(str.indexOf(x))` with a missing `x` silently becomes the last character, and "no match of a forbidden pattern" checks then pass vacuously.
- **DETECTION**: `grep -n "slice(.*indexOf(" electron/__tests__/*.mjs` (each should be followed by an assertion that the index is not -1)

### Dependencies - 2026-11-14
- **MISTAKE**: After `npm install -D @anthropic-ai/claude-agent-sdk` in the phone worktree, `npm test` died in commit-log's neighbour suite with `Error: posix_spawnp failed.` from node-pty's `unixTerminal.js`. The install had reinstalled node-pty: `build/Release` (made by electron-rebuild) was gone and the prebuilt `spawn-helper` had no execute bit.
- **FIX**: `npx electron-rebuild` after ANY npm install or uninstall, before running tests or the app (the project CLAUDE.md says so for native modules; this is what skipping it looks like).
- **CONTEXT**: The error names neither the install nor node-pty's helper, so it reads like a test bug. terminal-manager.js repairs the helper's mode at app start, but only for `build/Release`, not for the test runs.
- **DETECTION**: `ls -la node_modules/node-pty/build/Release/spawn-helper` (missing or not -rwx means rebuild)

### Dependencies - 2026-11-14
- **MISTAKE**: The SDK was installed with `npm install --omit=optional` to keep its platform binaries out. That also removed `@rollup/rollup-darwin-arm64`, so `npm run build` and `npm run build:mobile` (Vite) failed with `Cannot find module @rollup/rollup-darwin-arm64` hours later.
- **FIX**: `npm install --no-save --ignore-scripts @rollup/rollup-darwin-arm64@<rollup's own version>` restores only that package. Better: never install with `--omit=optional` in a checkout that builds; the SDK being a devDependency already keeps it out of the app.
- **CONTEXT**: Vite, esbuild and Tailwind all load per-platform native binaries that npm marks optional. The failure shows up at the next build, not at the install.
- **DETECTION**: `node -e 'const l=require("./package-lock.json").packages,f=require("fs");for(const[k,v]of Object.entries(l))if(k.startsWith("node_modules/")&&v.optional&&(!v.os||v.os.includes("darwin"))&&(!v.cpu||v.cpu.includes("arm64"))&&!f.existsSync(k))console.log(k)'`

### Architecture - 2026-11-14
- **MISTAKE**: Phone mode's give-back resumed the TUI with a bare `claude --resume <id>`, so a tab started with `--permission-mode default` came back in the user's default (auto) mode. Only the ship-test caught it; the unit tests asserted the exact resume line and so pinned the bug.
- **FIX**: Carry the stopped TUI's own `--permission-mode` / `--model` (runner's `carryOverFlags`) into the phone launch as `$8`/`$9`, allowlisted in JS and again in the shell (`PHONE_RESUME_MODES`, pinned equal to `CARRY_MODES` by a test).
- **CONTEXT**: Any path that stops a Claude and restarts it for the person must restore the flags it was stopped with, not just the session id.
- **DETECTION**: `grep -n "claude --resume \"\$2\"" shared/new-tab.js`

### Testing - 2026-11-14
- **MISTAKE**: Edited `shared/new-tab.js` and rebuilt `dist-mobile` while a phone-mode ship-test ran in the dev harness. Vite watches the whole repo: a renderer-imported file it cannot Fast Refresh, or any html under `dist-mobile`, reloads the project window, which kills every tab's PTY and ends the run (looks like "Claude is not running in that tab").
- **FIX**: Finish or give back the phone run before editing anything the renderer imports (`src/`, `shared/`) or running `npm run build:mobile`; restart Claude in the tab afterwards. A packaged harness build has no Vite and is immune.
- **CONTEXT**: Dev harness only. Useful by accident: the run's cleanup after a lost PTY was seen working (no runner or Claude left, session released).
- **DETECTION**: `grep -n "page reload\|Could not Fast Refresh" <harness>/harness.log`

### UI/UX - 2026-11-14
- **MISTAKE**: Changed `reconcileEchoes` to mark a confirmed phone message hidden (`done`) instead of removing it, but the ChatView prune still ended `return kept.length === cur.length ? cur : kept`. Same length meant the update was thrown away, so in the ship-test the first of two same-word sends sat on "Sending..." though its row was on screen. The unit tests passed because the prune lived inline in ChatView, untested. A first version also restarted its "used rows" set every poll, so a confirmed message's row was handed to the waiting one on the NEXT poll (found only by watching several polls in the harness).
- **FIX**: Moved the prune into `pruneEchoes` / `ageEchoes` in mobile/phone-mode.js and decide "changed" by array identity from the helper, not by length. Confirmed messages stay as hidden placeholders while one with the same words waits, so their rows stay theirs across polls and visits.
- **CONTEXT**: Any state update that short-circuits on `length` breaks the moment an item is replaced instead of removed. Test multi-poll behaviour (call the reducer twice on the same rows), not one call.
- **DETECTION**: `grep -n "kept.length === cur.length" mobile/*.jsx`

### Architecture - 2026-11-14
- **MISTAKE**: Phone message bubbles were cleared by matching transcript TEXT (rounds 27 to 29 kept tightening it: baselines, one row per message, hidden placeholders). Codex r30 broke it again: another phone sending the same words writes a genuinely new row that no text rule can tell from ours, so an unconfirmed message lost its bubble and Send again.
- **FIX**: A transcript row may only clear a message the Mac already said it took (ack, or `duplicate` on Send again). A message whose answer was lost keeps its bubble until its OWN sendId settles it via Send again, or Remove. Deleted the placeholder machinery that existed only to make text matching safe.
- **CONTEXT**: When identity is not in the data (rows have no sendId), no heuristic over that data is safe; route the decision through the party that has the identity. Each round of "tighter matching" was patching the wrong layer.
- **DETECTION**: `grep -n "acked === true" mobile/phone-mode.js` (reconcileEchoes must keep this gate)

### Architecture - 2026-11-14
- **MISTAKE**: The runner answered a phone `send` as soon as `queue.push()` accepted it, and the phone treated that ack as delivery (dropped the message from storage). Codex r34: hold a permission open, send A, give back; A was acked, never reached the transcript, and vanished. In the harness the real CLI had even logged A as a queued record, then was stopped before reading it.
- **FIX**: Two facts, two signals. The ack means queued. Each queued SDKUserMessage carries a client `uuid`; Claude names what it read in `user_message_uuids` on its reply frames, the runner reports `delivered` to main, and at the end reports `notSent` (still in its queue) and `unsure` (reached Claude unread). Main keeps the ended list per tab after the run is forgotten; the phone keeps a message in storage until it is read, and turns losses back into Not sent / Not confirmed.
- **CONTEXT**: "Accepted into my buffer" is never "delivered" when another process consumes the buffer asynchronously and can be stopped. Look for a consumer-side receipt (here the SDK's client uuid echo) before inventing a heuristic; keep a counted fallback only for producers that lack it.
- **DETECTION**: `grep -n "user_message_uuids\|t: 'delivered'" electron/phone-runner.mjs electron/phone-mode.js`

### Security - 2026-11-14
- **MISTAKE**: Phone mode took the permission mode only from the stopped TUI's argv. A tab launched with `--permission-mode acceptEdits` and switched to manual with Shift+Tab ran on the phone in accept edits: `mkdir` went through with no permission card, looser than what the person had on screen.
- **FIX**: Read the mode Claude shows under its prompt box (`promptFooterMode`, the 4 rows below the box: "manual mode on", "auto mode on", "accept edits on", "plan mode on", "bypass permissions on"). When it cannot be read, use argv only if it is strict (plan, default, dontAsk), else manual. The restart uses the shown mode too.
- **CONTEXT**: argv is the mode a process STARTED in, not the mode it is in. Anything that hands a session to another surface must carry the live state, and when it cannot see it, fail to the stricter side.
- **DETECTION**: `grep -n "carryFlags\|promptFooterMode" electron/phone-mode.js electron/bridge-open-tab.js`

### Testing - 2026-11-14
- **MISTAKE**: Backed up `electron/phone-mode.js` and `mobile/phone-mode.js` for sabotage tests as `$S/$(basename f).bak`. Same basename, so the second backup overwrote the first, and the first restore copied the phone helper over main's file (git diff showed 661 deletions). The sabotage results run after that were against the wrong file.
- **FIX**: Back up by full path (`cp f "$S/$(echo f | tr / _).bak"`), and `cmp` every file against its backup after the restores. Recovered main's file from an earlier copy and re-applied the change.
- **CONTEXT**: Any loop that saves files by basename collides when two directories share a file name (phone-mode.js exists in electron/ and mobile/).
- **DETECTION**: `git diff --stat | tail -1` after a sabotage pass: deletions far above the change size mean a clobber.

### Process - 2026-11-14
- **MISTAKE**: Release notes for 2.2.32 said "When the Mac is offline". Notes show on Windows too, and Max's Claude had already flagged Mac wording in the 2.2.30 notes, so the same note came back a second time before anything checked for it. (2.2.30's "Your Macs" and "Add a Mac" name phone screens and stay.) The first check (PR #16) missed "that Mac", possessives, quoted and zero-width-split spellings, and wrongly refused "MAC address"; my own 2.2.33 draft then tripped it with "on the Mac".
- **FIX**: `scripts/whats-new-check.mjs` `machineNamedMac(line)` refuses any standalone "Mac"/"mac" word in a notes line (after removing "Add a Mac"), so release.sh stops on it. Write "this computer" or "the computer".
- **CONTEXT**: A reviewer's wording note that repeats across releases is a missing check, not a typo. Turn it into a test the release refuses on, the first time it repeats.
- **DETECTION**: `node scripts/whats-new-check.mjs patch` (and `grep -n "[Mm]ac\b" electron/whats-new/*.md` for older notes)

### Testing - 2026-11-15
- **MISTAKE**: `electron/__tests__/phone-main.test.mjs` was never in `npm test`'s chain, so the round 36 "mode unreadable refuses the move" change broke its account-refusal test (the stub screen had no mode line) and the 1014-pass suite stayed green.
- **FIX**: Added `test:phonemain` (with the electron stub loader) to `test:chain`, and gave the test a readable mode.
- **CONTEXT**: A test file that no script runs is worse than none: it reads as coverage. When adding a test file, add its script to the chain in the same commit.
- **DETECTION**: `for f in electron/__tests__/*.test.mjs; do grep -q "$(basename $f)" package.json || echo "not run: $f"; done`

### Testing: 2026-11-15
- **MISTAKE**: `phone-main.test.mjs` built `createPhoneMain` with the real `sysctl kern.memorystatus_vm_pressure_level` reading and the real `process.platform`, so the account-binding test failed with code `memory` the moment this Mac hit warning pressure, and with `off` on Linux (Codex r37).
- **FIX**: `createPhoneMain` takes `m.platform` and `m.readPressure`; the test passes `platform: 'darwin'` and `readPressure: async () => 1`.
- **CONTEXT**: Any test that reaches a host reading (memory, platform, uptime) through a factory must inject it, or it passes on a quiet Mac and fails on a busy one.
- **DETECTION**: `grep -n "createPhoneMain(" electron/__tests__/*.mjs` and confirm each call passes platform and readPressure.

### Deployment: 2026-11-15
- **MISTAKE**: 2.2.33's `./release.sh patch` bumped and pushed the version, then died in `electron:build`: esbuild could not resolve `@anthropic-ai/claude-agent-sdk` (electron/phone-runner.mjs). Phone mode added it as a devDependency from its own worktree; the main checkout's node_modules was never synced, and `npm test` plus `npm run build` (Vite only) never import it. Then, resuming, I deleted the local v2.2.33 tag and `scripts/release-notes.mjs` failed for want of it.
- **FIX**: `npm install` in the main checkout (lockfile unchanged), finish the SAME version with a copy of release.sh minus the bump and push, and keep the local tag (or `git fetch origin tag vX`). release.sh preflight now reads every direct dependency from node_modules and compares it with package-lock.json before the bump (not `npm ls`: NODE_ENV, omit, package-lock-only and link all make it pass with a package missing, Codex r1 and r2).
- **CONTEXT**: Worktrees with symlinked or separate node_modules drift from the main checkout. Only the electron bundle step resolves every import, and it runs after the bump is public.
- **DETECTION**: the release.sh preflight block that starts `node -e` under the notarytool check; run it by hand in the main checkout after merging a branch that touched package.json.

### Build: 2026-11-15
- **MISTAKE**: 2.2.34 for Mac shipped without any scoped package (`@xterm/*`, `@capacitor/*`) and died at launch with `ERR_MODULE_NOT_FOUND: @xterm/headless` (Brett). Cause: a scratch test of the release preflight built a fake node_modules with `for d in node_modules/* node_modules/@*; do ln -s "$d" "$T/node_modules/$(basename "$d")"; done`. `@*` matches every scope twice, and the second `ln -s` onto an existing symlink-to-directory writes the link INSIDE the target, so the REAL node_modules got `@xterm/@xterm -> node_modules/@xterm` (33 scopes). electron-builder then packed no scoped packages. Tests, the Vite build and the Windows CI (built from a clean checkout) all passed.
- **FIX**: removed only links of the exact shape `@scope/@scope -> node_modules/@scope`; rebuilt; `scripts/verify-packaged-deps.mjs` now checks every production dependency is in app.asar, and release.sh runs it while the release is still a draft. 2.2.33 and 2.2.34 were marked prerelease so updates and the download link fell back to 2.2.32.
- **CONTEXT**: never point a test's `ln -s` at a name that may already be a symlink to a directory (use `ln -sfn`, or link the whole node_modules once). Never build test fixtures by linking into the real node_modules. A Mac app that cannot start cannot auto-update out of the bad version: users must reinstall by hand.
- **DETECTION**: `find node_modules -maxdepth 2 -type l -name '@*'` must print nothing; `node scripts/verify-packaged-deps.mjs <app.asar>` on any built app.

### [Process] - 2026-11-17
- **MISTAKE**: Diagnosed "phone cannot connect" by reading the `iphone-15-pro` Tailscale entry (offline 2 days) and told Sam to turn Tailscale on. His current phone registers as `iphone181-1` (iPhone18,1 model id, several `iphone181-N` entries), which was online. Then assumed the app's name lookup would follow "Use Tailscale DNS"; it was already on and the name still did not resolve on the phone.
- **FIX**: Identify the phone by what is LIVE: the peer whose LastSeen matches the restart, or the source IP of a connection to :8420 (`lsof -nP -iTCP:8420`). Then split network from name with two Safari tests: `https://<magicname>:8420/health` and `http://<tailnet ip>:8420/health`. IP works but name fails = phone-side DNS (Private Relay, another VPN/DNS profile); workaround is Change Mac Address to `<tailnet ip>:8420`.
- **CONTEXT**: Sam travelling, phone off-LAN. The Mac side (server, cert, Tailscale) was healthy throughout; nothing reached the Mac until the IP address was used.
- **DETECTION**: `/Applications/Tailscale.app/Contents/MacOS/Tailscale status --json | python3 -I -c "import sys,json;[print(p['DNSName'].split('.')[0],p['Online'],p.get('LastSeen')) for p in json.load(sys.stdin)['Peer'].values() if p.get('OS')=='iOS']"`

### [API] - 2026-11-18
- **MISTAKE**: "That notification came from a Mac that is no longer paired" on every push tap. The Mac's one APNs entry belonged to an OLDER phone pairing still listed in Settings (12 stale "Phone" pairings), carrying the phone's old id for this Mac. The phone re-paired when the MagicDNS name stopped resolving; its new pairing's registration is refused `token-in-use` (a token never moves while its owner is paired), so pushes kept the old id. First fix let a refused registration update the owner's id; Codex P1: the token arrives over the WebSocket, so the Mac cannot prove the presenting phone holds it, and any pairing could redirect another phone's taps. Reverted.
- **FIX**: a refused take changes nothing; a same-pairing re-registration may update the id unless it is explicitly older (lower seq). The phone app resolves an unknown-id tap's random ref on the Mac on screen (after queued saves, overlay up), and only says "no longer paired" when that Mac does not know it and it is the only Mac. User-side fix with no update: remove stale phones in Settings > Mobile Access > Paired devices.
- **CONTEXT**: the phone page ships inside the iPhone binary (no server.url), so phone-side fixes reach users with the App Store build, not the Mac release.
- **DETECTION**: count `config.mobileServer.devices` named Phone vs `config.apnsTokens` owners (never print tokens): `python3 -I -c "import json,os;c=json.load(open(os.path.expanduser('~/Library/Application Support/dobius-plus/config.json')));print(len(c['mobileServer']['devices']),len(c.get('apnsTokens',[])))"`

### [Deployment] - 2026-11-18
- **MISTAKE**: `./release.sh patch` stopped at preflight with "npm test failed" and no detail (release.sh sends test output to /dev/null). Three later full runs were green; the second release run succeeded. The Windows release smoke then failed "History lists the session" (30 s timeout) though the same step passed on both branch runs that day.
- **FIX**: on a red preflight, run `npm test > log` yourself before anything else; if green repeatedly, rerun the release (nothing was bumped or published). For the Windows release smoke: `gh run rerun <id> --failed`; the attach job runs after it passes.
- **CONTEXT**: both are timing flakes under load (many sessions on this Mac; shared GitHub runners). Nothing published is lost: preflight fails before the version bump, and the Windows asset attaches on the rerun.
- **DETECTION**: `gh run list --workflow windows.yml --event release --limit 1 --json conclusion`

### [Configuration] - 2026-11-19
- **MISTAKE**: Gave the new iOS Share Extension `NSAllowsLocalNetworking` plus the app's `ts.net` exception, expecting it to reach a Mac paired at a tailnet IP. Every request failed: `Cannot start load ... since it does not conform to ATS policy`, NSURLErrorDomain -1022. The app itself never hit this because its WKWebView runs under `NSAllowsArbitraryLoadsInWebContent`, which does not apply to native URLSession calls.
- **FIX**: The extension's Info.plist sets `NSAllowsArbitraryLoads` and NOT `NSAllowsLocalNetworking` (its presence makes iOS ignore arbitrary loads). The extension only connects to origins from the app's own pairing list. Sam's phone is paired at `<tailnet ip>:8420` (see 2026-11-17), so this is his real setup, not an edge case.
- **CONTEXT**: No ATS exception can name an IP literal, and 100.64/10 tailnet addresses are not "local networking". Codex flagged it in the design audit; the simulator confirmed it.
- **DETECTION**: `xcrun simctl spawn booted log show --last 5m --predicate 'process == "DobiusShare"' | grep -i "ATS policy"`

### [Architecture] - 2026-11-19
- **MISTAKE**: Planned to deliver a shared image by pasting its path into Claude with sendToTab unchanged. Claude Code replaces a pasted image path on its own line with `[Image #N]` and moves it to the FRONT of the box (`[Image #1][shared from the phone] look`), so boxHoldsMessage never saw its own message and Enter was never pressed (Codex design audit, High).
- **FIX**: sendToTab takes `images` (the paths it pasted on purpose); boxIsMessage then also accepts exactly one marker per path plus the message minus those paths. A send that names no image is matched exactly as before. A path glued to text on the same line (`look /tmp/x.png`) is NOT converted: keep it on its own line.
- **CONTEXT**: Verified live with a real `claude` in a pty (no tokens: paste, read the box, Ctrl+C) and end to end in the harness. Any feature pasting files into Claude must account for the conversion.
- **DETECTION**: `grep -n "images" electron/tab-send.js electron/bridge-open-tab.js`

### [Build] - 2026-11-19
- **MISTAKE**: Writing ` ` inside a regex in a new file with the Write tool produced a raw U+2028 character, and `node --check` failed with "Invalid regular expression: missing /" (the NOTES 2026-11-10 trap, hit through the tool, not by typing it).
- **FIX**: After writing, replace raw U+2028/2029 with escapes (`python3` replace) and `node --check` every new file.
- **CONTEXT**: Any regex or string that names line/paragraph separators.
- **DETECTION**: `grep -rlP '\x{2028}|\x{2029}' electron mobile shared scripts`

### [Testing] - 2026-11-19
- **MISTAKE**: Rebuilt dist-mobile (`npm run build:mobile`) while the isolated dev harness was running. Vite reloaded the harness renderer, which restarted every harness terminal ("previous session") and killed the real Claude being driven there, so a probe then typed its prompt into a bare shell.
- **FIX**: After any mobile or renderer rebuild during a harness run, check the harness terminal (`hdrive.mjs screen`) and start Claude again before driving the phone. Also switch the harness window back to the Terminal view before typing into it (Chat view's scroll pane intercepts the click).
- **CONTEXT**: Phone ship-tests against the harness phone server (8461). The web phone app reads pairings from plain localStorage `dobius-mobile-pairings-v1` (no `CapacitorStorage.` prefix, that is the iOS simulator's defaults key).
- **DETECTION**: `node scratchpad/hdrive.mjs screen 3` shows "previous session" after a rebuild.

### [Architecture] - 2026-11-19
- **MISTAKE**: Routed the phone's message-box Send into a question card's "Type something" row. Three Codex rounds kept breaking every way of binding a message-box send to the right card (a held Send while the card is replaced, two questions that read the same, Enter key repeat, restored drafts rebinding), and a permission prompt that replaced the card got the paste and Enter.
- **FIX**: The message box never answers or types into a card. With an empty free row it moves the words into the card's own field (sent by a tap, which the press guard binds to that card); with any other card up it refuses. Only an older Mac with the row's field already open still takes typed words, as before.
- **CONTEXT**: Any input that is not part of the card itself has no press to bind to a card token. Keep card answers on the card.
- **DETECTION**: `grep -n "answerFree(" mobile/ChatView.jsx` must show only the card's own field calling it.

### [Architecture] - 2026-11-19
- **MISTAKE**: The question card's React key included the checkbox marks and the fingerprint, so every tick remounted the card and reset its scroll (Sam: "it refreshes the whole thing then i have to scroll down").
- **FIX**: `askCardKey` (shared/chat-rows.js) keys a multi-select card on its step, prompt and option labels without marks. Safety stays with the press guard and token, never the React key.
- **CONTEXT**: Claude Code draws multi-select rows as `[ ] X` / `[✔] X`; a digit toggles without moving the cursor, Enter on the typed free row unchecks it, and while the cursor is in that row every key is typed into the words (verified live on 2.1.328).
- **DETECTION**: `grep -n "askCardKey" mobile/ChatView.jsx src/components/Project/ChatPane.jsx`

### Testing: 2026-11-19
- **MISTAKE**: After `npx vite build` (desktop renderer) the dev harness reloaded, the harness tab's Claude was gone, and the next `hdrive.mjs type` sent the question prompt to zsh ("command not found: Use"). The earlier lesson only named the mobile rebuild.
- **FIX**: After ANY build (desktop or mobile) while a dev harness runs, read the tab's screen first (`node hdrive.mjs screen 6`) and restart `claude --model haiku` before typing a prompt.
- **CONTEXT**: Harness ship-tests of the question card, branch feat/phone-ask-card. A prompt typed into a shell is harmless here but wastes a cycle, and on a real project a shell line could run something.
- **DETECTION**: `node scratchpad/hdrive.mjs screen 6 | grep -q '❯' || echo "Claude not running in harness tab"`

### Build: 2026-11-20
- **MISTAKE**: Edited `electron/tailscale.js` with a Python `open(p).read()` / `write()` script. The file has MIXED line endings (one CRLF block), and Python's universal newlines silently rewrote that block to LF, so the diff showed 15 unrelated lines changed.
- **FIX**: For the mixed-ending files (`git ls-files --eol | grep mixed`: chrome-profiles.js, claude-presence.js, tailscale.js, window-manager.js) edit with the Edit tool, or open with `newline=''` on both read and write. Check `git diff --stat` after any scripted edit.
- **CONTEXT**: Cross-tailnet team work, branch feat/team-cross-tailnet. Caught in self-review before the push.
- **DETECTION**: `git ls-files --eol | grep mixed` then `git diff --stat` on those files after a scripted edit

### Architecture: 2026-11-20
- **MISTAKE**: The team communicator assumed every teammate was on Sam's tailnet. Zee (his own Tailscale account, Windows) got `could not reach <sam host> (ENOTFOUND)` from Join, with nothing saying why.
- **FIX**: Teammates on another tailnet need Tailscale node sharing BOTH ways (a shared machine is quarantined: it answers, never starts). `shared/tailnet-share.js` explains it; `team-net.js withTailnetFallback` reads this computer's netmap to tell "not shared" from "offline" and retries a shared-in machine at its Tailscale IP.
- **CONTEXT**: A failure across two Tailscale accounts first shows up as a DNS error, because MagicDNS only knows names that were shared with you.
- **DETECTION**: `grep -n "crossTailnetHelp\|withTailnetFallback" electron/team-service.js electron/team-main.js`

### Security: 2026-11-21
- **MISTAKE**: The first Windows `dobius-team` copied the gws launcher pattern and shipped a `dobius-team.cmd`. Codex (High): from PowerShell, `dobius-team send 'Sam&whoami'` runs `whoami`, because a `.cmd` is started through cmd.exe, which parses `&` in an unquoted argument, and teammate names are chosen by the teammate. Same review: `NODE_DEBUG=net` in the environment makes node log the request, bearer token included.
- **FIX**: No `.cmd` for anything that takes remotely influenced arguments. PowerShell tabs get a function that starts Electron through ProcessStartInfo (`PS_TEAM_FUNCTION` in shared/new-tab.js, same machinery as the gws function); Git Bash gets an extensionless sh launcher. Launchers `unset NODE_DEBUG NODE_DEBUG_NATIVE NODE_OPTIONS` before running node code that holds a secret.
- **CONTEXT**: Any Windows command that wraps node or Electron. The existing `gws.cmd` has the same cmd.exe parsing for cmd.exe users (its arguments are the person's own, not a teammate's).
- **DETECTION**: `grep -rn "\.cmd'\|%\*" electron/*.js shared/*.js`
