# Cortensor Hackathon #5 PR Submission Packet

- **Target Repository**: `https://github.com/cortensor/community-projects`
- **Fork Repository**: `https://github.com/wuge-xu/community-projects`
- **Target Path in PR**: `apps/cortensor-router-auditor/` (plus `PROJECTS.yml` root entry)
- **Branch Name**: `dev-wuge-xu-router-auditor` (pushed commit `08213c609fd0614b4d78a65851e8f1f24ee3d94e`, `ahead_by: 1`, `behind_by: 0`, 29 files)
- **Branch URL**: `https://github.com/wuge-xu/community-projects/tree/dev-wuge-xu-router-auditor`
- **One-Click Compare / Create PR URL**: `https://github.com/cortensor/community-projects/compare/main...wuge-xu:community-projects:dev-wuge-xu-router-auditor?expand=1`
- **PR Title**: `[Hackathon #5] feat(apps): add cortensor-router-auditor (v0.1.0, MIT, openminion==0.1.27)`

## Ready-to-Paste PR Body

```markdown
`apps/cortensor-router-auditor/` — a local-first Cortensor router & OpenMinion tool-schema readiness auditor built on the OpenMinion 0.1 Python SDK (`openminion==0.1.27`).

Given a Cortensor Router (`/api/v2/completions`) or OpenAI-compatible gateway URL and a list of OpenMinion tool schemas, a `gatherer` agent executes three `READ_ONLY` diagnostic tools (`probe_endpoint`, `inspect_schema_budget`, `check_audit_history`), a `verdict_synth` agent produces a Pydantic `AuditVerdict` in a separated turn, a bounded `subagent` reviewer validates evidence grounding, and a `WRITE_SAFE` tool writes the markdown audit packet behind an `approval_callback`.

- Source folder: `apps/cortensor-router-auditor/`
- Demo video (1080p MP4): `apps/cortensor-router-auditor/docs/demo/cortensor-router-auditor-demo.mp4`
- SDK workflow: `apps/cortensor-router-auditor/docs/SDK_WORKFLOW.md`
- Building blocks tested: `apps/cortensor-router-auditor/docs/BUILDING_BLOCKS_TESTED.md`
- What we learned + 3 minimal repros: `apps/cortensor-router-auditor/docs/WHAT_WE_LEARNED.md` & `repros/`
- Captured live-model receipt & packet: `apps/cortensor-router-auditor/examples/live_run_receipt.json` & `examples/live_audit_packet.md`

### Checklist
- [x] Uses the OpenMinion 0.1 Python SDK (`APIRuntime`, `Agent`, `@tool`, `subagent`, `OpenMinionConfig`)
- [x] One useful, repeatable diagnostic workflow
- [x] Live model-backed run captured in `examples/live_run_receipt.json` + zero-key `demo/run_demo.py` + `pytest tests -q`
- [x] Public source ready with setup & run instructions (`README.md`)
- [x] 1–5 minute demo video (`docs/demo/cortensor-router-auditor-demo.mp4`)
- [x] `BUILDING_BLOCKS_TESTED.md`, `WHAT_WE_LEARNED.md`, and 3 minimal repro scripts
- [x] MIT license, `STATUS.md`, `RELEASE.md`, and `PROJECTS.yml` entry

Submitted for Cortensor Hackathon #5.
```
