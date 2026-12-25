# Independent reference checks of the virtual bench

Written 2026-12-23. Suite: `tests/scientific/test_virtual_experiment_reference_checks.py` (616 checks, all passing).
Module under review: `vqclab_scientist.virtual_experiment.operations` (the bench) and the engines it calls in
`vqclab_formulation.bench_physics`. Companion module delivered with it:
`vqclab_scientist/virtual_experiment/uncertainty.py`.

## Why this suite exists, and what makes it different

The bench's existing suites are good, but most of them are *self-consistency* checks: they call a bench operation and
compare the answer with what the same engine computes when called directly. That catches wiring mistakes. It cannot
catch a wrong model, a wrong unit inside the engine, or a quadrature that has been wrong since it was written.

Every expected number in this suite is obtained by a **second route**: a definition, a library function in this
installation called by a different entry point than the bench uses, a quadrature of a different kind, an analytic
solution written out in the test file, or a hand mass balance. Nothing is compared with a stored output of a previous
run, and no number is taken from memory.

### Rule on reference values

Every reference below is one that can be pointed at — either a function in this installation, or a consequence of a
definition. Two things were **deliberately not done**:

- No literature value was quoted from memory. Where a published figure is used (the ethanol/water azeotrope) it is
  cited as *this repository's own register*, with the file and line where the repository states it and attributes it,
  and the document says plainly that it was not re-read from the original compilation.
