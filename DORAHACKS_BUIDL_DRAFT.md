# DoraHacks BUIDL Submission Draft — Cortensor Hackathon #5

> **Usage**: Copy and paste the **English** blocks directly into the DoraHacks BUIDL form. Chinese annotations (`中文说明`) are provided beside or below each section for quick review by the operator / Muse (`T-0059`).
> **Status**: Ready for submission (`v0.1.0`, MIT, `openminion==0.1.27`, 4/4 pytest pass, 0 leaks).

---

## 1. Basic Metadata / 基础信息

- **Project Name**: `Cortensor Router Auditor` (`cortensor-router-auditor`)
- **Tagline (EN, <= 100 chars)**:
  `Local-first OpenMinion 0.1 auditor for Cortensor router health, 4K/8K schema bloat & output readiness.`
- **一句话简介 (ZH)**:
  基于 OpenMinion 0.1 (`0.1.27`) SDK 的本地优先 Cortensor Router 与工具 Schema 就绪度诊断审计器（支持路由探活、4K/8K 上下文冗余检测、子代理循证复核与审批门控报告输出）。
- **Track / Bounty**:
  `Cortensor Hackathon #5 — Beyond Agents: Building the Intelligence Layer ($1,150 COR Pool)`
- **License**: `MIT`
- **Tags / Tech Stack**:
  `Cortensor`, `OpenMinion 0.1.27`, `Python`, `Pydantic`, `httpx`, `SQLite`, `AI Agents`, `Developer Tools`

---

## 2. Links & Media / 核心链接与演示视频

- **Standalone Source Repository (GitHub)**:
  `https://github.com/wuge-xu/cortensor-router-auditor`
- **Cortensor Community Projects Fork Branch (`dev-wuge-xu-router-auditor`, commit `08213c6`)**:
  `https://github.com/wuge-xu/community-projects/tree/dev-wuge-xu-router-auditor`
- **One-Click Compare / Create Upstream PR (`cortensor/community-projects`)**:
  `https://github.com/cortensor/community-projects/compare/main...wuge-xu:community-projects:dev-wuge-xu-router-auditor?expand=1`
- **Target PR Path in `cortensor/community-projects`**:
  `apps/cortensor-router-auditor/` + root `PROJECTS.yml`
- **Demo Video (1080p MP4, 143.24s, narrated)**:
  - Repo path: `docs/demo/cortensor-router-auditor-demo.mp4` (`1920x1080` H.264 + AAC, `143.24s`, `836,813` bytes)
  - GitHub URL: `https://github.com/wuge-xu/cortensor-router-auditor/blob/main/docs/demo/cortensor-router-auditor-demo.mp4`
  - *(Note: If DoraHacks requires a YouTube/Loom/direct video URL, upload `docs/demo/cortensor-router-auditor-demo.mp4` or link the GitHub raw/blob asset as supported by the form.)*

---

## 3. Problem & Solution (Ready to Paste — EN)

### Problem
Developers wiring **OpenMinion 0.1** agents to decentralized **Cortensor routers** (`/api/v2/completions`) or OpenAI-compatible inference gateways frequently encounter three silent pre-flight failures:
1. **Endpoint & Session Misconfiguration**: Unreachable router URLs, `/api/v2/completions` vs `/v1/models` mode mismatches, proxy/TLS issues, or silent fallback when `CORTENSOR_SESSION_ID` / `CORTENSOR_MAX_TOKENS` env overrides contain invalid non-positive values.
2. **Tool Schema Payload Bloat**: Multiple `@tool` declarations sharing nested Pydantic sub-models (e.g., `TaskCondition`) duplicate `$defs` blocks in serialized payloads, silently inflating token usage and overflowing 4K/8K decentralized router context windows.
3. **Structured Output Validation Breaks**: Combining tool calls and `output_type=BaseModel` in a single turn—or relying on `Agent(output_type=...)` without explicit JSON Schema injection in OpenMinion `0.1.27`—causes live models to wrap JSON in prose or invent mismatched keys (`AgentOutputValidationError`).

### Solution
`cortensor-router-auditor` provides a repeatable, local-first **pre-flight diagnostic workflow** built directly on the **OpenMinion `0.1.27` Python SDK** (`APIRuntime`, `Agent`, `@tool`, `subagent`, `OpenMinionConfig`):
- Probes Cortensor (`/health`, `/api/v2/status`, `/api/v1/status`, `/api/v2/completions`) and OpenAI-compatible (`/models`, `/v1/models`) endpoints with localhost-safe proxy handling (`_effective_proxy`).
- Audits serialized tool schemas for byte size, estimated token count, 4K (`<= 3200` tokens) / 8K (`<= 6400` tokens) budget compliance, and SHA-256 duplicate `$defs` blocks.
- Persists historical runs in a local **SQLite Audit Ledger** (`AuditLedger`) with SHA-256 digests so regressions across router endpoints are immediately detectable.
- Produces a human-approval-gated Markdown audit packet (`write_audit_packet` behind `approval_callback`).

