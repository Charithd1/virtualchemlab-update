# Laboratory framework

How every instrument, model and pack becomes a station with the same lifecycle. The framework joins parts that exist. It adds one host module (stations), one table (notebook), one
bundle route, asynchronous workflows, and one frontend frame. The executor, scheduler, release contract, pack host and evidence rules do not change; they
are kernel-locked.

Authority: `docs/vlab-hybrid/engineering-package/` for the host; this file for the product layer above it.

## 1. Layers

```
Interface   shell · station frame · plots, structures, fields, apparatus · compare · notebook · workflows · partner
               |  one client (lib/api.ts) through the local proxy
Product     stations.py · run_bundle.py · notebook · partner.py · studies.py            (new, thin)
Host        catalogue · CapabilityExecutor (15 stages) · AdmissionScheduler · run records · events · experiments · loops
Science     built-in engines · signed packs in workers · subprocess, Docker, WSL runners
Storage     one SQLite file (additive migrations) · artefact store
```

A layer calls only the one below it. Science never imports the interface; the interface never imports science.

## 2. Contracts

| # | Contract | Exists today | Decision |
|---|---|---|---|
| 1 | Lifecycle | Run statuses, events, experiment states | Reuse; one client-side state machine, section 3 |
| 2 | Station registration | Fixed table of 3 in `routers/lab.py` | `stations.py` builds it from the catalogues, section 4 |
| 3 | Configuration | Input schema per capability, `SchemaForm` | Reuse; presets and units from the manifest's `ui` field |
| 4 | Execution | `run_engine_capability`, `run_admitted`, jobs | Reuse; every call goes through `run_admitted` (PT-W1-01) |
| 5 | Visualisation | Renderer registry with fixed ids | Reuse ids; one component per kind, section 5 |
| 6 | Playback | `events.ts` clock, stored points | One clock shared by all views of a station |
| 7 | Result inspection | Result envelope, provenance page | Reuse; `Value` and `EvidenceRows`, section 6 |
| 8 | Comparison | `POST /compare` (released, withheld, absent; "differs in") | Reuse unchanged; a page for it |
| 9 | Notebook and projects | Browser storage; project table with two default ids | Table `notebook_entries`; one default id, section 7 |
| 10 | Admission and monitoring | `AdmissionScheduler`, refusal snapshot | Reuse; add peak memory to each run |
| 11 | Workflows | Versioned definitions, typed edges | Reuse definitions; new run model, section 8 |
| 12 | AI assistance | `/ai/*`, quarantine, `verify_narrative` | Reuse; host rules in `partner.py`, section 9 |
| 13 | Export and repeat | Replay with hash comparison, artefacts | Reuse; add the bundle, section 10 |
| 14 | Extension | Signed packs with capability, view, instrument, flowsheet, menu contributions | Reuse; a station needs no new contribution type |

## 3. Lifecycle

```
EMPTY -> EDITING -> CHECKING -> WAITING -> RUNNING(stage) -> RELEASED | WITHHELD | REFUSED | FAILED | CANCELLED
                       |            ^                             |
                       +-- errors --+--------- inputs kept -------+--> REPLAY, COMPARE, KEEP, EXPORT
```

- The client holds this state; the host holds the truth. After a reload the client rebuilds the state from the run id in the address.
- `RUNNING(stage)` comes from run events. Without an event the screen shows elapsed time only.
- `REFUSED`, `FAILED` and `CANCELLED` release nothing. `WITHHELD` fields are named, never shown as zero.
- Cancel is offered only if the event stream says `cancellable`.

## 4. Stations

`GET /lab/stations` returns, for each station:

```json
{
  "station_id": "nmr",
  "title": "Proton NMR",
  "domain": "spectroscopy",
  "function_id": "…",
  "methods": [{
    "capability_id": "vlab.engine.nmr_1h", "version": "…", "method_id": "…",
    "runnable": true, "why_not": null,
    "visual_class": "APPROXIMATION_INSTRUMENT", "visual_class_label": "approximate virtual instrument",
    "evidence_class": "EMPIRICAL_PREDICTION", "qualification": "UNQUALIFIED",
    "memory_mb": 64, "memory_source": "manifest",
    "estimated_seconds": 1, "uncertainty": "…", "assumptions": ["…"], "domain_limits": {}
  }],
  "input_schema": {}, "presets": [],
  "views": [{"renderer": "vlab.view.spectrum", "output": "…"}],
  "apparatus": null,
  "source": {"kind": "builtin"}
}
```

Rules:

1. One station per scientific function, joined over the three host catalogues (registered tasks, extended built-ins, engines) and the active packs. Capabilities with the same
   `function_id` become methods of one station. The station table in `routers/lab.py` shrinks to names and grouping.
2. Nothing here is declared by hand if the manifest has it. `visual_class` comes from `derive_equipment_visual_class`, qualification from the host records.
3. `runnable` is the host's own answer: enabled, healthy, pack active. `why_not` is a code.
4. Station ids never change. `batch-reactor`, `nmr` and `mass-spec` stay.
5. `POST /lab/stations/{id}/run` takes `{method?, inputs, project_id?}`. The old form (inputs only) keeps working. It answers with the same envelope whatever the status;
   long runs answer 202 with a job id and the event address, decided by the manifest's executor and time estimate.
