# Release Notes

## 1.3.0 — 2026-05-09

### AI Assistant
- **Tool calling** for Anthropic, OpenAI, and Google Gemini — assistant can now query and mutate the GRC system via 22 tools (list/get/create/update agents, policies, risks, incidents; run compliance checks; verify audit chains; navigate the UI; etc.)
- **Confirmation flow** for mutating actions — clicking "Approve" runs the exact proposed args deterministically (bypasses LLM hallucination)
- **Per-model enable/disable** in Settings → LLM Providers → Models. Filter the chat picker to just the models you want surfaced.
- **Live model discovery** with deduping by label and filtering of non-chat variants (audio, image, realtime, etc.)
- **Model picker gating** — chat picker now shows only models that support function calling
- **Audit logging** of every assistant mutation (`action=assistant.<tool>`)

### New Pages
- **`/policies/[id]`** — policy detail with full config, version history, duplicate, danger-zone delete
- **`/risks/[id]`** — risk detail with FMEA scoring, mitigation plan, residual risk card, status actions
- **`/agents/groups`** — bundle agents into tiers (Standard / Restricted / Unrestricted) for shared policy scope
- **`/retention/legal-holds`** — freeze data retention for litigation/audit, release returns to normal retention
- **`/notifications`** — full history with severity filters; bell icon in header
- **`/demo`** — internal in-app guided tour over the live portal

### New Mutations Wired
20 backend mutations from the v1.2.2 audit are now surfaced in the portal:
- Agent edit (updateAgentEndpoint, updateEndpointStatus)
- Agent groups (createAgentGroup, updateAgentGroup, deleteAgentGroup, assignAgentToGroup)
- Compliance packs (listCompliancePacks, activateCompliancePack)
- Legal holds (createLegalHold, updateLegalHold, deleteLegalHold, releaseLegalHold)
- Notification center (markAllNotificationsRead, updateNotification)
- Retention CRUD (createRetentionPolicy, updateRetentionPolicy, deleteRetentionPolicy)
- System prompts advanced (forkSystemPrompt, analyzeSystemPrompt)

### Compliance
- **Compliance packs** — one-click activation of curated policy bundles (SOC 2 starter, GDPR starter, etc.) via "Apply Pack" dropdown on `/compliance`
- **Legal holds** with release/delete distinction; delete blocked until release
- Fixed a React rule-of-hooks violation that was crashing the compliance page (early return before all hooks declared)

### Bug Fixes
- OpenAI 400 for GPT-5+ and o-series models: use `max_completion_tokens` instead of deprecated `max_tokens`
- Retention policy update mutation: arity mismatch between schema wrapper and impl
- Legal hold mutations: removed FKs (`organization`, `created_by`, `released_by`) the standalone decoupling left dangling — would have crashed on first call
- `analyzeSystemPrompt` schema arg type: `list[str] = None` without `Optional` rendered as non-null in the schema

### Infrastructure
- 55 new GraphQL mutation tests covering happy path, tenant isolation, and error cases for the wired mutations
- Marketing-site live demo at `/demo` — Walnut-style HTML snapshots of the portal, click-through tab strip, modal variants for create dialogs, real assistant conversation captured
- `tsconfig.tsbuildinfo` and `hugo_stats.json` properly gitignored

---

## 1.2.2 — earlier
Initial public release.
