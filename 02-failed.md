# What failed, and why

Items 1 to 4 come from the [23 December audit](evidence/audit-2026-12-23/REPORT.md) of the newest build, and are still open as far as the records show.

## 1. It used a different ingredient from the one asked for

Asked: *Make 6 g of sodium acetate from acetic acid and **sodium bicarbonate**.* VLab planned it with **sodium hydroxide** instead, without saying it had changed the ingredient.

**Why:** the step that picks a reaction looks only at the product, not at the ingredients the user named.

![Sodium hydroxide in the route, although the request says bicarbonate](screenshots/failed/01-wrong-ingredient-used.png)

## 2. Two pages give different answers

The Lab page completes the potassium chloride request. The Procedure page, given the same request, stops and asks for the concentration that is already there. It also shows a "Computed" label although nothing was computed.

**Why:** the Procedure page still uses an older planner.

| Says "Computed" | But execution is disabled |
|---|---|
| ![Computed label](screenshots/failed/02a-procedure-page-says-computed.png) | ![Blocked procedure](screenshots/failed/02b-procedure-page-is-blocked.png) |

## 3. Requests with several steps go wrong

- **Purify benzoic acid, filter, wash and dry:** VLab treats this as a drying job and asks how wet the solid is.
- **Separate salt, then make a solution from it:** it plans only the separation.
- **Recover both solids:** it says "completed", but one solid is still wet and has salt left on it.
- **React two solutions:** it puts both in the same beaker, then blocks itself.

**Why:** the planner picks one type of job and does not link several together.

![VLab asking about moisture instead of planning the purification](screenshots/failed/03-asks-the-wrong-question.png)

## 4. Some materials are not understood

- **Calcium alginate beads:** the name was split into "calcium" and "sodium", so it was refused for the wrong reason.
- **Ceramic disc:** only material properties were given, with no way to make it.
- Some of the general chemistry explanations are too simple or misleading. The audit lists them.

## 5. Two of three comparisons with measured data failed

The limits were fixed before the runs and not changed afterwards ([record](evidence/benchmarks/comparison-with-measured-data.md)).

| Test | Result | Limit | Outcome |
|---|---|---|---|
| Mass spectra, 8 compounds | all 8 within limits | all 8 | **Pass** |
| Proton NMR, 114 values | average error 0.41 ppm | 0.30 ppm | **Fail** |
| Methane ignition time, 19 points | 11 within a factor of 2 | all 19 | **Fail** |

- **NMR:** the simple rules do not cover several ring types, so they get the value for benzene.
- **Ignition:** for the 8 points at about 28 atm, the temperature rise was too small for VLab to report an ignition.

## 6. The full test suite is not clean

On 23 December: **5,961 passed, 142 failed, 151 errors.** The run was on a cloud machine without several engines, such as xTB and PySCF, which probably explains most of the failures. That is not proven until the suite runs on a machine that has them. The latest fixes added no new failures ([details](evidence/guided-lab-evidence.md)).

In a blind test of 80 requests, 53 plans were correct and 12 were correct with a stated gap. Ten were refused or questioned, 3 were wrong but flagged, and **2 were wrong with no warning**. Those errors were then repaired, so a new blind set is needed.

## 7. A bug that was found and fixed

The stress picture had wrong colours: the highest stress was shown in blue. The numbers were right. It was fixed the same day.

| Before | After |
|---|---|
| ![Wrong colours](screenshots/failed/04-wrong-colours-before-fix.png) | ![Correct colours](screenshots/working/04-stress-in-a-beam.png) |
