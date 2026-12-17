# Cortensor Hackathon #5 PR Submission Packet

- **Target Repository**: `https://github.com/cortensor/community-projects`
- **Fork Repository**: `https://github.com/wuge-xu/community-projects`
- **Standalone Source Repository**: `https://github.com/wuge-xu/cortensor-router-auditor`
- **Target Path in PR**: `apps/cortensor-router-auditor/` (plus `PROJECTS.yml` root entry)
- **Branch Name**: `dev-wuge-xu-router-auditor` (pushed to `wuge-xu/community-projects`)
- **Branch URL**: `https://github.com/wuge-xu/community-projects/tree/dev-wuge-xu-router-auditor`
- **One-Click Compare / Create PR URL**: `https://github.com/cortensor/community-projects/compare/main...wuge-xu:community-projects:dev-wuge-xu-router-auditor?expand=1`
- **Demo Video (1080p MP4, 143.24s)**: `https://github.com/wuge-xu/cortensor-router-auditor/blob/main/docs/demo/cortensor-router-auditor-demo.mp4` (`docs/demo/cortensor-router-auditor-demo.mp4`)
- **PR Title**: `[Hackathon #5] feat(apps): add cortensor-router-auditor (v0.1.0, MIT, openminion==0.1.27)`

## Ready-to-Paste PR Body

```markdown
`apps/cortensor-router-auditor/` — a local-first Cortensor router & OpenMinion tool-schema readiness auditor built on the OpenMinion 0.1 Python SDK (`openminion==0.1.27`).

Given a Cortensor Router (`/api/v2/completions`) or OpenAI-compatible gateway URL and a list of OpenMinion tool schemas, a `gatherer` agent executes three `READ_ONLY` diagnostic tools (`probe_endpoint`, `inspect_schema_budget`, `check_audit_history`), a `verdict_synth` agent produces a Pydantic `AuditVerdict` in a separated turn, a bounded `subagent` reviewer validates evidence grounding, and a `WRITE_SAFE` tool writes the markdown audit packet behind an `approval_callback`.

- Source repository: https://github.com/wuge-xu/cortensor-router-auditor
- Source folder in PR: `apps/cortensor-router-auditor/`
- Demo video (1080p MP4, 143.24s): https://github.com/wuge-xu/cortensor-router-auditor/blob/main/docs/demo/cortensor-router-auditor-demo.mp4 (`apps/cortensor-router-auditor/docs/demo/cortensor-router-auditor-demo.mp4`)
- SDK workflow: `apps/cortensor-router-auditor/docs/SDK_WORKFLOW.md`
- Building blocks tested: `apps/cortensor-router-auditor/docs/BUILDING_BLOCKS_TESTED.md`
- What we learned + 3 minimal repros: `apps/cortensor-router-auditor/docs/WHAT_WE_LEARNED.md` & `repros/`
- Captured live-model receipt & packet: `apps/cortensor-router-auditor/examples/live_run_receipt.json` & `examples/live_audit_packet.md`

### Building Blocks Tested (OpenMinion `0.1.27`)
- `OpenMinionConfig.from_dict` (**Pass**): Programmatic config construction across `echo`, `openai`, and `cortensor` providers; requires explicit `agents` catalog and `default_agent` when multiple profiles exist.
- `APIRuntime.from_config` (**Pass**): Isolated `home_root` / `data_root` lifecycle with clean startup/teardown via `runtime.close()`, verified on Windows paths (`4/4` tests in `tests/test_auditor.py` and `demo/run_demo.py`).
- `@openminion.tool(min_scope="READ_ONLY", idempotent=True)` (**Pass**): Three diagnostic tools (`probe_endpoint`, `inspect_schema_budget`, `check_audit_history`) run cleanly without blocking prompts while keeping `WRITE_SAFE` gated. Live run (`examples/live_run_receipt.json`): `gatherer` completed `7` LLM calls, `3` tool calls, `0` tool errors (`12,465 ms`).
- `@openminion.tool()` (`WRITE_SAFE`) + `approval_callback` (**Pass**): `write_audit_packet` in Turn 4 properly pauses/checks `approval_callback` before writing disk artifacts.
- `Agent(..., output_type=AuditVerdict)` (**Pass**): Separate synthesis turn in the same `session_id` avoids JSON-in-prose wrapping on OpenAI-compatible gateways (`verdict_synth`: `3` LLM calls, `3,570 ms`, `health_status="healthy"`, `readiness_score=82`).
- `openminion.api.subagent` (`SubagentRunContext`) (**Pass**): Bounded `audit_reviewer` child agent (`timeout_seconds=30`, `output_type=ReviewOpinion`) enforces isolated child context and validates receipt grounding (`3` LLM calls, `3,767 ms`, `approved=true`, `evidence_grounded=true`).
- `CortensorProviderConfig` & `resolve_cortensor_runtime_config` (**Pass w/ Note**): Valid `CORTENSOR_API_URL`, `CORTENSOR_SESSION_ID`, and `CORTENSOR_MAX_TOKENS` overrides apply cleanly; invalid `<= 0` integer overrides silently revert to defaults (`repros/repro_cortensor_env_override.py`).

### What We Learned & Actionable Feedback
1. **Silent fallback on invalid `CORTENSOR_*` env overrides** (`repros/repro_cortensor_env_override.py`): `_positive_int_override()` in `openminion/modules/llm/providers/cortensor/config.py` silently reverts `CORTENSOR_SESSION_ID="0"` or `CORTENSOR_MAX_TOKENS="-5"` to defaults without logging a warning. Emitting a structured warning or `doctor` check prevents silent fallback to `session_id=1`.
2. **Splitting tool-calling turns from Pydantic `output_type` turns** (`repros/repro_tool_vs_output_type.py`): Combining `@tool` execution and `output_type=BaseModel` in a single `Agent.run()` turn increases prose-wrapped JSON failures on OpenAI-compatible and decentralized router models; documenting the two-turn `gatherer -> synthesizer` pattern improves reliability.
3. **`Agent(output_type=...)` validates client-side without injecting JSON Schema** (`repros/repro_output_type_no_schema.py`): `Agent._build_payload()` in `openminion==0.1.27` does not serialize `output_type.model_json_schema()` into system instructions or `response_format`, causing live models (`deepseek-chat`) to invent mismatched keys (`AgentOutputValidationError`) unless the schema is explicitly injected.
4. **Pre-flight tool schema budget awareness for 4K/8K routers**: Multiple Pydantic-backed tools sharing nested models (e.g., `TaskCondition`) duplicate `$defs` blocks in serialized payloads; `audit_tool_schema_budget()` flags duplicate `$defs` blocks and estimates token overhead against 4K (`<= 3200`) and 8K (`<= 6400`) router budgets before live turns.

### Checklist
- [x] Uses the OpenMinion 0.1 Python SDK (`APIRuntime`, `Agent`, `@tool`, `subagent`, `OpenMinionConfig`)
- [x] One useful, repeatable diagnostic workflow
- [x] Live model-backed run captured in `examples/live_run_receipt.json` + zero-key `demo/run_demo.py` + `pytest tests -q`
- [x] Public source ready with setup & run instructions (`README.md`)
- [x] 1–5 minute demo video (`docs/demo/cortensor-router-auditor-demo.mp4`)
- [x] `Building Blocks Tested`, `What We Learned`, and 3 minimal repro scripts
- [x] MIT license, `STATUS.md`, `RELEASE.md`, and `PROJECTS.yml` entry

Submitted for Cortensor Hackathon #5.
```
