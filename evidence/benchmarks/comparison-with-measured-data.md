# PT-W2-18 evidence: three reference packages (OD-P09 steps 3 and 4)

Writer: Writer A (cloud worker). This record is evidence for review; it is **not** a review and **not** an attestation.
All three capabilities stay **Not qualified**.

## Commit order (OD-P09)

| Step | Commit | Content |
|---|---|---|
| 1 Source and licence | `30d5403` | `docs/product/references/*/SOURCE.md`, `reference_data.json`, Figure 2 captures, `compare.py --check-sources` |
| 2 Tolerance and reason | `fb9b157` | `*/criteria.json`, `*/CRITERIA.md`, `compare.py --run` (evaluation logic) |
| 3-4 Comparison and evidence | the commit that adds this file | this folder |

No reference condition was run before `fb9b157`. Before it, the `--run` plumbing was smoke-tested only on non-reference
inputs (ethanol NMR, bromoethane MS, CH4/air at 1300 K, 1 atm); those outputs were not kept and compare nothing.
`python docs/product/references/compare.py --check-order` checks that each `criteria.json` commit is an ancestor of the
commit that adds the package's `results.json`.

## Machine and commands

Linux cloud container, 4 CPU, Python 3.13.18 (`Linux-6.18.44-fc-v3140-x86_64-with-glibc2.39`), Cantera 3.2.0,
RDKit 2026.09.1. Real host admission (no fixed memory reading). Each run went through
`engine_gateway.run_engine_capability` (admission, safety, release filter, run-record writer) into a fresh SQLite file whose
`scientific_runs` rows are kept as `run_records.json(.gz)`; the SQLite file itself is deleted.

    vpy docs/product/references/compare.py --run ms_isotope_patterns    --out docs/product/evidence/PT-W2-18/ms_isotope_patterns
    vpy docs/product/references/compare.py --run nmr_proton_shifts      --out docs/product/evidence/PT-W2-18/nmr_proton_shifts
    vpy docs/product/references/compare.py --run reactor_batch_ignition --out docs/product/evidence/PT-W2-18/reactor_batch_ignition
    vpy docs/product/references/compare.py --check-sources              (check_sources.log: OK)
    vtest -q tests/unit/test_batch_reactor_trajectory.py tests/unit/test_analytical_engine.py tests/unit/test_analytical_input_limits.py
                                                                        (pytest.log: 50 passed)
    vpy scripts/check_kernel_lock.py                                    (clean, 28 files)
    vpy scripts/check_test_integrity.py                                 (output identical to integrity_baseline_7a69129f.txt; no new line)

Files per package: `results.json` (evaluation, environment, criteria commit), `raw_results.jsonl(.gz)` (every
CapabilityResult with its request), `run_records.json(.gz)` (host run records). Large files are gzip -n -9; sha256 of the
uncompressed files: reactor raw `9195b492...6724`, reactor records `dc720991...284b`, NMR raw `dc67f2a0...68b3`,
NMR records `a0261824...105`.

Reactor: the first run (`run1_reporting_defect/`, results and console only) had a reporting defect in `compare.py`: the
per-data-set mean ln ratio showed 0.0 for a data set with no reported delay. Only that summary line was wrong; the code was
corrected (in the same commit as this record; criteria untouched) and the package re-run. Both runs gave identical delays
and identical pass/fail for all 19 points. The re-run was made from `fb9b157` plus that uncommitted reporting fix (its
`git_head` field shows `fb9b157`). Raw files of the first run are not kept (raw sha256 `62e4c0bf...f2b3`).

No run was refused for resources (every run: 1 attempt, RELEASED).

## Results

### Reactor: FAIL (11 of 19 points within tolerance)