### 问题与方案（中文说明）
- **痛点**：OpenMinion 代理接入 Cortensor 去中心化路由或 OpenAI 兼容网关时，常在上线前遇到三类隐蔽问题：1）路由地址/代理/环境变量覆盖静默回退；2）多工具共享嵌套 Pydantic 子模型导致 `$defs` 重复膨胀，挤爆 4K/8K 上下文窗口；3）同回合混用 `@tool` 与 `output_type` 或未显式注入 JSON Schema 触发客户端校验失败。
- **方案**：`cortensor-router-auditor` 提供本地优先的 4 回合诊断流水线，先通过只读工具采集端点可达性、Schema token 预算与 SQLite 历史账本，再在隔离回合生成 `AuditVerdict`，交由受限 `subagent` 复核证据一致性，最后在 `approval_callback` 批准后落盘 Markdown 审计报告。

---

## 4. OpenMinion `0.1.27` SDK Architecture (Ready to Paste — EN)

`cortensor-router-auditor` exercises the canonical OpenMinion `0.1.27` Python SDK surface in an inspectable 4-turn pipeline (`cortensor_router_auditor/workflow.py`):

```text
OpenMinionConfig.from_dict(...) -> APIRuntime.from_config(config, home_root, data_root)
  │
  ├─► Turn 1 — Agent(name="gatherer")
  │     • Tools decorated with @tool(min_scope="READ_ONLY", idempotent=True):
  │       1. probe_endpoint(url)        -> EndpointProbeResult (HTTP status, latency_ms, api_mode, models_detected)
  │       2. inspect_schema_budget()      -> SchemaAuditMetrics (bytes, est_tokens, duplicate_schema_blocks, 4K/8K fit)
  │       3. check_audit_history(url)     -> SQLite AuditLedger recent runs & digests
  │
  ├─► Turn 2 — Agent(name="verdict_synth", output_type=AuditVerdict, session_id=...)
  │     • Separated from tool-calling turn; embeds AuditVerdict.model_json_schema() explicitly in instructions
  │     • Produces validated Pydantic AuditVerdict (healthy|degraded|unreachable, readiness_score 0..100, findings, recommended_fixes)
  │
  ├─► Turn 3 — subagent(coord, name="audit_reviewer", output_type=ReviewOpinion, timeout_seconds=30)
  │     • Bounded child agent (SubagentRunContext, isolated context, 30s timeout)
  │     • Independently verifies that AuditVerdict scores and findings are grounded in measured probe/schema receipts
  │
  └─► Turn 4 — Agent(name="packet_writer", tools=[write_audit_packet])
        • Default WRITE_SAFE tool gated by approval_callback; writes the final Markdown audit packet only when approved
```

### Supported Provider Modes
1. **`cortensor`**: Uses `CortensorProvider` (`/api/v2/completions`, `CORTENSOR_API_URL`, `CORTENSOR_SESSION_ID`, `CORTENSOR_API_KEY`).
2. **`openai`**: Targets any OpenAI-compatible gateway (`OPENAI_BASE_URL` / `DEEPSEEK_BASE_URL`, `OPENAI_API_KEY` / `DEEPSEEK_API_KEY`).
3. **`echo`**: Zero-key deterministic baseline for offline tests, CI, and instant reviewer verification.

### SDK 架构摘要（中文说明）
完整使用 OpenMinion `0.1.27` 核心 API：`OpenMinionConfig.from_dict`、`APIRuntime.from_config`、`Agent`、`@tool(min_scope="READ_ONLY", idempotent=True)`、`@tool()`（`WRITE_SAFE` + `approval_callback`）以及 `openminion.api.subagent`（`timeout_seconds=30` 隔离复核子代理），并同时支持 `cortensor`、`openai` 与零密钥 `echo` 三种模式。

---

## 5. Live Model Receipt, Verification & Minimal Repros (Ready to Paste — EN)

