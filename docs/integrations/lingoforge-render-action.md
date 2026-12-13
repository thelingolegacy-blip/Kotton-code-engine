# LINGOforge Render Action — Integration Contract

**Status:** Draft implementation contract  
**Owner:** LINGOforge (orchestration, policy, audit, and release control)  
**Studio adapter:** Kotton's Code Studio OS  
**Initial provider adapter:** Higgsfield video generation  
**Execution scope:** Private development/staging only

## Purpose

Add a first-class **Render** action to the LINGOforge Command Center. The action starts a governed media-render workflow from a selected Kotton's Code project or other authorized LINGO experience. LINGOforge remains the control plane; provider integrations are replaceable adapters, not the source of workflow policy.

This document is an integration contract, not evidence that a working UI or provider connection has already been deployed.

## User flow

1. **Prepare** — select a project, asset manifest, aspect ratio, duration, output profile, and provider/model.
2. **Validate** — check project permissions, required assets, media roles, prompt policy, provider availability, and output constraints.
3. **Estimate** — request a provider cost/credit quote. Display model, duration, resolution, estimated credits, and any adjustments.
4. **Approve** — show the exact quote and request explicit user confirmation before any paid or credit-consuming submission. Never silently select a paid balance when the provider requires a choice.
5. **Submit** — create one render job with an idempotency key; store the provider job ID and immutable request snapshot.
6. **Track** — show queued/running/completed/failed/canceled state and provider progress. Poll or receive callbacks without duplicate submissions.
7. **Review** — expose preview, thumbnail, duration, dimensions, and source/job metadata. A completed provider job is not automatically accepted.
8. **Accept / Reject** — require reviewer decision and record evidence, reviewer, timestamp, and reason.
9. **Export** — only accepted artifacts may be handed to downstream distribution workflows. Publishing or production deployment remains a separate gated action.

## LINGOforge action contract

Suggested action identifier: `media.render`

Request:
- `project_id`, `asset_manifest_id`, `prompt`
- `provider`, `model` (default provider model may be represented as `auto`)
- `duration_seconds`, `aspect_ratio`, optional output profile
- explicit `approval_id` for any billable submission
- caller identity and request idempotency key

Response:
- `render_job_id`, `provider_job_id`, `status`
- normalized provider/model actually used and any adjustments
- quote/approval references, timestamps, and audit event IDs
- artifact references only when returned by the provider

Normalized states:
`draft` → `validated` → `quoted` → `awaiting_approval` → `queued` → `running` → `completed` → `review_pending` → `accepted` → `exportable`

Terminal alternatives: `rejected`, `failed`, `canceled`, `expired`.

## Provider adapter boundary

Implement a provider-neutral interface with:
- `validate(request)`
- `estimate(request)`
- `submit(request, approval)`
- `getStatus(providerJobId)`
- `cancel(providerJobId)` when supported
- `normalizeArtifacts(providerResult)`

The Higgsfield adapter maps these operations to its video model catalog, cost-estimate operation, video-generation submission, and job-status operations. Provider credentials remain server-side in a secret manager; never expose them to browser clients, logs, repository files, or generated artifacts.

Do not hard-code a model ID, assume a price, or treat a prior estimate as a current quote. Persist the exact quote and submitted parameter snapshot. If the quote changes, require fresh approval.

## Governance and safety controls

- Development/staging only until independent acceptance and explicit release authorization.
- No production DNS, routes, deployment, distribution, or live financial transaction is part of this action.
- Enforce authorization on the server for every operation; UI visibility is not access control.
- Require explicit approval for any credit-consuming submission; no auto-retry after ambiguous transport timeouts.
- Use idempotency keys and reconcile unknown submission outcomes before retrying.
- Record actor, request hash, provider/model, quote, approval, provider job ID, state transitions, artifact hashes, reviewer, and rollback/cancel outcome.
- Keep user-supplied media private and scoped to the project; validate content type, size, and provider-supported media roles.
- Treat provider output as untrusted until integrity checks and human review pass.
- Never equate `completed` with `accepted`, `published`, or `live_verified`.
- G02 remains FAIL / UNVERIFIED; this work does not clear the gate or authorize production release.

## Kotton's Code acceptance fixture

The first demonstration profile should preserve the previously approved creative brief:
- Title: **KOTTONSCODE — EIGHT LITTLE STORIES. ONE BIG LOVE.**
- Format: 16:9, 15-second private mock trailer
- Palette: ivory, champagne-gold, and pale-blush
- Story: family-focused introduction to the litter arriving October 26, 2026
- Do not invent puppy names, identities, markings, or individual characteristics. Use only verified supplied media and descriptions.

The fixture is a test input, not authorization to submit a paid render. A render is only submitted after the quote and exact spend are shown and approved in the action flow.

## Acceptance criteria

- [ ] Render action appears in the LINGOforge development Command Center for authorized users.
- [ ] Action is wired to a server-side orchestration endpoint, not directly to provider credentials from the client.
- [ ] Validation and cost preflight run before submission.
- [ ] Exact quote, model, duration, output profile, and adjustments are shown before approval.
- [ ] Paid submission is impossible without an explicit, auditable approval record.
- [ ] Idempotency and ambiguous-timeout reconciliation prevent duplicate paid jobs.
- [ ] Job status and provider artifacts are normalized and traceable.
- [ ] Completed output enters review; acceptance is a separate recorded decision.
- [ ] Automated tests cover authorization, validation failures, quote changes, missing approval, duplicate requests, provider errors, timeout reconciliation, and state-transition guards.
- [ ] Evidence includes commit SHA, CI workflow/run/job, test logs, artifact/checksum, reviewer, and rollback/cancel procedure.
- [ ] No production configuration or release gate is changed by this implementation.

## Implementation status and repository ownership

Canonical ownership is split across the existing repositories:

- `thelingolegacy-blip/TheLingoLegacy` — LINGOforge control plane, protected gate manifest, and Forge CLI.
- `thelingolegacy-blip/TheLingoLegacy-Web` — authenticated studio UI and server-side application integration.
- `thelingolegacy-blip/Kotton-code-engine` — KottonsCode creative workflow and this integration contract.

The Forge CLI now has a provider-free `media.render` preflight implementation on draft PR [#846](https://github.com/thelingolegacy-blip/TheLingoLegacy/pull/846). It validates private development/staging requests, hashes the immutable request, validates approval-to-quote binding, and enforces render lifecycle transitions. The KottonsCode fixture is included in that PR.

**This is not yet an executable provider render.** No authenticated studio UI, server-side provider adapter, live quote retrieval, durable job store, provider submission/status/cancel, or artifact ingestion has been accepted. No provider credentials or credits are used by the preflight. The next implementation must be completed in the Web repository behind its existing authenticated identity boundary; it must not expose an unauthenticated render endpoint.

The G02 hold, production block, and independent acceptance requirements remain unchanged.
