# Handoff: portable tools (2026-11-08, updated 2026-11-20)

Start here in a new session. The design is `docs\SETUP.md` (top part) and the plan is
`docs\plans\2026-11-07-portable-tools.md`. Everything done so far is in the "Install log" at the end of
`docs\SETUP.md`. The executor's ledger is `C:\Tools\.sdd\portable-tools\progress.md` (rulings, per-task results).

## State

- Tasks 1-8 and 10 are done and verified (Scoop, bucket, `vdf` install, snapshots and nightly task, guards,
  UniGetUI, LosslessCut, CloudCompare move). Tests: `bin\test.ps1` 52/52; GitHub CI and Excavator green.
- Task 9 (first scans): step 1 snapshot and step 2 cleanup done. The live DB has 910,201 entries after
  "Prune ghost entries" removed 75,092. The snapshot `C:\Tools\data\vdf-snapshots\20261107-225346` is the DB from
  before any cleanup (985,293 entries).
- The nightly task `VDF data snapshot` (04:30) runs `tools\vdf-nightly.ps1`: snapshot (refused while VDF is open,
  logged in `vdf-snapshots\snapshot.log`), then `Invoke-VdfPostUpdateCheck` (`vdf-snapshots\checks.log`).

## Remaining work

1. **CloudCompare beta3: done 2026-11-08.** Installed to `C:\Tools\CloudCompare\v2.14.beta3`, six smoke tests passed,
   `current` flipped; logged in `docs\SETUP.md`. Old folder `v2.14.beta-2026-09-26` stays for rollback.
2. **Task 9 step 3, phase 1 scan: fingerprinting done 2026-11-18** (all videos, in chunks; install log
   "2026-11-15/18"). Snapshot `C:\Tools\data\vdf-snapshots\20261120-122059`. Next, in order:
   - **GIF run** (owner, GUI): `IncludeImages` on, pattern `*.gif` (existence checks on all ~910k entries come back,
     ~35 min, plus 5,036 GIFs).
   - **Triage probe T1** (vdf-lab `docs/procedures/quality-variant-triage.md` §0): `vdf-cli compare` on a scratch
     DB copy, one letter, check settings are honoured and what the JSON holds. T2/T3 (audio gate) wait for
     owner-known examples of replaced audio.
   - Then the classic-only triage compare (S1) over all videos; it replaces the planned "final full compare".
   - `Settings.json` is still in fill mode (pattern e+f, retry failed sampling on, `RememberDeletedContent` off).
     Turn `RememberDeletedContent` on before any deletion (#950).
   - 6 empty `scan-inflight-*.txt` in `C:\Tools\data\vdf` can be deleted (VDF closed).
   - Bucket commits are local; `git pull --rebase` before pushing (Excavator commit on origin).
3. **Task 9 step 4 (later, out of scope):** phase 2, the owner turns off `FilterByFileSize` (339 mp4 > 50 MB).
4. **Task 11 (owner go-ahead required):** after the phase 1 scan, `robocopy /MOVE` the four Downloads folders
   (`GUI-win-x64`, `GUI-win-x64_Backup`, `GUI-win-x64 - Copy`, `LosslessCut-win-x64`) and
   `CloudCompare_v2.14.beta_bin_x64` to `D:\Backups\Downloads-retired-2026-11\`, checking file counts and bytes.
5. **Wrap-up:** collect the ledger's `Ruling:` and `minor (deferred)` lines for the owner, then delete
   `C:\Tools\.sdd`. Offered and not yet asked for: an independent code review of the bucket repo; draft upstream
   issues for VDF (below).

## Things learned the hard way

- **VDF "Clean database" ignores "Remember deleted content"** unless a scan or thumbnail load has run in the
  session (`SyncCoreSettings()` is not called at startup). Use **"Prune ghost entries"**. It checks every file
  twice (count, then prune after the confirm), about 2 h on the USB disk, with no progress shown. The button is not
  disabled while running.
- The GUI's Setup screen walks every include folder at each start (per-file size reads, slow on USB). It is only
  for display: scanning right away cancels it. No setting turns it off.
- Scoop 0.6 writes `scoop-manifest.json` in the app folder (not `manifest.json`).
- Scoop exits 0 when it refuses an update because the app is running.
- CloudCompare `-SAVE_* FILE` paths with a space need literal quotes inside the argument;
  `Start-Process -ArgumentList` adds no quotes at all.
- Windows PowerShell 5.1 runs in CI: no `? :` ternary or other PS7-only syntax in repo scripts.
- Every repo file must be CRLF, end with a newline, no trailing whitespace (Scoop's file tests);
  `C:\Tools\.sdd\normalize.ps1 <files>` fixes that.
- In Claude Code, `!` commands run in bash: wrap PowerShell as `pwsh -NoProfile -c '...'` with single quotes.
  Auto mode blocks running downloaded installers, creating public repos, registering scheduled tasks and
  starting/stopping GUI apps; hand those to the owner.

## Draft upstream issues (offered, not written)

Issues found during the scans (U1–U6) are tracked in `C:\Tools\vdf-lab\docs\upstream\CANDIDATES.md`.

1. GUI "Clean database" runs without tombstone preservation until a scan has started (495 tombstones lost here).
2. Setup-screen folder counting stats every file (`new FileInfo(file).Length`); use the enumeration's
   `FileInfo`, skip drives classified slow, or persist the count.
3. "Prune ghost entries" can run twice at once (button not disabled; command created per property access).
4. **Filed 2026-11-09 as https://github.com/0x90d/videoduplicatefinder/issues/950.** A tombstone in the results aborts the scan: `BackfillTrackLanguages` builds `new FileEntry(path)` (reads
   `FileInfo.Length`) before its `File.Exists` check. Look the entry up by path without stat-ing the file.
   Details in `docs\SETUP.md` (2026-11-09).

## VDF testing and extension work

Since 2026-11-11 this lives in its own repo, `C:\Tools\vdf-lab` (test scripts, prototypes, upstream evidence;
large test data in `C:\Tools\data\vdf-lab`). First project: GIF sequence matching,
`C:\Tools\vdf-lab\docs\plans\2026-11-11-gif-sequence-matching.md`. This repo keeps the install, update,
snapshot and scan-profile side.
