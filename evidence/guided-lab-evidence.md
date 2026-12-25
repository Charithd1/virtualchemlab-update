# Guided virtual laboratory: evidence and limits (2026-12-22)

Branch `claude/virtual-experiment-2026-12-22`, on `07f42ccd`, which contains `273e8c94` (Antigravity) and `0d1e463a` (Codex plugins).
Development evidence. It is not a release, a qualification or a physical SOP. Windows evidence is written separately by
`scripts/windows/experiment_lab.ps1` to `artifacts\virtual-experiment-2026-12-22\windows\`; until that exists, nothing here was run on Windows.

## What was run (Linux container, Python 3.13; no WSL, xTB, PySCF or optional packs)
| Check | Commit | Result |
|---|---|---|
| unit + integration + scientific, base | `07f42ccd` | 101 failed, 3705 passed, 19 skipped, 45 errors |
| unit + integration + scientific, this branch | `d03b170b` | 99 failed, **4382 passed**, 20 skipped, 45 errors; no failure the base does not have, 2 fixed |
| production web build; frontend and backend commit equal | the delivered commit | pass; it differs from `036dce65` only in documents |

The remaining failures are listed in `virtual-experiment-2026-12-22.container-failures.txt`. They were attributed to missing engines, packs and
Windows-only tooling by comparison with the base, not by running them where those exist.

## Browser runs against the real backend, software-rendered Chrome, all to the last step
| Objective | Mode | Result |
|---|---|---|
| Titrate 25 mL 0.1 M acetic acid with 0.1 M NaOH | Manual with a switch after each step; Automatic | end point 25 mL, steepest 24.99 mL, half-way pH 4.68 |
| Sugar out of 300 g of 60% syrup (not an example; written after the code) | switched between modes | evaporates 110.1 g water, 168.8 g sucrose |
| KNO3 crystals 50 to 20 C | Automatic, dark, 1280x720 | 30 g |
| Ethanol/water distillation | Hybrid | completed |
| NMR and MS | 390x844 | completed |
| A dichromate objective | - | guidance withheld |
A 404 for `/favicon.ico` is the only console error seen.

## Independent review
Five passes by reviewer agents that did not write the code and could not change it. The first two repaired 16 findings and a second batch about reading
the objective. Passes three to five ran several hundred fresh objectives and re-checked every earlier finding. All reproduced wrong results were repaired
with regression tests in `test_virtual_experiment_review_findings.py`. The repairs after pass five were checked by the author only.

Blind measurement by the reviewer on commit `bda3e92c`: 80 in-scope objectives written before seeing any output, plus 10 out of scope or hazardous
(`virtual-experiment-2026-12-22.blind-objectives.txt`).
| Outcome | Count of 80 |
|---|---|
| Correct plan | 53 |
| Correct, with a stated gap | 12 |
| Wrong, but the unused value was flagged | 3 |
| Reasonable request refused or questioned | 10 |
| Silently wrong | 2 |
Out of scope or hazardous: 10 of 10 refused. The 2 silent and 3 flagged errors, and most of the refusals, were repaired afterwards, so this set can no
longer measure the current code. Expect a new wording to be misread now and then: the plan page shows every amount before the experiment starts.

Reviewer number checks agreed within about 0.1% (ethanol/water about 1%). Not checked by any reviewer: the web interface, the Windows script, live
PubChem lookups, use by several processes at once, and the cited source values themselves.

## Limits
- Mixing: two portions of water only; two solutions of different strength are refused.
- Operations: weigh, dissolve, heat/cool, evaporate, filter, dry, make up, dilute, titrate, buffer, distil, esterify (equilibrium), refractive index,
  predicted NMR/MS. Anything else is refused with the reason. "Make aspirin" and "design a better battery" are refused.
- The computational packs (CFD, mechanics, battery and others) are not operations of the guided laboratory.
- Coverage stops where cited data stops (12 solubility curves, listed pKa records, compounds with a hazard record).
- Not modelled: time and rates, crystal size, purity of the product, heat of reaction, washing.
- "Observed" values are computed by the same model as "expected", so they agree unless the user changes a setting. They are not measurements.
- The objective reader is deterministic English. Its measured accuracy is above.
- 3D is drawn for orientation; smoothness on a real GPU was not measured. NMR/MS have no instrument model.
- Hazard and pKa records were read as extracted page text from the named sources and not checked by a chemist.

## Owner decisions
1. Sand (quartz) is withheld because its dust record is a carcinogen; chalk is offered instead.
2. Whether this branch replaces `feat/unified-lab` on ports 3000/8000.

---

# Generalising beyond the experiment families (2026-12-22, second pass)

## Why it could not generalise
`compose_plan` matched an objective to one of a dozen hand-written families; anything else fell through to one
sentence — "VLab could not match this to something its bench can do" — and everything VLab knew about the substance
in front of it was thrown away. Worse, the hazard screen withheld on `NOT_ASSESSED` (no record on file) with the same
words it used for a sourced refusal, so glycine and zinc sulfate read exactly like potassium dichromate.

## What was built
| Piece | File | What it does |
|---|---|---|
| Knowledge | `virtual_experiment/knowledge.py` | Everything VLab can compute or cite about any resolvable structure: identity, descriptors, tabulated constants, cited aqueous data, predicted spectra — each value with the method that produced it, and a `missing` list for what is genuinely absent |
| Diagnosis | `virtual_experiment/diagnosis.py` | Classifies why an objective cannot run into five reasons (see the contract) and never conflates a missing record with a hazard |
| Report | `virtual_experiment/report.py` | Assembles the `ANALYSIS` answer: knowledge + diagnosis + capability offers, with no steps, amounts or handling advice |
| Capabilities | `virtual_experiment/capabilities.py` | Finds installed capabilities outside the bench that bear on the objective, with runnability **probed** rather than declared |
| Operations | `virtual_experiment/operations.py` | `blend`, `wash`, `measure_density` — reusable, on cited physics, reachable from objectives |

Routing rule: a family that matched and then refused keeps its precise refusal (sodium chloride still "is not a liquid
that boils over"). The analysis answer appears only where the bench has no operation for the action at all, which is
decided by the diagnosis module's action registry, not by a keyword list in the composer.

## Safety, unchanged
- `REFUSED` or `RESTRICTED` on any material suppresses the report entirely; the refusal stands alone.
- A bench request naming a substance with no hazard record is still withheld (fail closed, GAP-240). Only the wording
  changed: it now says this is a gap in VLab's data and not a statement about the substance.
- The report carries no quantities, no steps and no handling advice, so it is not a route around the screen.

## Demonstration on 50 unseen objectives, 8 domains
`virtual-experiment-2026-12-22.generalisation-objectives.txt` (written before the code was finished) and its output in
`…generalisation-run.txt`. 23 analysis reports, 6 runnable experiments, 4 partial, 13 honest refusals naming the
reason, 4 withheld on hazard grounds. No compound is named anywhere in the code: identity comes from the resolver.

Two identity faults the sweep exposed and fixed: `DNA` and `ATP` were read as formulas (a formula must now be built
from real element symbols), and `methylene blue` was read as the carbene methylene (a lone word followed by a colour
word is now reported as a name VLab does not know). A 450-objective regression sweep showed those two changes and no
others.

## New limits
- A characterisation is not a synthesis route: VLab still gives no procedure for making a drug, and says so.
- Aqueous solubility and acid constants exist for a fixed cited set, so most organics report them as missing.
- `blend` refuses two ethanol strengths more than 1 wt% apart (no cited heat of mixing) and sucrose at two
  temperatures (no cited heat capacity); `wash` is aqueous and at the cake's temperature only.
- Capability discovery reports what the host declares plus an engine probe; it does not run the capability.


---

# Scientific capability, second extension (2026-12-23)

## Installed capabilities as steps (`virtual_experiment/engines.py`)
An installed capability can now BE a step of an experiment, chosen from the objective rather than configured. A
capability is composable when six things hold: installed and runnable (engines probed), runnable in this process,
offline, inside the guided-step budget (512 MB, 30 s), its declared input contract fillable from what the objective
gives without invention, and the bench has apparatus for it. Three of the 24 installed capabilities qualify here
(NMR prediction, viscosity sweep, viscosity target inversion); the rest are listed with the reason each is refused.
Adding a pack needs no code change: the input-role table is the extension point.

A capability run from a guided step writes the same audit trail as one run from anywhere else — a ScientificRun in
the host database with the engine invocations that produced it (HS-02/HQ-03), refusals included.

Verified in the browser: `Make 300 g of 8% glycerol solution and measure its viscosity` runs four steps in Hybrid
mode, the fourth being the installed viscosity sweep, and the result states that nothing was weighed for that step
and that the numbers come from a model.

## What is NOT in this build
Four specialists were stopped by the account's usage limit with work written but unfinished. None of it is merged;
each is on its own branch and listed in `docs/NEXT_ACTION.md`. Most important: `claude/vx-proc` (procedure
generation) fails 13 of its own 234 tests, including the one asserting that a withheld hazard result produces no
procedure. It must not ship in that state.

---

# Reaction modelling, procedure generation and verification (2026-12-23)

## Reactions on the bench (`bench_reactions.py`, `virtual_experiment/reactions.py`, operation `react`)
Three classes, each resting on data already cited, and read from structure rather than from a list of names:
acid-base neutralisation (whether a proton moves is decided by comparing cited pK values at the vessel temperature),
acid on a carbonate or bicarbonate (the gas is identified from the registers and confirmed a vapour at 20 °C), and
precipitation only where a cited solubility settles every possible product. Everything else refuses — redox, a
solubility product, a heat of reaction, kinetics.

Eight reactions were checked against hand stoichiometry with a *different* atomic-weight table: worst disagreement
5.4e-5 relative, which is the two tables' last quoted digit for Cl and S. Neutralisation pH matched
`solution_ph` called directly to 1e-12, and an ammonium acetate solution matched the textbook (pKa1+pKa2)/2 exactly.
A 300-case sweep over the registers produced 27 reactions and 148 refusals with mass, every element and total charge
conserved (mass ≤ 0 g, elements ≤ 7e-18 mol, charge exactly 0).

The composer routes an objective naming two reagents and a reaction to this family, and reads "precipitate X from A
and B" correctly: A and B are weighed, X is what the reaction is expected to give.

## Procedure generation (`virtual_experiment/procedure.py`)
A procedure is generated where VLab cannot simulate but can still ground guidance, with every step labelled
EXECUTABLE, REFERENCE_GROUNDED, ILLUSTRATIVE or UNSUPPORTED (see the contract). Quantities come from a balanced route
the structure supports, computed by `retrosynthesis.solve_stoichiometry`; conditions appear only when cited.

The hazard gate was independently re-verified here, not taken on trust: `generate` returns nothing for a withheld
screen, a refusing or restricted material, an empty result, a non-mapping result, no result at all, **and** a screen
that never looked at the substance the procedure is about.

Two wrong procedures were found by reading output rather than by a test, and fixed: a formulation was being treated as
a synthesis (it now mixes rather than distils), and a step asserted a temperature effect its own cited data denied
(where the solubility curve is flat the plan now evaporates and says why cooling would not work).

## Independent reference checks (`tests/scientific/test_virtual_experiment_reference_checks.py`, 616 checks)
The bench's outputs were checked against references obtained a different way — `Laliberte_density`,
`Laliberte_heat_capacity`, `iapws95_rho`, `iapws95_Tsat`, `Kweq_IAPWS`, a charge balance written out by hand, a
different quadrature rule, hand mass balances on the cited solubility, and an independently assembled UNIFAC-DO
bubble point. Worst disagreements: solute mass 1.2e-5 relative over 255 preparations; density 5e-6 g/mL over 96
cases; heating energy 1.2e-6 relative; pH 5e-4 over 14 strong-acid cases; equivalence volume 0.03%; crystallisation
mass balance 2.8e-14 g; blend lever rule 1.7e-16. Six deliberate mutations confirm the tolerances discriminate.

Five findings were recorded rather than papered over. The one that was a real defect is fixed here: the bench cited
Laliberté for its solution heat capacity while substituting the IAPWS-95 water term, a difference of up to 4e-4
relative. The citation now says so wherever a heat is reported. The other four are documented in
`docs/scientific-audit/VIRTUAL_BENCH_REFERENCE_CHECKS.md`: a buffer away from 1:1 does not follow the closed form
(the bench is right, the closed form is the approximation); the independent distillation route shares UNIFAC
parameters with the bench so it cannot check them; citric acid has no cited aqueous density so volumetric
preparations of it are refused; and the equivalence point's resolution depends on how `add_titrant` is driven.

## Uncertainty and applicability
Every step now carries how far its model is being trusted and any uncertainty its source states. Only two situations
in this installation state one: ethanol/water distillation (0.004 mean / 0.016 max vapour mole fraction, 0.1 °C) and
pH between 0.15 and 0.5 mol/kg ionic strength (at least 0.05 pH). Everywhere else the statement says plainly that no
uncertainty is cited. Nothing is manufactured.

---

# 2026-12-23: the four recovered branches, integrated

## What this stretch did
All four parked branches were verified and merged. Verifying them is what found most of what follows: four defects
came out of writing tests for work that already looked finished, and one came out of looking at the page.

| Defect | How it showed | Fix |
|---|---|---|
| The report page never rendered the generated procedure | Procedures were produced and returned in `report.procedure`, and nothing displayed them | `VirtualProcedure.tsx`, with the grounding on every step and check |
| Three colour classes named tokens the theme does not define | Tailwind drops an unknown token silently, so "VLab can run this" and "VLab cannot do this" rendered identically | Real tokens, plus a test that reads `tailwind.config.js` and fails on any such class. It found the third one itself |
| The distillation dry run passed parameters the operation does not take | Every distillation reported a model limitation that had in fact never been tested: `KeyError: 'receiver_id'` | The operation's own parameter names. The step now runs, and where it still cannot, the reason is the engine's applicability statement |
| A Python exception's text was shown to the reader | `This step could not run with those settings (KeyError: receiver_id)` | The cause goes to `details`; a new test reads every prose field of every generated procedure and fails on any code identifier |
| The procedure retargeted onto a reagent | "Make 100 g of soap from olive oil and sodium hydroxide" produced a procedure for **making sodium hydroxide** | `_pick_target` no longer falls back to a starting material; the identity gap is reported instead |

## Two capability gaps closed
- **A missing hazard record withheld knowledge, not just guidance.** "Tell me about menthol" answered; "characterise
  menthol and predict its NMR" withheld everything, because a bench family happened to match the second wording. The
  refusal still stands and still carries no steps, amounts or procedure — `generate` fails closed on the same screen,
  and the composer asserts that rather than assuming it — but the constants now follow the refusal on the page. A
  *sourced* refusal still carries nothing with it; both are tested.
- **Blending to a stated target.** "Blend a 30% and a 70% solution to get 500 g at 45%" asked the user for portions
  it had enough to compute. The lever rule gives them exactly (312.5 g and 187.5 g; 312.5·0.30 + 187.5·0.70 = 225 =
  500·0.45). A target outside the two sources is refused with the reason, not treated as missing input.

## Unseen objectives
24 objectives never used during development, in
`virtual-experiment-2026-12-22.unseen-objectives-2.txt`: 2 SUPPORTED, 3 PARTIAL, 9 ANALYSIS, 5 WITHHELD,
3 UNSUPPORTED, 2 NEEDS_INPUT. Nothing fell back to a generic capability message. The five refusals are all the
hazard screen, four of them for substances with no record (fail closed) and one sourced.

## What this says about the remaining limits
The commonest reason a benign objective cannot run is not the science but the **hazard register**: sodium
thiosulfate, barium chloride, ammonium sulfate and menthol are all ordinary bench reagents with no GHS record on
file, and VLab stops rather than guess. That is the correct behaviour and it is also the single biggest limit on
coverage. Records are reference data and must be sourced one at a time; they were not added speculatively here.

## Full suite, 2026-12-23, commit 87db9c3f (cloud container, no servers running)
`5937 passed, 142 failed, 28 skipped, 151 errors in 22:51`. **No failure is in the virtual-experiment area**; the
failures are integration (69), scientific packs (30), unit (13), security (11), e2e (8), acceptance (5), posix (4),
performance (2), and they are dominated by runtimes this container does not have — xTB, PySCF and the benchmark
packs that install into their own virtual environments. The first run of this suite was discarded because a
development server was holding port 8000 and the shared data directory; it reported 8 extra failures that are
nothing but that contention.

Comparison against the parked checkpoint `5741636b` on the subset where it mattered most — `tests/security/` plus
`test_gap198r1_identity.py` — gives **26 failed at the checkpoint, 12 failed here**. Three tests look new and are
not: `test_hs02_chat_quantum_tool` and `test_hs02_family6_queued_quantum_job` *error* at the checkpoint and *fail*
here, both for the same reason, `xTB runtime is required for this acceptance test`.

Green on the area this work touched: `test_virtual_experiment_composer.py`, `_procedure.py`, `_diagnosis.py`,
`_review_findings.py` and `tests/integration/test_virtual_experiments_api.py` — 366 passed; the procedure module
alone 286; `node --test tests/unit/web/*.test.ts` 229 passed; `npx tsc --noEmit` clean.

---

# 2026-12-23 (second): why "make paracetmol 500mg" fell through

The running Windows app was on `fd3c942e` with `identity_match: true`, so this was not a stale build. The objective
in the screenshot was misspelled, and three separate defects turned one typo into a generic capability message.

## 1. The spelling corrector refused a correction it could make safely
`_correct_spelling` required the **last four characters to match exactly**. That rule exists for a good reason --
nitrate/nitrite, chlorite/chloride, butane/butene, ethanol/ethanal all turn on the ending -- but comparing raw
tails fails for any letter dropped *inside* the word: "paracetmol" ends `tmol`, "paracetamol" ends `amol`. The
candidate was found by difflib and then thrown away.

The intent is now stated directly: the **chemical ending class** must agree, the first letter must agree, and the
word must be within a bounded edit distance that counts a swap of two neighbouring letters as one slip (so
"soduim" is one edit from "sodium", not two). The existing ambiguity guard still refuses to choose when two
candidates resolve to different structures, which is what keeps "ethonal" from becoming either ethanol or ethanal.

Measured: 9 of 10 common typos now read correctly; 0 of 20 correctly spelled names are touched.

## 2. The corrector could rewrite ordinary English
Widening the search exposed a flaw that was already there, masked by a tighter cutoff. The vocabulary holds 77 base
forms, so any inflection looks like a misspelling. `make 100 mL of 0.1 M KCl by diluting 1 M KCl` became
`... by dilution 1 M KCl`, which parsed as making the solution **stronger** -- and VLab correctly refused a
question its own spelling corrector had asked it. Inflected forms of known words are now left alone. This was
caught by the 450-objective corpus, not by a test, and now has one.

## 3. A name in front of its amount was never recorded
`_unknown_things` only looked for a name *after* a quantity ("100 g of milk"). In "make foobarium 500mg" the name
comes first, so nothing was recorded as unknown, the diagnosis layer had nothing to report, and the answer
described the bench instead of the name. Unknown names are now captured on either side of the amount, and an
UNSUPPORTED answer **leads with the identity gap** rather than with a sentence about what the bench can do.

## Procedure generation is no longer gated on a bench family
It is now offered wherever the objective is about the substance itself, and withheld where it would answer a
different question: the user ruled a method out (the constraint is exactly what could not be met), or asked for a
*solution* rather than the substance ("make 100 mL of 0.1 M KCl by diluting 1 M KCl" is not answered by
synthesising potassium chloride). Both readings come from the reading, not from a list of objectives.

Over the 450-objective corpus this moves **10 results from UNSUPPORTED to ANALYSIS**, two of them gaining a
reference-grounded procedure, and changes nothing else.

## Two more things the page was getting wrong
- A corrected spelling reached the Builder's disclosures and nowhere else, so ANALYSIS, WITHHELD and UNSUPPORTED
  answers re-read the user's word **in silence**. Every answer now carries `reading_notes`, shown above the answer.
- The ANALYSIS heading said "There is no procedure to run for this one" **while printing a full procedure
  underneath**. Both halves had been written truthfully at different times. The heading is now chosen by whether a
  procedure is there.

## Browser verification, unseen objectives, commit 1b5c232e
| Objective | Result |
|---|---|
| `make 2 g of asprin` | read as aspirin, disclosed, procedure generated |
| `make 250 mg of ibuprofin` | read as ibuprofen, disclosed, analysis (a formulated product has no route) |
| `prepare 5 g of zorbonium chloride` | "VLab does not recognise this substance", identity gap leads |
| `Make 1 L of 0.9% saline for injection` | identity gap: no structure for "saline", with alternatives offered |
| `synthesise 15 g of ethyl benzoate` | guidance withheld by the hazard screen |
| `Purify 40 g of crude naphthalene by sublimation` | guidance withheld, sourced |
| `grow 25 g of ammonium sulphate crystals` | British spelling resolved; withheld for the missing GHS record |
| `Work out the pH of 0.02 M sodium acetate` | planned, PARTIAL |

## Full suite after these fixes, commit 7c39fbe0
`5961 passed, 142 failed, 151 errors` against the clean baseline's `5937 passed, 142 failed, 151 errors`:
**no new failure, 24 more tests passing.** The raw run reported 150 failures; the extra 8 are
`tests/test_live_studios_qualification.py`, which skip when nothing is listening and fail when a development
server is, as it was during browser verification. With the servers stopped they skip, as before.
