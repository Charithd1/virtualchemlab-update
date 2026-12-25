# What works

## 1. A full virtual experiment, start to finish

Goal typed in: *Prepare 125 mL of 0.20 mol/L potassium chloride solution.* VLab worked out the amounts and ran all four steps.

**Weighing step.** The balance shows 1.864 g. By hand: 0.20 × 0.125 × 74.551 = 1.8638 g.

![Balance showing 1.864 g of potassium chloride](screenshots/working/01-weighing-potassium-chloride.png)

**Finished.** 125 mL at 0.2 mol/L, 4 of 4 steps done.

![Finished experiment](screenshots/working/02-experiment-finished.png)

The "Observed" and "Expected" values come from the same model, so they show that the run is consistent. They are not lab measurements.

## 2. Simple calculations match hand checks

| Request | VLab | By hand |
|---|---|---|
| Potassium chloride for 125 mL of 0.20 mol/L | 1.86378 g | 1.86378 g |
| 240 g of 7.5% sugar solution | 18 g sugar, 222 g water | same |
| Dilute 60 g of 20% sugar solution to 8% | add 90 g water | 90 g |
| Mix 150 g water at 60 °C with 250 g at 20 °C | 35.0007 °C | 35 °C |

A larger set of [616 checks](evidence/independent-number-checks.md) against separately calculated values also passes. It understands synonyms and small spelling mistakes too, such as "potasium".

## 3. Quantum chemistry agrees with other programs

These use the PySCF engine on small molecules, on the 18 to 19 December build.

| Check | Largest difference | Limit |
|---|---|---|
| Energy, Hartree-Fock (3 molecules) | 0.0000000034 Hartree | 0.000001 |
| Energy, B3LYP (3 molecules) | 0.0000026 Hartree | 0.0001 |
| Infrared frequencies (3 molecules) | 0.97 cm⁻¹ | 2 |
| Light absorption energies | 0.00013 eV | 0.001 |
| Isotope patterns (3 molecules) | 0.022 percentage points | 0.1 |

The first four compare with other quantum chemistry programs, mainly Psi4. The last compares with IUPAC isotope data. [Records](evidence/benchmarks)

That build passed all its release checks, and I accepted it as the first milestone, "with documented limitations" ([result](evidence/benchmarks/milestone-a-result.md)). The newest build has not been through those checks yet.

## 4. Engineering simulations

Nine add-on packs were installed and checked on screen on 19 December, including heat, stress, flow, electronics and batteries ([details](evidence/benchmarks/engineering-packs-check.md)).

| Heat in a plate | Stress in a beam |
|---|---|
| ![Heat](screenshots/working/03-heat-flow-in-a-plate.png) | ![Stress](screenshots/working/04-stress-in-a-beam.png) |

Battery discharge curve. The laptop lacked free memory to run this inside the app, so it was computed separately and then drawn by the app:

![Battery discharge](screenshots/working/05-battery-discharge-curve.png)

## 5. It says no when it should

- In a separate test, all 10 requests that were hazardous or out of scope were refused.
- If VLab has no safety data for a chemical, it stops and says so instead of guessing.
- It keeps 4 GB of memory free and refuses jobs that would not fit.