### Captured Live Model Execution (`examples/live_run_receipt.json` & `examples/live_audit_packet.md`)
- **Target**: `https://api.deepseek.com/v1` (`openai-compatible`, `model=deepseek-chat`)
- **Probe Result**: `reachable=true`, `HTTP 200`, `latency_ms=173.41`, `api_mode=openai_compat`, `models_detected=["deepseek-flash", "deepseek-v4-pro"]`
- **Schema Metrics**: `tool_count=2`, `total_schema_bytes=346`, `estimated_tokens=86`, `duplicate_schema_blocks=1`, `within_4k_budget=true`, `within_8k_budget=true`
- **Verdict & Subagent Review**: `health_status="healthy"`, `readiness_score=82`, `review.approved=true`, `review.evidence_grounded=true`
- **Multi-Turn Telemetry**:
  - `gatherer`: `completed` (`llm_calls=7`, `tool_calls=3`, `tool_errors=0`, `duration_ms=12465`)
  - `verdict_synth`: `completed` (`llm_calls=3`, `duration_ms=3570`)
  - `subagent_reviewer`: `completed` (`llm_calls=3`, `duration_ms=3767`)
- **SQLite Ledger Digest**: `5f071c004c1c22a381f3d2c0c89d2fcbc863bcd5bb7d2af6799f9456f8183cdd`

### Automated Verification
- **Unit & Integration Tests**: `pytest tests -q` -> **4 passed** (`test_schema_budget_detects_duplicate_defs_and_bloat`, `test_openminion_config_builds_cleanly`, `test_audit_ledger_records_and_reads`, `test_full_openminion_echo_workflow`).
- **Zero-Key Demo**: `python demo/run_demo.py` runs end-to-end with `echo` provider without any API key.
- **Secret Scan**: `leak_guard.py` verified **0 secrets / 0 PII**.

### SDK Findings & Minimal Repros (`docs/BUILDING_BLOCKS_TESTED.md`, `docs/WHAT_WE_LEARNED.md`, `repros/`)

#### Building Blocks Tested (OpenMinion `0.1.27`)
| OpenMinion Building Block | How Tested | Result | Notes & Rough Edges |
|---|---|---|---|
| `OpenMinionConfig.from_dict` | Programmatic config construction (`echo`, `openai`, `cortensor`) | **Pass** | Requires explicit `agents` catalog and `default_agent` when multiple profiles exist. |
| `APIRuntime.from_config` | Isolated `home_root` / `data_root` lifecycle in `tests/test_auditor.py` & `demo/` | **Pass** | Clean startup/teardown via `runtime.close()`, safe on Windows paths. |
| `@openminion.tool(min_scope="READ_ONLY", idempotent=True)` | 3 diagnostic tools (`probe_endpoint`, `inspect_schema_budget`, `check_audit_history`) | **Pass** | Runs without blocking confirmation prompts while keeping default `WRITE_SAFE` gated. |
| `@openminion.tool()` (`WRITE_SAFE`) + `approval_callback` | `write_audit_packet` tool in Turn 4 | **Pass** | Properly pauses/checks `approval_callback` before writing disk artifacts. |
| `Agent(..., output_type=AuditVerdict)` | Separate synthesis turn in same `session_id` | **Pass** | Separating tool turns from `output_type` avoids JSON-in-prose wrapping on OpenAI-compatible routers. |
| `openminion.api.subagent` (`SubagentRunContext`) | Bounded `audit_reviewer` child agent (`timeout_seconds=30`, `output_type=ReviewOpinion`) | **Pass** | Enforces isolated child context without leaking parent hidden reasoning. |
| `CortensorProviderConfig` & `resolve_cortensor_runtime_config` | Repro `repros/repro_cortensor_env_override.py` | **Pass w/ Note** | Valid env overrides (`CORTENSOR_API_URL`, `CORTENSOR_SESSION_ID`, `CORTENSOR_MAX_TOKENS`) apply cleanly; invalid `<= 0` integers silently revert to defaults. |

#### What We Learned & Actionable Feedback
1. **Silent Fallback on Invalid `CORTENSOR_*` Env Overrides** (`repros/repro_cortensor_env_override.py`): `_positive_int_override()` in `openminion/modules/llm/providers/cortensor/config.py` returns `default` when `CORTENSOR_SESSION_ID="0"` or `CORTENSOR_MAX_TOKENS="-5"` without logging a warning. Emitting a structured warning or `doctor` check prevents silently falling back to `session_id=1`.
2. **Splitting Tool-Calling Turns from Pydantic `output_type` Turns** (`repros/repro_tool_vs_output_type.py`): Combining `@tool` execution and `output_type=BaseModel` in a single `Agent.run()` turn increases prose-wrapped JSON failures across OpenAI-compatible and decentralized router models; separating `gatherer` (`READ_ONLY` tools) from `verdict_synth` (`output_type`) prevents failures.
3. **`Agent(output_type=...)` Validates Client-Side Without Injecting JSON Schema** (`repros/repro_output_type_no_schema.py`): In `openminion==0.1.27`, `Agent._build_payload()` does not auto-inject `output_type.model_json_schema()` or `response_format`, causing live models (`deepseek-chat`) to invent mismatched keys (`AgentOutputValidationError`) unless the schema is explicitly injected.
4. **Pre-Flight Tool Schema Budget Awareness for 4K/8K Routers**: Multiple Pydantic-backed tools sharing nested sub-models (e.g., `TaskCondition`) duplicate `$defs` blocks in serialized payloads; `audit_tool_schema_budget()` flags duplicate `$defs` blocks and estimates token overhead against 4K (`<= 3200`) and 8K (`<= 6400`) router budgets before live turns.

