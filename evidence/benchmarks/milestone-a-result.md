# Release classification (W9-01), 2026-12-18

This is the file `docs/vlab2/RELEASE_REPORT.md` revision 3 names as the classification (owner decision R6 (a)).

- Candidate: `2a449277`. It supersedes the freeze `e923544d` that the report names: W8-05-63 was repaired during the
  campaign, before any gate record was produced.
- Gate records: `docs/vlab2/evidence/gates/records/`, heads `ca96652c` (G1) and `9d866572` (the other 26);
  `docs/vlab2/evidence/gates.json` collected at `9d866572`, committed at `c8990347`.
- Verbatim output of `scripts/check_gates.py` with the closure applied (exit code 0):

```
RELEASE_STATUS: IMPLEMENTED_WITH_DOCUMENTED_LIMITATIONS
G3_STATUS: PASS_STRICT
SOFTWARE: PASS=23/23 FAIL=none
SCIENCE: B1 PASS, B1D PASS, B2 PASS, B3 PASS, B4 PASS, B6 PASS, B7 PASS
OD-GFAB THRESHOLD: MET
```

- `--json` beside this file: `check_gates_2026-12-18.json`.
- Task evidence: `docs/vlab2/evidence/W8/milestone_a_closure_2026-12-18.md`.
- Earlier reading, kept: at `c8990347`, before the closure, Phase C read PARTIAL / G3 FAIL / NOT MET, because these four
  tasks were still NOT_STARTED. It was not a gate failure.

The release is capped at IMPLEMENTED_WITH_DOCUMENTED_LIMITATIONS by REQ-CON-02 (DEFERRED_BY_OWNER, OD-H4). B4 is a
reporting benchmark: UNQUALIFIED, with a record that is not bound to the candidate. B6 is QUALIFIED_LIMITED.

If `check_gates.py` at the current head disagrees with this file, the release is not classified. Owner acceptance of
Milestone A is a separate statement and is **not** given here.

## Phase C label
**COMPLETED**, OD-GFAB threshold MET: runner Phase C at the closure commit `0f0c923d`, 2026-12-18 20:28 IST,
`check_gates.py` exit code 0, output identical to the block above. This line was added after that run; it is docs-only,
and the campaign supervisor repeats Phase C at the later head.

The supervisor repeated Phase C at `61b9dfbd` on 2026-12-18 at 20:40 IST: COMPLETED, same output
(`../../MB/gates_2026-12-18/phase_c_check_gates_61b9dfbd.log`). A later session compared `check_gates.py --json` at that head
with `check_gates_2026-12-18.json`: identical.

**Accepted by the owner on 2026-12-18**, at candidate `2a449277`, as IMPLEMENTED_WITH_DOCUMENTED_LIMITATIONS
(`docs/vlab2/APPROVALS.md`, "MILESTONE A ACCEPTANCE"). Tag: `vlab2-milestone-a-accepted-2026-12-18`.

Correction to the tag message: it says the tagged commit differs from the candidate "only in evidence-only paths". It also
differs in the six G14 qualification records (`evidence/qualification/b1, b1d, b2, b3, b6, b7.json`, commit `ca96652c`), which
are gate inputs. They were produced from the candidate and the gates ran after them, so no record is affected. Nothing
outside `docs/` and `DUET_HANDOVER/` differs.
