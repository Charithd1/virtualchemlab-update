# VLab: project update

Dasari Lakshmi Charith. Status as of 25 December 2026. Newest build tested: `d7db6b1d` (23 December).

## Where it stands

**VLab can plan and run simple virtual experiments with correct numbers. It cannot yet turn any making-or-mixing request into a complete, reliable procedure.** That is the main goal, so the project is not done.

| Question | Answer | Proof |
|---|---|---|
| Does the app run? | Yes, on my Windows laptop, in the browser. | [Screenshots](01-working.md) |
| Are the simple calculations right? | Yes. Solutions, dilution and heat mixing match hand calculations. | [Audit checks](evidence/audit-2026-12-23/verification.json) |
| Do the quantum chemistry results agree with another program? | Yes, within the limits set. | [Benchmarks](evidence/benchmarks) |
| Does it match measured lab data? | Mixed: mass spectra pass, **NMR and ignition fail**. | [Comparison](evidence/benchmarks/comparison-with-measured-data.md) |
| Can it handle harder requests? | **Not reliably.** It can miss steps or use the wrong ingredient. | [What failed](02-failed.md) |

## What VLab is

A virtual science lab on one computer. You type a goal, such as "Prepare 125 mL of 0.20 mol/L potassium chloride solution". VLab plans the steps, computes the amounts, runs the experiment on a 3D bench and shows where each number came from. It is a simulation, not instructions for a real lab.

```mermaid
flowchart LR
  A[Goal in plain English] --> B[Read chemicals and amounts] --> C[Safety check] --> D[Plan steps] --> E[Run on virtual bench] --> F[Result with sources]
  C -- unsafe or no safety data --> G[Refuse and say why]
```

The weak points today are **reading the goal** and **planning several steps**.

## Read in this order (about 5 minutes)

1. [What works](01-working.md)
2. [What failed, and why](02-failed.md)
3. [What remains](03-remaining.md)
4. [References](04-references.md)

## About the proof

- The main evidence is an [audit of the newest build](evidence/audit-2026-12-23/REPORT.md) from 23 December. It tried 31 requests and saved every answer. It was a software check, not a review by a chemist.
- The screenshots are from 19 to 23 December. None were taken today.
- Nothing here has been tested in a real laboratory.