- No check was invented for a quantity whose reference could not be sourced. The list of what was therefore left out
  is in [What is not verified here](#what-is-not-verified-here), and it is not short.

## The reference routes

| Tag | Reference | Where it comes from |
|---|---|---|
| R1 | Molar mass | `chemicals.elements.molecular_weight(nested_formula_parser(formula))` — IUPAC standard atomic weights as distributed with `chemicals`. The bench uses RDKit `Descriptors.MolWt`; no table is shared. Formulas are written out in the test file. |
| R2 | Definition of molarity / mass fraction / stoichiometry | m = c·V·M; w = Σmᵢwᵢ/Σmᵢ; one mole of OH⁻ per mole of monoprotic acid. No source needed. |
| R3 | Aqueous solution density | `thermo.electrochem.Laliberte_density(T, ws, CASRNs)` called directly — it looks its own coefficients up by CAS from the `thermo` data file, whereas the bench assembles its own table (`bench_physics._laliberte_table`) and calls `Laliberte_density_mix`. Underlying source for both: Laliberte, *J. Chem. Eng. Data* **54**, 1725 (2009). |
| R4 | Water density | `chemicals.iapws.iapws95_rho(T, 101325)` — IAPWS-95. |
| R5 | Aqueous solution heat capacity | `thermo.electrochem.Laliberte_heat_capacity(T, ws, CASRNs)` called directly. Not the bench's route: see finding F-1. |
| R6 | Enthalpy of liquid water | `chemicals.iapws.iapws95_properties(T, 101325)[3]`. |
| R7 | Quadrature | `scipy.integrate.quad` (adaptive Gauss–Kronrod, 1e-12). The bench uses fixed 4-point Gauss–Legendre on ≤20 K panels (`bench_physics._integral`). |
| R8 | Enthalpy of vaporisation of water | `thermo.EnthalpyVaporization(CASRN='7732-18-5')` called directly. The bench uses the Clapeyron identity on the IAPWS-95 saturation line. |
| R9 | Ionisation constant of water | `thermo.electrochem.Kweq_IAPWS(T, ρ)` with ρ from IAPWS-95 (Bandura & Lvov, *J. Phys. Chem. Ref. Data* **35**, 15 (2006)). pH of pure water = pKw/2 follows from the charge balance. |
| R10 | pH of pure water at 25 °C is 7.00 to two decimals | Definitional/textbook, and it is what R9 gives (pKw = 13.9945 → 6.9973). |
| R11 | Davies activity coefficients | log₁₀γ = −A z²(√I/(1+√I) − 0.3 I), with A built in the test file from `scipy.constants`, `iapws95_rho` and `chemicals.permittivity.permittivity_IAPWS`. The equation is quoted by the module's own cited source (IUPAC Compendium of Analytical Nomenclature ch. 3 eq. 3.10); it is written out again rather than called from the module. |
| R12 | pKa values | The bench's own cited register `bench_physics.ACID_BASE_SYSTEMS`, read through `pka_at` (acetate: Goldberg, Kishore & Lennen, *J. Phys. Chem. Ref. Data* **31**, 231 (2002)). Checking the solver against the constant it was given is the point: theory says what the answer must be in the limit. |
| R13 | Henderson–Hasselbalch | pH = pKa + log₁₀([A⁻]/[HA]); for a weak acid alone pH = ½(pKa − log₁₀c). **An approximation, not a reference** — the deviation it must show is derived in the test and checked against. |
| R14 | Aqueous solubility | `vqclab_formulation.unit_ops.lookup_aqueous_solubility` — the bench's own cited curves (CRC Handbook; IUPAC-NIST SDS vol. 47; Archer (2000); NIST TRC ThermoML — provenance in `SOLUBILITY_SOURCES.md`). The curve is the datum; the *mass balance built on it* is what the tests recompute by hand. |
| R15 | Modified Raoult's law with UNIFAC (Dortmund) | Written out in the test file: groups from `thermo.unifac.UNIFAC_group_assignment_DDBST`, γ from `UNIFAC.from_subgroups`, p_sat from `thermo.VaporPressure`, bubble temperature from a `brentq` written there. The bench reaches the same physics through `vqclab_process.activity_flash.ActivityFlash` and a solver of its own. |
| R16 | Ethanol/water azeotrope at 101.3 kPa: 78.1 °C, 95.5 wt % ethanol | **This installation's own cited register**, in the reference header of `tests/scientific/test_activity_flash_references.py` (its R1), where it is attributed to the CRC/Lange azeotrope tables. Cited here as the repository's register. It was **not** re-read from CRC or Lange. |
| R17 | Element composition and formal charge | `chemicals.elements.nested_formula_parser` on formulas written out in the test file, and the formal charge counted from the SMILES text. Neither goes through RDKit or the bench. |

---

## The checks

Agreement is the **worst case observed over all parametrised cases** of that check, bench value against the
independent value.

### A — Solution preparation

| # | Quantity | How the bench computes it | Independent reference | Agreement observed | Tolerance | Why that tolerance |
|---|---|---|---|---|---|---|
| A1 | Solute mass and amount for a stated molarity, 17 solutes × 5 concentrations × 3 volume/temperature pairs = **255 preparations** | `charge_solution` → `bench_physics.solution_requirements`: m = c·V·M with M from RDKit, water from the Laliberté density iterated to a fixed point | m = c·V·M with M from R1 (R2) | **1.19 × 10⁻⁵ relative** | 1 × 10⁻⁴ rel | The only legitimate difference is the molar-mass table: RDKit quotes `MolWt` to three decimals, 2 × 10⁻⁵ relative at M = 58. Plus the bench's 1 × 10⁻⁶ g item rounding (2 × 10⁻⁷ relative on the smallest preparation here). 1 × 10⁻⁴ is ~5× the larger and would still catch a wrong hydrate, a wrong charge or a factor of two. |
| A3 | Concentration of a weigh-dissolve-make-up preparation | `charge` + `set_temperature` + `make_up`, concentration = n/V with V from the density correlation | n = c·V·M (R2), V the volume the bench reports | within tolerance (4 cases) | 2 × 10⁻⁴ rel | Set by the 1 × 10⁻⁶ g item rounding and the six-significant-figure rounding of the reported volume and concentration. |
| A4 | Refusal where no cited density exists; mass-percent route unaffected | `solution_requirements` returns `water_mass_g = None` → `DENSITY_DATA_UNAVAILABLE` | Definition of a mass percentage (R2) | exact | 1 × 10⁻⁹ rel | Arithmetic, not a model. See finding F-4. |

### B — Density

| # | Quantity | How the bench computes it | Independent reference | Agreement observed | Tolerance | Why that tolerance |
|---|---|---|---|---|---|---|
| B1 | Density of an aqueous solution, 8 salts × 4 mass fractions × 3 temperatures = **96 cases** | `measure_density` → `liquid_volume_ml` → own coefficient table → `Laliberte_density_mix` | `Laliberte_density(T, ws, CASRNs)` (R3) | **4.98 × 10⁻⁶ g/mL** | 1 × 10⁻⁵ g/mL abs | Both routes evaluate the same published correlation, so only arithmetic should differ. The bench reports the observation to six significant figures = 5 × 10⁻⁶ g/mL at 1 g/mL; the tolerance is twice that and nothing more. It is **not** a physical tolerance: agreement of the correlation with measured density is checked against Pitzer et al. in `test_bench_physics.py` and is not re-done here. |
| B2 | Density of pure water, 8 temperatures from 1 to 99 °C | same, IAPWS-95 branch | `iapws95_rho(T, 101325)` (R4) | **4.1 × 10⁻⁷ g/mL** | 1 × 10⁻⁵ g/mL abs | As B1. |

### C — Heat capacity

| # | Quantity | How the bench computes it | Independent reference | Agreement observed | Tolerance | Why that tolerance |
|---|---|---|---|---|---|---|
| C1 | Effective Cp of an aqueous solution, read back from the heat reported for a 2 K step; **57 cases** | `_laliberte_cp`: Laliberté solute terms **plus the IAPWS-95 water term** | `Laliberte_heat_capacity(T, ws, CASRNs)` (R5) | **4.41 × 10⁻⁴ relative** | 1 × 10⁻³ rel | Looser than B1 on purpose, and for a real, deliberate difference — see **finding F-1**. 1 × 10⁻³ is ~2× the largest value C2 permits, still tight enough to catch a wrong coefficient column or a J/kg-for-J/g slip. |
| C2 | The same, with the water term swapped to IAPWS-95 (i.e. the bench's actual formula, reassembled from `Laliberte_heat_capacity` plus the two water Cp routes) | as C1 | `Laliberte_heat_capacity` + (Cp_water,IAPWS − Cp_water,Laliberté)·(1−w) (R5, R4) | **3.58 × 10⁻⁶ relative** | 1 × 10⁻⁴ rel | Five times tighter than C1. If C2 passes, the whole of the C1 gap is the water term and nothing else; a second unexplained difference would fail C2 while C1 still passed. |
| C3 | No heat is stated outside the published Cp window (CaCl₂ at 20 °C, MgSO₄ at 20 °C, NH₄Cl at 60 °C) | `_laliberte_gap` returns a gap → `energy_kj` is `None` and the reason names the window | the published windows in `thermo`'s Laliberté data (R5) | refused in all 3 | n/a | A correlation evaluated outside its window still returns a number; the check is that the bench does not pass that number off as a result. |

### D — Heating energy

| # | Quantity | How the bench computes it | Independent reference | Agreement observed | Tolerance | Why that tolerance |
|---|---|---|---|---|---|---|
| D1 | Heat for a temperature change, 7 solution cases (heating and cooling) | `heat_vessel` → `_sensible_heat_j` → fixed GL-4 on ≤20 K panels | `scipy.integrate.quad` of the **bench's own** Cp(T) (R7) | **1.2 × 10⁻⁶ relative** | 1 × 10⁻⁵ rel | This isolates the *quadrature*: same integrand, different rule. The observation is rounded to six significant figures (5 × 10⁻⁷ rel) and GL-4 on a 20 K panel of a function this smooth is good to ~10⁻⁹, so the tolerance is set by the rounding with two orders of margin. |
| D2 | The same heat | as D1 | `quad` of `Laliberte_heat_capacity` (R5 + R7) | **3.23 × 10⁻⁴ relative** | 1 × 10⁻³ rel | Both rule and heat capacity now independent, so the residual is finding F-1 carried through the integral. Same reasoning as C1. |
| D3 | Heating pure water, 4 cases | as D1, IAPWS-95 enthalpy branch | h(t₁) − h(t₀) from `iapws95_properties` (R6) — no quadrature at all | **8.9 × 10⁻⁷ relative** | 1 × 10⁻⁵ rel | Six-significant-figure rounding with margin. A model that matched a quadrature but not the enthalpy difference would mean the bench's Cp and h were inconsistent. |
| D4 | The boiling point bounds the heating of an aqueous solution; 4 target temperatures | `heat_vessel` → `_check_liquid_range` → `_boiling_limit_c` | `iapws95_Tsat(101325) − 273.15` (R4), and "water boils at 100 °C" (R10) | bench **99.97430 °C**, IAPWS **99.97430 °C** (identical); 99.0 and 99.9 °C compute, 100.0 and 110.0 °C refuse with `ABOVE_BOILING` | 1 × 10⁻⁹ °C against IAPWS; 0.03 °C against 100 °C; effective Cp must lie in 3.0–4.3 J/(g K) | The boiling point is the same function in both routes, so only arithmetic may differ. The 0.03 °C against the textbook 100 °C is the difference between the old one-atmosphere definition and IAPWS-95's saturation temperature at exactly 101325 Pa — it is **stated, not tolerated**. See the note below on why this guard matters. |
| D5 | Blending cannot push an aqueous mixture past boiling either | `adiabatic_combine` → the same guard | the same | 99 + 95 °C blends to 97.0 °C; 100.5 + 95 °C refuses with `ABOVE_BOILING` | the blend must land strictly between the two | Both routes into the sensible-heat integral carry the guard, so neither can reach a vapour heat capacity. |

**Why D4 and D5 matter, and what was found.** `iapws95_properties(T, 101325)` returns the *vapour* heat capacity above
the saturation temperature — 2.08 J/(g K) instead of 4.22 — and several of Laliberté's published heat-capacity windows
reach 120 or 140 °C (KCl's reaches 140 °C). A solution Cp evaluated at 110 °C would therefore silently mix a vapour
water term into a liquid solution and roughly halve the answer. This was checked explicitly, by both routes that
integrate a heat capacity and by reading the effective Cp back out of the reported heat: **the hazard is not reachable.**
`heat_vessel` and `adiabatic_combine` both call `_check_liquid_range`, which refuses at or above the boiling limit for
any aqueous liquid. D4 and D5 now pin that down so a future change cannot quietly remove it.

### E — Acid–base

| # | Quantity | How the bench computes it | Independent reference | Agreement observed | Tolerance | Why that tolerance |
|---|---|---|---|---|---|---|
| E1 | pH of pure water at 10, 25, 40 °C | `solution_ph` → `_speciate`: `brentq` on the charge balance in pH with the ionic strength iterated inside | pKw/2 from `Kweq_IAPWS` with IAPWS-95 ρ (R9) | **2.51 × 10⁻⁴ pH** | 1 × 10⁻³ pH abs | The bench rounds the reported pH to three decimals, so 5 × 10⁻⁴ is unavoidable. The tolerance is that with no slack for anything else. |
| E2 | pH of pure water at 25 °C is 7.00 | as E1 | R9 and R10 | 6.997 → rounds to **7.00** | 1 × 10⁻³ pH against pKw/2; 0.005 against 7.00 | 0.005 is what "to two decimal places" means. Both are asserted, because 6.997 is the honest number and 7.00 is the familiar one. |
| E3 | pH of a strong acid, 7 molalities from 10⁻⁴ to 0.2 mol/kg × 2 temperatures | as E1 | the charge balance written out in the test: root in m_H, I iterated outside, γ₁ from R11, Kw from R9 | **4.73 × 10⁻⁴ pH** | 1 × 10⁻³ pH abs | As E1. Strong statement: the reference solves the same equations by a *different arrangement*, so it would not reproduce a sign error, a mis-scaled activity term or a molarity-for-molality confusion. |
| E4 | pH of a weak acid (acetic), 5 concentrations | as E1, with pKa from R12 | (a) full charge balance written out in the test; (b) Henderson–Hasselbalch with the deviation **predicted in advance** | (a) **3.71 × 10⁻⁴ pH**; (b) see below | (a) 1 × 10⁻³ pH; (b) 0.004 pH on the predicted gap | (b) is the sharper test. HH assumes [HA] = c; the gap is exactly −½log₁₀(m_HA/c), computed from the same constant. Observed vs predicted: 0.001 M → 0.0290/0.0291 · 0.005 M → 0.0135/0.0131 · 0.01 M → 0.0090/0.0093 · 0.05 M → 0.0045/0.0042 · 0.1 M → 0.0030/0.0030. Agreeing with the approximation would have been the weaker claim. |
| E5 | pH of an acetate buffer, 3 concentrations at 1:1 and 4 ratios from 1:10 to 10:1 | as E1 | (a) full charge balance written out in the test; (b) at ratio 1, pKa + log₁₀γ(1−) with γ from R11 at the ionic strength the bench reports | (a) **4.13 × 10⁻⁴ pH**; (b) **1.86 × 10⁻³ pH** | (a) 1 × 10⁻³ pH; (b) 0.006 pH | (b) is the "buffer against its own cited pKa" check: at ratio 1 theory leaves only the activity term. That term is −0.107 pH at 0.1 mol/kg, so 0.006 pins it to ~6 %. See **finding F-2** on why the closed form is only asserted at ratio 1. |

### F — Titration

| # | Quantity | How the bench computes it | Independent reference | Agreement observed | Tolerance | Why that tolerance |
|---|---|---|---|---|---|---|
| F1 | Equivalence volume, read off the bench's own pH log as the steepest interval; 4 cases (weak and strong acid, two amounts) | `add_titrant` evaluates `solution_ph` on a sin²-spaced grid per call; the test calls it in 1 mL steps centred on the expected end point so the log is dense there | n(acid)/c(titrant) (R2) | **0.0085 mL on 15–25 mL (0.03–0.06 %)** | 0.05 mL abs | Set by the sampling of the bench's own curve: the steepest point is read at the midpoint of an interval ~0.02 mL wide, and near a jump of this shape that midpoint sits a fraction of an interval below the inflection. 0.05 mL is ~6× what the discretisation costs and would still catch a factor-of-two stoichiometry error or a molarity read as a molality. |
| F2 | pH at half-equivalence | as F1 | pKa (R12) + log₁₀γ(1−) (R11) at the ionic strength the delivered volume sets — no bench quantity enters it | bench 4.6830, reference 4.6824 → **6 × 10⁻⁴ pH** (pKa is 4.756) | 0.004 pH abs | Rounding (5 × 10⁻⁴) plus the small part of I carried by H⁺ and the interpolation onto exactly half. The term being checked is −0.073 pH, so 0.004 proves it to ~5 %. |
| F3 | Shape: a strong acid jumps harder than a weak one at the same equivalence volume | as F1 | textbook qualitative statement; the factor is not predicted to a number | peak slope ratio ≫ 2 | ratio > 2 | Deliberately qualitative. A bench that had collapsed both acids onto one model would fail it; putting a number on the ratio would be a claim this suite cannot source. |

### G — Crystallisation, evaporation and recovery

| # | Quantity | How the bench computes it | Independent reference | Agreement observed | Tolerance | Why that tolerance |
|---|---|---|---|---|---|---|
| G1 | Crystals and dissolved solute on cooling a saturated solution, 7 cases | `set_temperature` → `execute_equilibrium_dissolution` | hand mass balance on the cited solubility at **both** temperatures (R14) | **2.84 × 10⁻¹⁴ g** | 1 × 10⁻⁵ rel / 1 × 10⁻⁴ g abs | Arithmetic on the same two cited numbers; only the bench's 1 × 10⁻⁶ g item rounding and the six-figure observation rounding separate the routes. **Nothing physical is tolerated here** — the solubility curve is the datum, and its agreement with measurement is the business of `SOLUBILITY_SOURCES.md`. What is established is that the operation does the balance and no more. |
| G2 | Crystals, dissolved solute and heat on evaporating water, 5 cases | `evaporate_water` | mass balance as G1; heat against `EnthalpyVaporization` called directly (R8) | mass **1.78 × 10⁻¹⁵ g**; heat **3.7 × 10⁻⁶ relative** | mass as G1; heat 1 × 10⁻⁴ rel | The two latent-heat routes (Clapeyron on the IAPWS-95 saturation line vs. a fitted correlation) agree to ~10⁻⁶ relative, so the heat tolerance is the observation rounding alone. |
| G3 | Dry product mass through dissolve-hot → cool → filter → dry | four operations in sequence | hand balance end to end: cited solubility at the cold temperature, the filtration split asked for, the residual moisture asked for | within tolerance | 0.01 g on ~20 g (5 × 10⁻⁴ rel) | Covers the bench's re-equilibration of the mother liquor retained in the cake — physics the hand balance also includes, so it is accounted for rather than tolerated. |

### H — Distillation

| # | Quantity | How the bench computes it | Independent reference | Agreement observed | Tolerance | Why that tolerance |
|---|---|---|---|---|---|---|
| H1 | Bubble temperature of the charge, 5 ethanol/water compositions | `batch_distill` → `_BoilingLiquid.bubble`: `brentq` on log(Σγxp_sat/P) through `ActivityFlash`'s objects | modified Raoult written out in the test: DDBST groups, `UNIFAC.from_subgroups`, `VaporPressure`, own `brentq` (R15) | **1.64 × 10⁻⁴ °C** | 0.01 °C abs | Same bubble-point equation, different solver — only arithmetic may differ, and the observation's six-figure rounding bounds it. |
| H1 | First-drop vapour composition, same 5 compositions | the integrated distillate of a small cut | y from the same independent Raoult calculation (R15) | **0.087 wt % at a 0.1 mol % cut**; **4.7 × 10⁻⁴ wt % after Richardson extrapolation from 0.2 % and 0.1 %** | 0.1 wt % raw, 0.02 wt % extrapolated | The raw tolerance is the first-order depletion offset the finite cut still carries (observed 0.007–0.087 wt %); the extrapolated tolerance is what remains once that offset is removed. Both are arithmetic. **Neither is a claim about how well UNIFAC describes ethanol/water** — the bench states that separately as its cited deviation from Kamihama and Tsanas, and this suite does not re-measure it. |
| H2 | Azeotropic composition and temperature | `find_binary_azeotropes`: roots of y−x through the same activity model | (a) the installation's cited register, 78.1 °C and 95.5 wt % (R16); (b) the independent Raoult route (R15) | bench **95.564 wt %, 78.249 °C**; cited 95.5 wt %, 78.1 °C → **0.064 wt %, 0.149 °C**. Independent route **95.564 wt %, 78.249 °C** → **< 0.001 wt %, < 0.001 °C** | (a) 0.5 wt %, 0.3 °C; (b) 0.05 wt %, 0.05 °C | (a) is **physical**: modified UNIFAC (Dortmund) is predictive, not fitted to this binary, and the repository's own activity-flash suite places azeotropes within 0.3–0.6 K. (b) is arithmetic: the same equations, a different solver. See **finding F-3** on what (b) does and does not prove. |
| H3 | A charge already at the azeotrope is reported as unchangeable | `batch_distill` detects `charge_at_azeotrope` | the azeotropic composition itself | distillate and residue both within 0.2 wt % of the charge | 0.2 wt % abs | Covers the Rayleigh integration's own drift over a 10 % cut at a composition where dn is nearly proportional to n. |

### K — Blending, washing, reading a density

| # | Quantity | How the bench computes it | Independent reference | Agreement observed | Tolerance | Why that tolerance |
|---|---|---|---|---|---|---|
| K1 | Blend strength, density, volume and molarity, 6 mass/fraction pairs | `blend`: merge items, then `_liquid_density` | lever rule w = Σmᵢwᵢ/Σmᵢ (R2); `Laliberte_density` directly (R3); n/V with M from R1 | strength **1.7 × 10⁻¹⁶ rel**; density **4.85 × 10⁻⁶ g/mL**; volume **7.3 × 10⁻⁷ rel**; molarity **7.3 × 10⁻⁷ rel** | strength 1 × 10⁻⁶ rel; density 1 × 10⁻⁵ g/mL; volume and molarity 2 × 10⁻⁵ rel | The lever rule is not a model — it is what a mass fraction means applied to a mass balance — so the only tolerance it needs is the six-significant-figure reporting rounding. Density as B1. A blend is where a lever-rule slip and a density slip would show up together, so all four are asserted on the same step. |
| K2 | Dilution with pure water (the w₂ = 0 limit) | as K1 | lever rule (R2) | within tolerance | solute mass 1 × 10⁻⁹ rel; strength 1 × 10⁻⁶ rel | The solute mass must not move *at all*: it is the same material in more water, so any change would be a conservation failure, not a modelling difference. |
| K3 | Temperature and heat when two solutions at different temperatures are blended, 3 cases | `adiabatic_combine` → the same GL-4 sensible-heat integral | root of m_a∫Cp_a dT + m_b∫Cp_b dT = 0, both Cp from `Laliberte_heat_capacity` (R5) and both integrals from `quad` (R7) | temperature **4.55 × 10⁻³ °C**; heat **2.9 × 10⁻⁴ relative** | temperature 0.02 °C; heat 1 × 10⁻³ rel | This is finding F-1 carried through the energy balance, in the same direction and of the same size as D2. The second assertion pins it down: re-solving the same balance with the *bench's* Cp(T), still by adaptive quadrature, lands within **3.8 × 10⁻⁵ °C** (tolerance 1 × 10⁻⁴ °C), so the 0.02 °C is the known water term and nothing else. |
| K4 | Every number a cake wash reports — solid kept, product lost, loss %, mother liquor removed %, impurity carried away, washings mass, solubility — 5 cases × 5 observations | `wash`: wash water joins the mother liquor, product re-equilibrates against the cited curve, cake drains keeping retention × solid | hand mass balance written out in the test on the cited solubility (R14) | **5 × 10⁻⁵ (g or %)** | 1 × 10⁻⁵ rel / 1 × 10⁻⁴ g abs | As G1: arithmetic on the same cited number. What is established is that the operation does the balance and no more — that nothing is created in the wash, and that the share of product lost really is the share of liquid that drained away. |
| K5 | A wash large enough to dissolve the whole crop | as K4 | the same balance, in the regime where s·water/100 exceeds the crop | exact | 1 × 10⁻⁶ g abs | A balance, not a model. The right answer is a zero cake and a 100 % loss, not a small loss; this is the case a naive retention model would get wrong. |
| K6 | Density of a blend, read with `measure_density` on the vessel the blend was made in | `_liquid_density` on the merged contents | `Laliberte_density` at the blended strength (R3) | within tolerance | 1 × 10⁻⁵ g/mL abs | Also excludes the two plausible wrong answers explicitly: the two arms differ by > 0.03 g/mL, and the bench's figure must be more than 10⁻³ g/mL away from either arm's density, so it cannot be reading one arm or averaging their densities. |

### I — Conservation over long random sequences

| # | Quantity | How the bench computes it | Independent reference | Agreement observed | Tolerance | Why that tolerance |
|---|---|---|---|---|---|---|
| I1 | Total mass, **each element separately**, and net formal charge, after 22–29 random operations per seed × 12 seeds | the bench's `conservation` tracks grams only: charged in, held in vessels, removed as vapour | a ledger kept in the test of the grams of each element charged in, with element fractions from R17 and vapour counted as water | mass **2.27 × 10⁻¹³ g**; every element within tolerance; net charge **exactly 0** | mass and each element: max(1 × 10⁻³ g, 2 × 10⁻⁶ rel); charge 1 × 10⁻⁹ mol | Mass is the bench's published contract plus 1 × 10⁻⁶ g item rounding over two dozen merges. Charge is arithmetic: every substance here is electrically neutral, so the sum must be zero, not "close to zero". |
| I1b | Guard: the walk really drives water off and really separates | — | — | 10 of 12 seeds removed water as vapour; `evaporate`, `filter`, `dry`, `wash`, `transfer`, `make_up` all exercised | ≥ 8 of 12 with vapour | Invariants proved over sequences that never removed water would prove much less. |
| I2 | The same invariants after **each** step, 6 seeds | — | per-element recomputation from scratch each step, allowing only what the step legitimately added (a charge) or removed (vapour) | within tolerance | 1 × 10⁻⁴ g per element per step | One item-mass rounding is 1 × 10⁻⁶ g and a step can touch a few dozen items. Step-by-step closes the gap that end-to-end leaves: two errors cannot cancel over a sequence. |

**On what the per-element statement adds.** The bench tracks grams, not atoms. An operation that moved sodium without
moving chlorine would still close the total mass balance. The per-element ledger is the statement that no substance has
been silently turned into another; it bites on the operations that split a vessel (filtration, washing, drying,
evaporation, transfer) and on the dissolution equilibria that re-label solid as liquid. Note also that comparing the
*sum over elements* with the charged mass is identically the mass balance, because the element fractions of one
substance sum to 1 — so only the element-by-element comparison carries content, and that is what the tests assert.

### J — The `uncertainty` module

| # | What is checked | Expected behaviour | Tolerance / criterion |
|---|---|---|---|
| J1 | A cited deviation is reported and quoted | The ethanol/water statement yields `vapour mole fraction: 0.004 mean, 0.016 max` and `boiling temperature: 0.1 C`, each carrying the phrase it was read from | exact match on the values; every value's digits must appear in `quoted_from` |
| J2 | No uncertainty is invented when none is cited | A mass balance yields `uncertainty = None` and a statement ending in the plain sentence | every digit in the statement must already appear in the input text |
| J3 | Outside the cited domain is reported as such | The pH model past 0.15 mol/kg → `OUTSIDE_CITED_DOMAIN` with the cited 0.05 pH floor carried as a `LOWER_BOUND` | exact |
| J4 | An assumed value means the domain is not established | A filtration with an assumed retention → `NOT_ESTABLISHED`, no uncertainty | exact |
| J5 | A fully cited step inside its window → `INSIDE_CITED_DOMAIN` | and still no uncertainty, because Laliberté's correlation carries no stated bound in this installation | exact |
| J6 | `describe` runs on 5 real bench steps and never invents a number | every reported value must be literally present in that step's own text; ≥ 3 of 5 must report none | exact |
| J7, J8 | A text with no number yields nothing; a value is echoed and never dressed with an interval | — | no `±` may appear |
| J9 | **"Not benchmarked" never becomes a number** — two real manifest strings, one of which contains the digits "1H" and "GAP-186" | `DECLARED_NOT_ESTIMATED`, `statements == []`, `largest is None`, statement ends with the plain sentence, declared text repeated verbatim | exact |
| J10 | A declared `+/- 5%` is repeated verbatim *and* offered as a structured number | `DECLARED_BY_CAPABILITY`, value 5.0, unit `%`, `quoted_from` equal to the manifest string | exact |
| J11 | A declared bound in an unusual unit ("within 0.5 Angstrom") is repeated and not converted | verbatim sentence in the statement; any structured number must appear in that sentence | exact |
| J12 | A declared applicability domain is reported as *declared*, not as checked | `DECLARED_BY_SOURCE`, and the statement says VLab "has not checked this step against it" | exact |
| J13 | The declared block overrides any number in the step's other text | a stray "expect errors of 0.05 pH or more" in the limits must not enter an engine step's uncertainty | `"0.05" not in statement` |
| J14 | The ordinary bench path is untouched by the capability path | no `uncertainty` key → the previous behaviour exactly | exact |

---

## `uncertainty.py`: what it reports, and for which engines a real uncertainty exists

The module turns the four provenance fields an engine already reports — `model`, `sources`, `assumptions`, `limits` —
plus, for a capability step, the manifest's own declared `uncertainty` block, into three things: an **applicability**
status, an **uncertainty** (quoted, never computed), and a **statement** a beginner can read. Its one rule is that it
never manufactures an error bar.

### What the survey found (test J15 pins this down)

Every operation was run and described. Across the whole bench, **exactly two situations in this installation produce a
number**:

| Situation | What is reported | Where the number comes from |
|---|---|---|
| Distillation of ethanol + water | `vapour mole fraction: 0.004 on average and at most 0.016`; `boiling temperature: at most 0.1 °C`; status `CITED_IN_SOURCE` | `bench_physics.ETHANOL_WATER_CHECK["statement"]`, the engine's own cited comparison with Kamihama et al. (2012) and Tsanas et al. (2014) |
| pH of a solution whose ionic strength is between 0.15 and 0.5 mol/kg | `at least 0.05 pH`, as a `LOWER_BOUND`; status `CITED_IN_SOURCE`, applicability `OUTSIDE_CITED_DOMAIN` | the limit text of `_acid_base_notes`, which states that above the 0.15 mol/kg to which its cited source describes the Davies equation as successful, errors of 0.05 pH or more are to be expected |

Above 0.5 mol/kg the pH operation **refuses outright** (`IONIC_STRENGTH_OUTSIDE_MODEL`) rather than reporting a wider
bound, which is the better answer.

Everything else — `charge`, `charge_solution`, `set_temperature`, `evaporate`, `filter`, `dry`, `combine`, `make_up`,
`transfer`, `measure_ph` below 0.15 mol/kg, `blend`, `wash`, `measure_density`, `refractometer` — reports
**no uncertainty**, and the statement ends with *"This is a model result; no uncertainty is cited for it."* That is not
a gap in the module; it is the truth about the engines. A mass balance has no error bar, and neither Laliberté's
correlation nor IAPWS-95 nor the solubility curves carry a stated bound anywhere in this installation.

### Applicability statuses, and which steps land in each

| Status | Meaning | Examples from the survey |
|---|---|---|
| `INSIDE_CITED_DOMAIN` | every component is inside the range the cited sources describe | `charge`, `set_temperature`, `evaporate`, `combine`, `make_up`, `measure_density`, `blend`, dilute `measure_ph`, `distil` |
| `OUTSIDE_CITED_DOMAIN` | the engine said in so many words that something is outside, beyond or extrapolated | `measure_ph` at 0.2–0.45 mol/kg |
| `NOT_ESTABLISHED` | nothing cited bounds it: no source at all, or only assumed values | `transfer` (cites nothing), `dry` ("drying stops at the moisture you set"), `wash` and `filter` (retention and recovery are *assumed values, not measurements of any equipment*), `charge_solution` ("the stock solution is taken to be exactly the stated strength") |
| `DECLARED_BY_SOURCE` | an installed capability states the domain it covers; VLab repeats that and has **not** checked the step against it | every capability step (`engines.py`) |

### The capability-step path

A step run by an installed capability carries the manifest's `uncertainty` block verbatim. The module treats that block
as the authority:

- `quantified: false` → status `DECLARED_NOT_ESTIMATED`, **no number at all**, `statements == []`, `largest is None`, and
  the declared sentence repeated so a reader can check it. This holds however many digits the sentence contains — the
  guard case in J9 is a real manifest string, `"1H shifts: empirical increment estimate; not benchmarked in VQCLab
  (GAP-186)"`, which a text-scraping module could turn into "1" or "186".
- `quantified: true` → status `DECLARED_BY_CAPABILITY`, the sentence repeated word for word, and a structured number
  attached only where a recognised phrasing puts one there (`"+/- 5% relative error across 273.15 to 373.15 K vs NIST /
  CRC handbook"` → 5 %).
- When a declared block is present the bench's own limit sentences are **not** also scraped for numbers (J13). Mixing a
  pH model's error floor into an NMR engine's uncertainty would be manufacturing.

Surveying the manifests installed in this repository, the great majority declare
`"NOT_QUANTIFIED: no system-specific validated uncertainty record; convergence or method choice does not establish
accuracy."` or similar, so for most capability steps the honest output is again that no number exists. A minority
declare real bounds — a relative percentage against NIST/CRC for a transport property, a geometric RMSD against X-ray
structures, numerical tolerances for root-finders — and those are repeated verbatim.

**Recommended (outside this suite's file scope).** `bench_physics.esterification_equilibrium` computes a `model_spread`
— the conversion difference between modified UNIFAC (Dortmund) and original UNIFAC — and refuses above 0.10. That
spread is a legitimate, if weak, indication of model uncertainty, but `op_esterify` does not carry it onto the
`OperationResult`, so `describe` cannot see it. Surfacing it (as a limit sentence naming the number, or as a declared
block) would give esterification the only honest uncertainty it can have.

---

## Findings: where the two routes genuinely differ

These are recorded rather than tolerated away. None is a defect; each is a design decision whose cost is now measured.

### F-1 — The bench's solution heat capacity is **not** `thermo`'s, and differs by up to 4.4 × 10⁻⁴ relative

`thermo.electrochem.Laliberte_heat_capacity` builds the water term from Laliberté's own interpolation of IAPWS-97.
`bench_physics._laliberte_cp` replaces that term with IAPWS-95 at 1 atm, so that an infinitely dilute solution has
exactly the heat capacity of water (its docstring says so). The two water terms differ by up to 4.37 × 10⁻⁴ relative over the
19–51 °C window the Cp checks use (and up to 5.2 × 10⁻⁴ at 60 °C), and the solutions inherit that, almost unchanged: **−1.8 × 10⁻⁴ at 20 °C, −1.4 × 10⁻⁴ at 25 °C, +4.3 × 10⁻⁴ at 50 °C**, almost
independent of concentration (the water term is −1.82 × 10⁻⁴, −1.37 × 10⁻⁴ and +4.27 × 10⁻⁴ at those temperatures).

Consequences, all measured: heating energies differ from a `thermo`-Cp quadrature by up to **3.2 × 10⁻⁴ relative** (D2),
and an adiabatic blend temperature by up to **4.6 × 10⁻³ °C** (K3). C2 and the second K3 assertion establish that this
water term is the *entire* difference — reassembling `Laliberte_heat_capacity` with the IAPWS-95 water term reproduces
the bench to 3.6 × 10⁻⁶ relative, and re-solving the blend balance with the bench's own Cp reproduces its temperature to
3.8 × 10⁻⁵ °C.

**Assessment.** The bench's choice is defensible and arguably better: it gives the right dilute limit. But the bench
cites Laliberté (2009) for its heat capacity without saying that the water term is not Laliberté's. A reader who checked
the bench against `Laliberte_heat_capacity` would find a 4 × 10⁻⁴ discrepancy and have no way to know why. **Recommended
(outside this suite's file scope):** add the substitution to the sources or assumptions text of `heat_vessel` and
`adiabatic_combine`, e.g. "water term from IAPWS-95 rather than Laliberté's interpolation, so that the dilute limit is
exact; this shifts solution heat capacities by up to 0.05 %".

### F-2 — A buffer does not follow pKa + log₁₀(ratio) + log₁₀γ away from 1:1, and should not be expected to

At an analytical base-to-acid ratio of 0.1 and 0.02 mol/kg total acid, the bench gives pH 3.774 while that closed form
gives 3.734 — a **0.040 pH** gap. This is not a bench error. At one pH unit below the pKa, m_H (1.8 × 10⁻⁴) is ~9 % of the
base concentration, so proton transfer shifts the *equilibrium* ratio from 0.100 to 0.110; putting the equilibrium ratio
into the closed form reproduces the bench to 0.001 pH.

**Consequence for this suite.** The closed form is asserted only at ratio 1 (where the shift is 2m_H/c = 1.5 × 10⁻³ pH at
the most dilute case). Every other ratio is checked against the full charge balance written out in the test. The
tolerance was **not** loosened to let the closed form pass at other ratios; a different, correct reference was used.

### F-3 — The independent Raoult route reproduces the bench *exactly*, which limits what H2(b) proves

My hand-written modified-Raoult calculation and the bench's `find_binary_azeotropes` both give 95.564 wt % at 78.249 °C,
agreeing to better than 0.001 wt % and 0.001 °C. That is a real result — it shows my reimplementation is faithful, and
that the bench's hand-rolled `brentq` over `log(Σγxp_sat/P)` and `thermo`'s own objects are solving the same equations
correctly. But it is **not** an independent physical check: both routes use the same UNIFAC-DO parameter set and the same
vapour-pressure correlations shipped with `thermo`. The parameters are the model, and no route inside this installation
can check them.

**The physical check is H2(a) only**, against the repository's cited 95.5 wt % / 78.1 °C — and that agreement
(0.064 wt %, 0.149 °C) is as good as a predictive group-contribution method is entitled to be.

### F-4 — Citric acid has a cited solubility curve but no cited aqueous density, so no volumetric preparation is possible

Discovered while building A1: `charge_solution` refuses every molarity preparation of citric acid with
`DENSITY_DATA_UNAVAILABLE`, because `thermo`'s Laliberté table has no density coefficients for it. This is the bench
behaving correctly — it will not turn a mass into a volume it cannot cite — and A4 now pins the behaviour down, along
with the fact that the gravimetric (mass-percent) route still works and is exact. It is recorded here because it is a
real coverage hole a user will meet: citric acid is in the solubility register and in the acid–base register, so it
*looks* fully supported until someone asks for 0.1 mol/L of it.

### F-5 — The equivalence point can only be read as well as the bench samples its own curve

`add_titrant` puts 12–60 points per call on a sin² grid, which is densest at the two ends of *that call*. Called once for
a 40 mL titration, the grid is at its coarsest exactly where the equivalence point is, and the steepest interval lands
0.33 mL (1.3 %) below the stoichiometric 25.00 mL. Calling it in 1 mL steps around the end point brings that to
0.0085 mL (0.03 %). The model is right; the reported resolution depends on how the operation is driven.

**Assessment.** A guided procedure that titrates in one large addition will show a visibly wrong end point. Worth a
look in the composer (outside this suite's file scope): either step the burette near the expected equivalence volume, or
state the resolution of the curve alongside it.

---

## What is **not** verified here

This section is the honest counterweight to the table above. Everything in it is either outside what a virtual bench can
establish, or has no reference available in this installation.

### Needs a physical laboratory — not checkable by any software

- **That any of these numbers describe a real experiment.** Every check above compares a model with another model, or a
  model with its own definition. Not one gram was weighed. The bench's own limit texts say this per step; this document
  does not improve on that.
- Kinetics of every kind: how long anything takes to dissolve, crystallise, dry, boil or react. The bench states
  equilibrium end states and says so.
- Nucleation, supersaturation, crystal habit and size, inclusion of mother liquor inside crystals.
- Real filtration: channelling, cake compressibility, pressure drop, how the wash is actually poured. The 0.25 g/g
  retention and 98 % recovery are *assumed values*, not measurements of any equipment, and `uncertainty.describe`
  correctly reports such a step as `NOT_ESTABLISHED` (J4).
- Instrument behaviour: balance error, glassware tolerance, pipette and burette tolerance, glass-electrode calibration
  drift, air buoyancy, dissolved gas.
- Losses, spillage, spattering, evaporation from an open vessel, CO₂ absorbed from the air.
- Column behaviour in distillation: there is one equilibrium stage, no reflux, no holdup, no entrainment.
- Solute purity. Every solid is taken to be pure and dry.

### No reference available in this installation — checks deliberately left out

- **The UNIFAC-DO interaction parameters and the pure-component vapour-pressure correlations.** As finding F-3 explains,
  every route to a bubble point in this installation goes through the same parameters. The only outside anchor is the
  repository's cited azeotrope register (R16) and its cited deviation from Kamihama and Tsanas, both of which are used
  as given and neither of which was re-read from the original paper.
- **The Laliberté coefficients themselves.** B1 and C1 check that the bench evaluates them correctly, not that they are
  right. Physical validation against Pitzer, Peiper & Busey already exists in `test_bench_physics.py` and is not
  duplicated here.
- **The solubility curves.** G1, G2 and K4 rebuild the mass balances on them by hand but cannot check the curves. Their
  provenance is in `SOLUBILITY_SOURCES.md`. No second solubility source exists in this installation, so no cross-check
  was attempted; inventing one from memory is exactly what this suite refuses to do.
- **The pKa, ΔH and ΔCp values in `ACID_BASE_SYSTEMS`.** E4, E5 and F2 check that the solver reproduces the constants it
  was given, in limits where theory says what the answer must be. They do not check the constants. Those are
  transcribed in `ACID_BASE_SOURCES.md` and `test_bench_physics.py` already checks pK(T) at other temperatures against
  tabulated values; that is a better check than anything addable here.
- **pH against a standard buffer.** `test_bench_physics.py` checks against NBS SP 260-53 / IUPAC pH(S) standards with a
  0.03 pH tolerance. Those standard values are not reproducible from anything in this installation, so this suite does
  not restate them; it checks the solver against first principles instead.
- **Esterification.** No check was written. The conversion depends on tabulated formation properties and on two activity
  models, and the only outside anchor in the installation is `ETHYL_ACETATE_LITERATURE` — a register of two published
  constants. Rebuilding the equilibrium independently would reuse the same `vqclab_process.liquid_equilibrium` route, so
  it would be an F-3 situation with none of the H2(a) compensation. Left out rather than dressed up.
- **Refractometry, NMR and MS observations.** `calculate_sample_optical_and_bulk_assay` and the spectral operations rest
  on `PURE_REFRACTIVE_INDEX_20C` and on increment schemes. Pure-component refractive indices could be checked against a
  second table if one existed in this installation; none does. No independent route was found for the increment
  schemes, and the manifests themselves declare them "not benchmarked" (see J9).
- **Water's latent heat below 0.01 °C and above 100 °C**, and solution properties outside the published Laliberté
  windows. The bench refuses these (C3), and refusal is the right answer, so there is nothing to compare.

### Limits of the `uncertainty` module itself

- It **reads** stated uncertainties; it does not compute any. For nearly every bench step the honest output is "this is
  a model result; no uncertainty is cited for it", and that is what it says.
- It recognises a fixed set of phrasings (listed in `_PATTERNS`) and a fixed set of units (`_UNITS`). A source that
  states its accuracy in some other wording will have the sentence repeated verbatim but no structured number attached.
  That is a known, deliberate under-report: the alternative — guessing at the number — is the failure mode this module
  exists to prevent.
- It does not propagate uncertainty through a multi-step procedure. Nothing in the bench supports that, and inventing a
  propagation rule over models with no stated bounds would produce an error bar out of nothing.
- The capability-step path (J9–J13) is exercised against the **shape** that `virtual_experiment/engines.py` returns,
  constructed from four `uncertainty_bounds` strings taken verbatim from manifests installed in this repository. At the
  time of writing `engines.py` is on `claude/vx-caps2`, not on this branch, so no live engine run was exercised. When
  the branches merge, one end-to-end check of `describe_operation_result(run_engine_step(...))` should be added.

---

## How to re-run

```
. /home/claude/work/agent_env.sh verify
python -m pytest -q tests/scientific/test_virtual_experiment_reference_checks.py
```

616 checks, ~12 s, no network. Every reference is computed at test time from the installed packages; nothing is read
from a stored expectation file.

## Discrimination: are these tolerances doing any work?

Six mutations were injected into the engines and the suite re-run, to confirm the checks fail when the bench is wrong.
None of these mutations is in the committed code; they were applied in memory for this exercise only.

| Mutation | Size | Checks selected | Result |
|---|---|---|---|
| `_laliberte_density` × 1.0005 | 0.05 % | B1, B2, K1, K6 (111) | **103 fail**, 8 pass. The 8 that pass are B2 — pure water goes through the IAPWS-95 branch, which the mutation does not touch. |
| `_laliberte_cp` × 1.002 | 0.2 % | C1, C2, D1, K3 (124) | **117 fail**, 7 pass. The 7 that pass are D1, and correctly so: D1 integrates the bench's *own* Cp, so a uniform scaling cancels. D1 tests the quadrature; C1, C2 and K3 test the heat capacity, and they catch it. |
| `pkw_at` + 0.01 | 0.01 pH | E1, E2, E3 (18) | **4 fail** (all of E1 and E2). E3's 14 correctly do **not** fail: at ≥ 10⁻⁴ mol/kg the pH of a strong acid does not depend on Kw. |
| `water_latent_heat_kj_g` × 1.001 | 0.1 % | G2 (5) | **all 5 fail** |
| `lookup_aqueous_solubility` × 1.002, bench side only | 0.2 % | G1, G3, K4 (13) | **all 13 fail** |
| `_mw` × 1.001 | 0.1 % | A1, F1 (259) | **255 fail** (all of A1). F1's 4 correctly do **not** fail: the equivalence volume is a ratio of moles to a molarity, and a uniform molar-mass error cancels out of it. |