---

## 6. Quick Reproduction Steps for Judges / 评委复现步骤

```bash
git clone https://github.com/wuge-xu/cortensor-router-auditor.git
cd cortensor-router-auditor
python -m venv .venv
# Linux/macOS: source .venv/bin/activate | Windows: .venv\Scripts\activate
pip install -r requirements.txt
pytest tests -q
python demo/run_demo.py
```

For live Cortensor router auditing:
```bash
CORTENSOR_API_URL=http://127.0.0.1:8080/api/v2/completions \
CORTENSOR_SESSION_ID=1 \
CORTENSOR_API_KEY=<your_key> \
python -m cortensor_router_auditor --provider cortensor --approve --out-packet examples/live_audit_packet.md
```

---

## 7. Discord `#hackathon` Share Draft (Ready to Copy-Paste)

> Post in Cortensor Discord **`#hackathon`** after creating the DoraHacks BUIDL and PR (replace `<PASTE_DORAHACKS_BUIDL_URL>` and `<PASTE_PR_URL>` if PR number is assigned):

```text
Hey Cortensor builders! Sharing our Cortensor Hackathon #5 submission: **Cortensor Router Auditor** (`cortensor-router-auditor`, MIT, `openminion==0.1.27`).

What it does:
A local-first pre-flight diagnostic auditor for Cortensor routers (`/api/v2/completions`) and OpenAI-compatible gateways — probes router health & latency, audits OpenMinion `@tool` schema payloads for duplicate `$defs` bloat against 4K/8K context budgets, tracks runs in a SQLite ledger, verifies findings via a bounded `subagent` reviewer, and writes an approval-gated Markdown audit packet.

Links:
- Standalone Repo: https://github.com/wuge-xu/cortensor-router-auditor
- Upstream PR (`cortensor/community-projects`): <PASTE_PR_URL>
- DoraHacks BUIDL: <PASTE_DORAHACKS_BUIDL_URL>
- Demo Video (143s 1080p MP4): https://github.com/wuge-xu/cortensor-router-auditor/blob/main/docs/demo/cortensor-router-auditor-demo.mp4

Building Blocks Tested & What We Learned (3 minimal repros in `repros/`):
- Tested `OpenMinionConfig`, `APIRuntime`, `READ_ONLY` + `WRITE_SAFE` `@tool` + `approval_callback`, separated `output_type=BaseModel` turns, `subagent`, and `CortensorProviderConfig`.
- Learned & reproduced: (1) silent fallback on `<= 0` `CORTENSOR_SESSION_ID` / `CORTENSOR_MAX_TOKENS` overrides, (2) why splitting tool calls from `output_type` turns prevents prose-wrapped JSON errors, and (3) explicit `model_json_schema()` injection avoiding `AgentOutputValidationError` on live models.
```

---

## 8. Final One-Click Human Submission Summary / 最终提交前用户一次点击汇总

- **Deadline**: `2026-12-19 15:59 CST` (`07:59 UTC`)
1. **GitHub PR (`cortensor/community-projects`)**: Open `https://github.com/cortensor/community-projects/compare/main...wuge-xu:community-projects:dev-wuge-xu-router-auditor?expand=1`, paste title & body from `PR_SUBMISSION_PACKET.md` (includes `Building Blocks Tested` and `What We Learned`), click **Create pull request**.
2. **DoraHacks BUIDL**: Paste Sections 1–6 into the Cortensor #5 BUIDL form (video: upload `docs/demo/cortensor-router-auditor-demo.mp4` to YouTube/DoraHacks or link MP4 if accepted), verify draft, click **Submit**.
3. **Discord `#hackathon`**: Paste Section 7 into Cortensor Discord `#hackathon` with the created BUIDL & PR URLs and confirm it is visible.
