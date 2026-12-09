# Codex Reviewer Adjudication Policy

- **Skill Routing**: Read and follow `codex-review/SKILL.md` whenever running Codex reviews or inspecting/changing `~/.config/codex-reviewer/config.json`.
- **Primary Authority & Single-Pass Rule**: Antigravity (AGY) holds final decision authority; Codex (`codex_review` / `codex_followup`) is strictly an advisory second opinion. Run **one** review pass, independently verify against real files/data, fix **only** genuine core defects, and move on—never re-submit v2/v3 in a loop chasing `PASS` unless the user explicitly asks.
- **Fail-Closed & Anti-Spoofing**: Always launch via the unsandboxed `codex-reviewer_codex-reviewer` MCP server paired with `codex-review-wait <job_id>`. Never substitute a Gemini self-audit under a Codex label: report `[CODEX_FAILED]` verbatim on error, and open every completed review summary with the verbatim `[Codex Verified] ...` line from `codex-review-wait`.
- **Two-Tier Triage**:
  1. **Tier 1 — Adopt & Fix (Core Defects Only)**: Verified formula/unit/statistical errors, data leakage, real crashes/bugs/silent corruption, plan-to-code drift, or factually unsupported conclusions on realistic inputs.
  2. **Tier 2 — Discard & Ignore (Nitpicks)**: Contrived pathological corner cases outside realistic scope, speculative over-engineering, tone/hedging critiques, or subjective style preferences.
- **Swarm Usage (`/swarm`)**: Never spawn a native `/swarm` worker or separate subagent to run Codex (native swarm workers lack MCP tools). When Codex review is needed in `/swarm`, the Coordinator calls `codex_review` MCP directly.
