# Changelog

Semantic versioning. Each release lists changes for projects bootstrapped from an earlier template version.

## [Unreleased]

## [4.0.1] — ai-system v4 upgrade

Upgrades the bundled `ai-system` kit from 3.0.0 to 4.0.1, merged via `pull-template-update.md` (diff-based — no project-owned data overwritten).

**Obedience hardening**
- All `commands/*.md` — atomic numbered steps, explicit `Done when:` lines, `chain:` ledger logging in `checkpoints/session-log.md`, and `## Before You Stop` checklists.
- `checkpoints/in-progress.md` gains `## Preflight Receipt`; `checkpoints/session-log.md` gains the `**Chain Ledger:**` format.
- `protocols/small-model-profile.md` (new) — compact profile for small/fast models; `protocols/verification-rules.md` mechanically checks receipts, chain order, and index staleness.
- `evals/` (new) — bad/good transcript evals for all 17 commands.

**Index-first navigation**
- `index/state.md` (new, <30 lines) and `index/file-summaries.md` (new) join `repo-map.md`, now in one-line-per-directory format.

**Self-repair**
- `repair-seeds/` (new) — 12 cross-project failure-class seeds; `repair-system.md` links them by symptom; `fix-build.md` searches seeds before debugging.

**Optional stack packs**
- `skills/packs/` (new) — 11 optional packs (`python-data`, `angular`, `spring-boot`, `laravel`, `dotnet`, `docker-k8s`, `aws`, `github-actions`, `django`, `rag-llm`, `security-owasp`); `bootstrap-project.md` asks which to install and records `Stack Packs:` in `ai-context.md`.

**Program Hub & tool adapters**
- `commands/update-program.md` (new) — syncs project state to a cross-project Program Hub.
- `integrations/adapters/` (new, 14 files) — pointer-only shims (`AGENTS.md`, `CLAUDE.md`, `copilot-instructions.md`, `cursor-rules.md`) plus setup docs for opencode, Antigravity, Cline, Kilo, Claude Code, GitHub Copilot, Cursor, and MCP.
- `V3_TO_V4_MIGRATION.md` (new) — v3 → v4 upgrade guide; `ai-context.md` gains `Stack Packs`, `Program link`, and the `index/state.md` pointer.

**Upgrade**
Run `Execute command: pull-template-update.md`. Additive except for the rewritten commands and protocol docs; project-owned data (`planning/`, `memory/`, `checkpoints/` entries, `summaries/`, `testing/`, core knowledge docs) is preserved.

## [3.0.0] — v3 upgrade

Breaks the pattern of "everything is a role or a command" by adding self-invoking, on-demand expertise units and a record of every external resource the system evaluates.

**New subsystems**
- `skills/` — skill catalog (`SKILL.md` + trigger self-invocation), 9 skills: design-token-extraction, lean-debt-audit, rbac-page-scaffold, acid-transaction-review, universal-component-check, integration-wrapper-scaffold, pdf-html-asset-inspection, research, gh-stack (dormant stub).
- `tools/` — `registry.md` seeded with the full §13 evaluation table (35 rows) plus `tools/integrations/` docs for adopted resources (crawl4ai, markitdown, pdf-inspector, awesome-design-md, marketingskills, anthropics/skills, ponytail, excalidraw, recordly, hyperframes, awesome-mcp-servers, ASD-STE100).
- `design-references/` — reference-design library (`DESIGN.md` convention) + TEMPLATE.

**New commands**
- `audit-sources.md` — evaluate a batch of links; append to `tools/registry.md`.
- `visual-review.md` — live-preview comparison against the design system (browsing capability).
- `generate-design-md.md` — extract a reference's design language into `design-references/<name>/DESIGN.md`.
- `pull-template-update.md` — pull-based template update propagation (diff, never silent overwrite).

**Standards**
- `engineering-principles.md`: new §11–§24 (RBAC-as-config, ACID-awareness, universal component catalog, utility-class discipline, icons, iteration, integration folders, templated/previewable content, testing pyramid, compliance awareness, pagination, destructive-action confirm/undo, audit trails, agent-extensible verification CLI); old §10 enforcement becomes §25; documentation-style addendum (simplified single-meaning-word style).

**Compliance enforcement**
- Checkpoint/task-queue coupling: `plan-feature.md` now always traces task-queue mutations to `session-log.md`; `sync-context.md` flags task-queue-edit-without-trace as a compliance violation; `task-queue.md` gains a `last-synced` marker; `audit-drift.md` checks both.
- Mandatory command chaining: `Chains to` contract row on every command; `execute-feature`/`dev-cycle`/`refactor-codebase`/`fix-build`/`resume-session`/`cloud-session` wired to `update-ai-system.md`/`sync-context.md` at the right triggers; `verification-rules.md` and `audit-drift.md` mechanically check chain order.
- Advisory closing-turn reporting added to `entry-protocol.md`.

**Tiering**
- Tier 1 unchanged in size except two pointer lines. `skills/`, `tools/`, `design-references/` sit in Tiers 3/4.

**Versioning**
- Root `VERSION` + `CHANGELOG.md`; `bootstrap-project.md` records the installed version in `ai-context.md`.

## [2.0.0] — v2 revamp

Zero vendor references, explicit protocols, 12 commands with contracts, interruption-safe checkpoints, 9-point quality gate, freshness metadata, MCP-aware tool-discovery-first, task-complexity tags, supersedes links, auto-regenerable indexes. See `MIGRATION.md` for the v1→v2 path.