6. Equipment profiles stay a description of an instrument that points to a capability. A station can offer them as presets.

## 5. Views

A station names outputs and renderer ids. The frame chooses the component. Ids today are in `components/capability/renderers/binding.ts`; a pack can use only these.

| Kind | Component | Text alternative |
|---|---|---|
| Line, stick, scatter, bar | `components/plot` | Table |
| Structure, trajectory | `components/structure` | Atom table |
| 2D field, mesh | existing `FieldCanvas` | Table of extremes and probes |
| Schematic, flowsheet | existing SVG views, sanitised by the host | List of parts and connections |
| Apparatus | `components/apparatus`, on demand | The schematic |

All views of one station subscribe to one clock: index of the stored point, not time. Moving it in one view moves it in all.

## 6. Evidence on a value

Each shown value is `{run_id, path, value, unit, evidence_class, qualification, uncertainty | null, method_id}` read from the result envelope. `Value` refuses to render
without run id and unit (a compile-time error and a runtime message in development). Text from engines is shown as released, never edited.

## 7. Notebook and projects

```sql
CREATE TABLE notebook_entries (
  id TEXT PRIMARY KEY, project_id TEXT NOT NULL, station TEXT, kind TEXT NOT NULL CHECK (kind IN ('note','reading')),
  text TEXT NOT NULL DEFAULT '', run_id TEXT, output_path TEXT, measurement_id TEXT, created_at TEXT NOT NULL,
  CHECK (kind = 'note' OR run_id IS NOT NULL)
);
CREATE INDEX idx_notebook_project ON notebook_entries(project_id, created_at);
```

A reading stores no number. It stores the run and the path; the number is read from the run's released outputs each time. So it cannot drift or be invented. `POST /notebook` refuses a path
that the run did not release. Editing a note creates a new entry that names the old one. `measurement_id` points to an imported measurement.

Projects: one default id (`default-project`); rows of `default` are moved by a recorded, reversible migration; the old id stays accepted.

## 8. Workflows and studies

- Definition: unchanged (`workflow_definitions`, versioned, typed edges).
- Run: `POST /workflows/{id}/runs` answers 202. A worker thread runs the steps in dependency order, one at a time unless the scheduler admits more.
- `workflow_steps`: run, step id, state, `scientific_run_id`, refusal code, start, end. Evidence, qualification and peak memory are read from the scientific run.
- Cancel sets a flag that is read before each step and passed to jobs that can be cancelled. A host restart marks running steps INTERRUPTED; continuing starts at the first step without a
  released run.
- Each step asks for its own memory. A step that is refused leaves the workflow PAUSED with the reason; it can be continued. Nothing is downsized.
- A study is a workflow with a fixed definition that crosses domains, from the functions in `mb_demos.py`. Each edge records quantity, unit, value and source run. The study shows the
  weakest evidence class and qualification of its steps.

## 9. Partner

`POST /ai/partner` with `{run_id | workflow_run_id | station_id, question | intent}`. Rules in `partner.py` read released records and return statements
`{text, rule_id, run_ids, values: [{run_id, path}]}` and proposals `{station_id, inputs, reason}`. Values are references, so the interface prints them with `Value`. A model, if the owner configures
one, may only rephrase; its text is quarantined and `verify_narrative` checks its numbers. No route of the partner can start a run.

## 10. Run bundle

`GET /runs/{id}/bundle` returns a zip: `README.txt` (what it is, how to check it), `request.json`, `result.json`, `provenance.json`, `environment.json` (versions, seeds, thread counts, machine class without
names), `artifacts/`, `SHA256SUMS`. `POST /runs/{id}/replay` already repeats a run and compares hashes; the bundle documents how.

## 11. Memory

1. Before Run the frame asks for the host reading and shows free, needed, reserve.
2. Every run passes `run_admitted`. A run inside an admitted run takes no second reservation.
3. Footprint: rule in OD-P19. Peak: sampled in the host for in-process runs, from the Job Object or cgroup for workers; stored in `scientific_runs.peak_memory_mb`.
4. A peak above the reservation is reported as an overrun in the host view and is a defect of the footprint.
5. In-process runs are serialised by the gateway's own thread limits; parallel work happens in jobs. Each worker process adds its fixed cost, which belongs in its footprint.

## 12. Compatibility

| Kept | How |
|---|---|
| All routes, request and response fields | Additions only; a removed field needs an owner decision |
| Capability, method, station, renderer ids | Never renamed; aliases where a name was wrong |
| Stored runs, workflows, experiments | Additive migrations; read through the same stores |
| Pack API and signatures | Unchanged; X-01 to X-18 are the proof |
| Old page addresses | Open the new place with the same parameters |

## 13. Adding a station

1. A pack (or a built-in manifest) declares the capability with schema, units, outputs, resource estimate and views.
2. Sign and activate it. The station appears, with form, views and evidence.
3. Optional: presets in `ui`, an equipment profile, a schematic. An apparatus view is the only part that needs code in the interface.

PT-W4-06 proves this with a test pack and no change under `apps/web`.

## 14. Not built

No plugin system for the interface, no second event bus, no state library, no docking or plotting package, no microservices. Each has a working answer above. Add one only when a measurement shows that the simple way fails.
