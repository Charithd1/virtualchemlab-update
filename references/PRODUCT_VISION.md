# Product vision

VLab is a scientific laboratory that runs on one person's computer. You set up an experiment, run it, look at what happened, compare it
with other runs, and write down what you learned. Every number can show where it came from.

This document says what the product is. `UI_UX_SPEC.md` says how it behaves, `LAB_ARCHITECTURE.md` how it is built, and
`ACCEPTANCE_CRITERIA.md` how we know that it is finished. The scientific rules stay in `AGENTS.md` and `docs/vlab-hybrid/`; nothing here
changes them.

## Who it is for

| Person | Needs | What VLab gives |
|---|---|---|
| A chemistry or engineering student | To see a process, change one thing, understand why the result changed | Guided protocols, apparatus and replay, plain explanations tied to the run |
| A researcher | Many runs, exact inputs, comparison, evidence, export | Dense workstation, keyboard control, comparison, run bundles, workflows |
| The owner, on a 16 GB laptop | Software that stays out of the way of the calculations | Small interface, honest memory display, one heavy thing at a time |

## What you do in it

1. **Open a project.** It holds questions, experiments, runs and notes.
2. **Choose a station.** A station is one instrument or model with inputs, views and evidence: a reactor, an NMR instrument, a flow channel,
   a battery cell, a heat exchanger. Every capability has one.
3. **Set up.** Inputs have units, limits and a plain description. The host checks them before anything runs.
4. **Run.** You see the host's free memory first, then the real stages of the run. If the host refuses, you see why and what to change.
5. **Look.** Plots, structures, fields and apparatus share one cursor. Replay steps through stored solver points.
6. **Compare.** Runs side by side, with what differed between them.
7. **Connect.** The result of one station becomes the input of another, with units and evidence, in a workflow or a cross-domain study.
8. **Write.** Notes and values go to the notebook with their run. Export the page or the whole run.
9. **Ask.** The laboratory partner explains a run, suggests the next inputs, and prepares a plan. It never starts a run and never
   supplies a number.

## Five promises

1. **Every number has a source.** Unit, method, kind of evidence, run, and qualification are one action away. An absent value says so.
2. **Four kinds of picture are never confused:** computed now, replayed from storage, measured in the world, drawn for explanation.
3. **A refusal is an answer.** The laboratory says no to an input outside the model, to unsafe chemistry, and to a run that does not fit in
   memory. It says why, in plain words.
4. **The machine is respected.** 4,096 MB stay free. The interface is small, because memory belongs to the calculation.
5. **Your work is yours.** Local, offline by default, exportable, repeatable.

## What makes it different

Not a dashboard of cards, not a set of forms, not a chat window with tools. The screen is the experiment: apparatus, plot and inputs in one
place, as on a bench. The identity comes from laboratory practice (readouts with units, calibration labels, protocol pages, instrument
controls), not from decoration. Three original directions were built and measured; see `DESIGN_REVIEW.md`.

## What it is not

- Not a controller of real equipment. The physical gateway stays closed (`docs/vlab2/APPROVALS.md`).
- Not a source of experimental data. Predicted spectra are called predicted.
- Not a cloud service, and not a collaboration server.
- Not finished when it looks finished. Nothing is called qualified without a campaign at a frozen commit.

## Principles for decisions

1. Scientific truth before appearance.
2. Reuse what runs today; one way to run a calculation, not eight.
3. Keep every working function until its replacement is proven, and the owner has signed.
4. The smallest design that does the job. No package where the platform already has the feature.
5. Measure on the owner's laptop.

## Order of work

Integrity first (wave 1), then the frame (wave 2), then stations and pages (wave 3), then proof (wave 4) and release (wave 5). The first wave
that changes what the owner sees every day is wave 2. Details are in `EXECUTION_GRAPH.json`.
