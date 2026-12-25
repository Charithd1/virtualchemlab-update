# Production installation and GB4 measurements, 2026-12-19

Written by Claude Code at `227d7fd8` (source equivalent to the qualified candidate). This is not a gate record. No MB-V record exists yet:
the owner decides PASS or FAIL.

## Installation
- MBP-01 to MBP-05 and MBP-07 to MBP-10 are ACTIVE. `owner_install_packs.py --verify` for these nine: exit 0, 23 capabilities OK,
  14:02 IST. MBP-11 is not installed (it waits for MB-B22 and MB-B26).
- The first attempt stopped with HTTP 403. Cause: the approval unlock lasts 900 s; it was made at 12:58:59 and the next
  confirmation came at 13:23:19 IST. Nothing was wrong with the passphrase, the packs or the server. New unlocks by the owner solved it.
- **Who clicked:** Claude Code pressed "qualify" and "activate" in the Hub for MBP-02 and MBP-03, on the owner's written instruction,
  after the owner unlocked approvals. The audit log shows them as "owner". The owner ran the installer for the other six.
- Audit chain: full hash check on a copy valid, 64 events. Database integrity check: ok.
- Backup `VLab-backup-before-MB`: database sha256 unchanged, `917c70574ec43d578928b6046933405b2ea99434e80c39e34c3d819cdcb8d08b`.
- Reading the reference list added the Milestone B references to the live database (2 to 28). They are PENDING unless stated otherwise.

## GB4 measurements
Made by Claude Code through Chrome DevTools automation (Chrome 159, Intel Iris Xe), against the **development server**, on the owner's
instruction. The procedure asks the owner to measure; the owner may repeat any of them. V02 was on mains power. V04 was on battery or
mains (the power source changed in that period). The Claude app was open in all of them.

| Id | Measured | Threshold | Within threshold |
|---|---|---|---|
| MB-V01 | `equal: true` with 3 items, one of them run (`run_402fcf768b32`); also true with 20 items, none run | exact | yes |
| MB-V02 | 20 items, 601 frames in 10 s, p95 16.8 ms, longest 17.3 ms (with trace); repeat 16.8 and 17.5 ms. No reduced fidelity | 33 ms | yes |
| MB-V03 | `equal: true` at 5 thermal and 5 mechanics points (the least or greatest value is sometimes also the first or last point, so 4 different points each) | exact | yes |
| MB-V04 | 100000 cells on screen; heap snapshot 138.7 MB; JavaScript heap 217 MB before garbage collection | 600 MB | yes |

- Jobs: thermal `d7329585`, mechanics `6ecde053`, synthetic display `68defd25`. The helper was the committed `mb_v_console.js`
  (sha256 `76df9d8d...8803`, checked in the page).
- MB-V03: no shipped view shows an interpolated value (F1 a). MB-V04: the mesh is synthetic display input.
- The trace (sha256 `77004eda...9cb9`) and the heap snapshot (`d2f10807...d84b`) are in the session's temporary folder, not in git.
- Eleven jobs were refused with RESOURCE_UNAVAILABLE because less than 5120 MB was free. That is the correct behaviour.

## Defect W8-05-66: the mechanics field has wrong colours
- **Seen:** on a real result the highest stress (5.06 MPa, fixed end) is blue and the lowest (0.11 MPa) is red. Nearly all cells are the
  same blue. The text under the figure says "blue = min, red = max". See `mechanics_real_result.png`.
- **Cause:** `FieldCanvas.tsx:48` sets `colorMode: 0`. For cell data, vtk.js 38.2.16 uses RGB bytes directly only with `colorMode: 2`.
  With 0 it sends the first byte through a default colour table. `vtk_colour_check.mjs` shows this with the installed library.
- **Affected:** the mechanics von Mises view only. Thermal and CFD use node data, which the same check shows to be right (thermal also
  confirmed on screen, `thermal_after_fix.png`; CFD not). Released numbers, the range and the probe are right.
- **Fix (made the same day, on the owner's instruction "Fix it"):** `colorMode: 2`. The setting is now `FIELD_MAPPER` in `field.ts`.
  The new test in `test_renderer_registry.test.ts` uses the real vtk.js mapper. It failed with 0 (cell data) and passes with 2. Web tests
  28 of 28, `tsc` clean. On screen: `mechanics_after_fix.png`, job `d3babe92`.
- **Effect on evidence:** qualified source changed, so the 27 gate records, GB1 and GB5 are stale. The measurements above were made
  before the fix and must be repeated at the final source for the MB-V records.
- The four thresholds do not test colours. Within threshold therefore does not mean that the view is right.

## Visual check of every pack view (same day, after the W8-05-66 fix)
Made by Claude Code with a scripted browser against the running production app (development server). Inputs are the packs' own test inputs
or illustrative values. This is an inspection, not a gate record and not the owner's visual acceptance. Files: `views/`.

| View | Result |
|---|---|
| CFD pressure, channel (`dd790e92`) and lid-driven cavity (`c4f2b2e9`) | Right: pressure falls from inlet to outlet; the cavity extremes sit at the two lid corners. Drawn as points, because the pack releases no mesh connectivity |
| Mechanics von Mises, thermal temperature | Right; colours agree with the caption and the probe |
| pn junction, RC step, RLC step | Curves right, but the vertical axis had no values: **W8-05-67**, fixed and seen again |
| Battery SPM and DFN discharge | Right. **Not a host job:** 6096 MB must be free for admission and about 5500 MB was. The installed pack computed the result in its own environment, and the page drew it through an altered job stream. Axis values equal the computed ones |
| Fourteen capabilities without a figure | Values and units listed; thirteen released, one refused with its reason (phonon supercell too small for the force range), which is correct |
| 2D canvas, table and 3D bench: idle, refused, released | Same states in all three (`equal: true`); 3D colours right |
| 2D bench with long names | Cards covered each other: **W8-05-68**, fixed; 10 overlapping pairs before, 0 after |

- Not run on screen: `woven_fabric_geometry` (no figure; the 23rd capability of the nine packs), MBP-11 (not installed), and the
  failed, withheld and cancelled item states.
- Two jobs (SPM, DFN) were refused with RESOURCE_UNAVAILABLE. No pack, attestation or audit event changed (64 events, database check ok,
  backup sha256 unchanged).
- Independent read-only review of the W8-05-66 and W8-05-67 fixes and of the campaign scripts: no serious defect. Taken over: an empty
  released array now gives "not available", and the G16 margin is 10300 MB. Both, and W8-05-68, were made after that review. Left as they
  are, because no pack uses them: bar charts start at the smallest value, and the histogram prints its counts in the table only.
- Focused checks at `ee6dbe96`: web tests 29 of 29, `tsc` clean, kernel lock clean, test integrity OK.