| Data set | Points | Ignition reported | tau_VLab / tau_exp | Within factor 2 |
|---|---|---|---|---|
| CH4 5 % / O2 20 % / Ar, phi 0.5, ~0.8 atm, 1543-1802 K | 6 | 6 | 0.76 to 0.93 | 6 |
| CH4 5 % / O2 10 % / Ar, phi 1.0, ~14 atm, 1336-1728 K | 5 | 5 | 0.51 to 0.71 | 5 |
| CH4 2.5 % / O2 2.5 % / Ar 95 %, phi 2.0, ~28 atm, 1470-1775 K | 8 | 0 | none | 0 |

The 28 atm points fail because VLab released no ignition delay: the temperature rise in the window was 309 to 323 K, below
the engine's declared 400 K reporting threshold, so `ignition_detected` is false. The writer's inclusion rule (limiting
reactant >= 0.025) admitted this data set; the rule did not anticipate it. Recorded as a failure, as the criteria require.
Where a delay was reported, VLab's delays are all shorter than measured (mean ln ratio -0.18 at 0.8 atm, -0.51 at 14 atm;
the 1467 K point at 14 atm is at 0.51, close to the bound).

### NMR: FAIL (criteria a and b missed)

114 of 114 entries predicted, no FAILED or WITHHELD run. MAE 0.407 ppm (limit 0.30). 76.3 % of entries within 0.50 ppm
(limit 90 %). Not predicted 0 % (limit 10 %). Maximum error 1.96 ppm (pyridazine H3/H6). 27 entries exceed 0.5 ppm, mostly
where the engine reports an unparameterized environment: six-membered N-heteroaromatics (pyridine, pyrimidine, pyrazine,
pyridazine), five-membered heteroaromatics (furan, N-methylpyrrole, isoxazole), all of which receive the benzene value
7.27 ppm; protons alpha to nitrile or alkyne; and also oxirane, oxetane, cyclopropane, DMF formyl, nitrobenzene ortho,
norbornadiene vinyl. Entries with good agreement include alkyl ethers, ketones, esters, toluene, anisole ring protons and
the compound 36 vinyl protons. Per-entry values: `nmr_proton_shifts/results.json`.

### MS: PASS (8 of 8 records)

Every compared isotope offset is within max(3, 10 % of predicted) points of the measured M+. cluster (largest difference
2.12 points, C2Cl2F2 E-isomer offset 4: predicted 10.24, measured 8.12; limit 3.0). Every monoisotopic mass is within
4e-6 Da of MassBank's CH$EXACT_MASS (limit 1e-4 Da). Covered elements: C, O, F, S, Cl, Br; not covered: N, I, P, and
any molecule with hydrogen.

## Not verified here

- Nothing Windows-specific is involved; these runs use Cantera and RDKit in-process on Linux. The owner's laptop was not used.
- The tolerances are the writer's judgement with stated reasons; whether they are the right bands is for the reviewer and
  the owner.

## For the independent reviewer (step 5)

1. Independence and licence of each source (`SOURCE.md`), including the NMR limit (increment tables may share compounds
   with DELTA50) and the MS exclusion of the NILU records, decided after reading those spectra and before any run.
2. Every transcribed DELTA50 value against `nmr_proton_shifts/figure2_transcription/*.jpg` and the atom assignment in each
   `smiles_with_figure_numbering` (compound 15 drawn as 2-methyl-2-nitropropane; compound 36 H7 cis to tert-butyl).
3. The reactor values against the ChemKED files (sha256 in `reference_data.json`) and the arithmetic in `results.json`.
4. That the criteria commit precedes the results commit (`compare.py --check-order`).

## What the owner would attest (step 6, only after review)

Nothing is attested here. For MS the owner would be asked to attest that the isotope-pattern reference (8 measured EI
clusters, CC BY) and its tolerance are adequate for the scope it covers (C, O, F, S, Cl, Br; H-free molecules). The reactor
and NMR packages failed their fixed tolerances; any attestation there would need a decision by the owner (for example a
narrower declared scope with a new reference and new criteria committed before a new comparison), not a change of these
tolerances.
