# Changelog

All notable changes to SASD Workbench will be documented in this file.

The project follows a pragmatic form of Semantic Versioning while it is below 1.0.

## [Unreleased]

### Added

- Documentation only: planned quick studies/quick capture, branching research, word and concept studies, and voluntary personal development (QS/ST/WC/PT), with bilingual specification, core/profile boundaries, privacy rules, roadmap and future acceptance cases. No implementation, schema migration or change to V1 acceptance status.

- Shared .NET 10 project configuration and pinned SDK.
- Neutral `Project` and `Entry` domain entities.
- Application services and repository contracts for projects and entries.
- SQLite connection factory and embedded migration runner.
- Initial V0.1 schema for settings, projects, and entries.
- SQLite project and entry repositories with optimistic version checks.
- Local Workbench data-path abstraction.
- Minimal WinForms desktop host for project and entry editing.
- Package-light end-to-end Core smoke test.
- GitHub Actions CI workflow.
- Agent engineering guardrails in `AGENTS.md`.
- V0.5 Core Content support for templates, tags, entry-tag assignments and controlled attachments.
- SHA-256 hashing and controlled local storage for attachment files.
- Template-based entry creation.
- V1 hierarchical collections with many-to-many entry membership.
- V1 typed entry relations and lightweight activity logging.
- V1 entry search and filters for project, type, status, collection and tag.
- Portable Markdown project export including attachment copies and hashes.
- Full local backup/restore with SQLite snapshots, archive validation, path-traversal protection and pre-restore safety backups.
- Shared `AddSasdWorkbenchCore(...)` dependency-injection registration for reusable Workbench hosts.
- Profile-neutral V1 entry type catalog for notes, research questions, sources, observations, hypotheses, findings and conclusions.
- Profile-neutral Core template catalog for the shared V1 research/knowledge workflow.
- Central open relation vocabulary with stable built-in keys and validation for profile-defined relation keys.
- Focused WinForms dialogs for project-scoped search, collection membership, typed relations and activity history.
- Desktop commands for portable Markdown project export and validated full backup/restore.
- Stable `CoreActivityTypes` keys for automatic Core history records.
- Transactional automatic activity recording for SQLite-backed project, entry, template, tag, collection, relation and attachment-metadata mutations.
- Developer Guide describing shared-Core extension rules, migration/storage boundaries and host composition.
- Test Strategy covering unit/integration growth, the real SQLite smoke path, recovery gates and failure-path expectations.
- V1 Internal Acceptance Test checklist for repeatable desktop, recovery and UX validation.
- ADR-003 documenting lightweight activity-history guarantees and explicit non-goals.
- Focused WinForms content dialogs for reusable templates, tag assignments and controlled attachments.
- Desktop workflow for creating entries from templates and saving the current entry as a project- or profile-scoped template.
- Desktop attachment comment editing backed by the shared Application service.
- Layered xUnit v3 test projects for Domain rules, Application use cases and real SQLite/file-system Infrastructure integration.
- Focused regression coverage for wildcard-safe entry search, cross-project relation rejection and transactional attachment compensation after a forced activity failure.
- Application- and SQLite-level regression tests for stale Project/Entry writers and lost-update prevention.
- WinForms `--data-root` startup option for isolated acceptance, experiment and support data sets without changing Core path abstractions.
- Non-visual WinForms host tests for strict startup-option parsing and isolated data-root resolution.
- Dedicated desktop concurrency-conflict presentation and host regression tests that explain blocked stale saves without discarding unsaved editor text.
- `docs/085_V1_Concurrency_Conflict_UX.md` documenting the V1 stale-editor recovery contract and deliberate absence of automatic merge/retry.

### Changed

- Implementation baseline moved from the original .NET 8 planning assumption to .NET 10 LTS for the new shared codebase.
- WinForms startup now consumes the same canonical Core registration that future specialist Workbench hosts can reuse.
- The V1 Core smoke test now validates the production composition root in addition to real persistence, migration, search, export and backup/restore round-trips.
- Entry relations now normalize stable machine keys to lowercase snake case while still allowing future profile-specific relation types.
- The desktop shell now delegates V1 Core tools to focused dialogs instead of adding persistence or feature logic directly to `MainForm`.
- SQLite repositories now write automatic activity records in the same database transaction as the primary mutation; idempotent no-op assignments do not create duplicate history.
- The V1 smoke test now forces an activity-write failure to verify rollback and verifies that backup/restore returns activity history to the same point in time as the restored data.
- Profile-specific template queries now also include shared `general` templates, matching the existing template-use rules for specialist Workbench hosts.
- The V1 acceptance checklist now covers templates, tags, attachments, isolated test data, stale-editor concurrency and recovery behavior before V2 work begins.
- CI now runs focused Domain, Application, Infrastructure and non-visual WinForms-host tests before the broad V1 Core smoke test so failures are localized to the smallest useful layer.
- Project and Entry mutation use cases now require the version originally observed by the caller; SQLite repeats the version predicate to protect the race between Application validation and persistence.
- Optimistic-concurrency conflicts now surface as the profile-neutral `OptimisticConcurrencyException` regardless of whether the conflict is detected by Application logic or the SQLite adapter.
- Desktop startup validates host options before directory creation, migration or DI setup; malformed options fail rather than silently selecting the normal per-user data directory.
- The WinForms Entry editor now handles optimistic-concurrency conflicts separately from ordinary failures: it leaves unsaved fields untouched, shows a warning rather than a generic error, and tells the user to preserve/compare/merge before a conscious reload and retry.

### Fixed

- Corrected SQL clause composition in SQLite entry search that could produce `FROM entries eWHERE ...`.
- Disabled connection pooling for transient backup snapshot/validation databases so Windows file handles do not block archive creation or restore file moves.
- Aligned template listing with template creation rules so a specialist profile can discover the shared general templates it is allowed to use.
- Prevented a stale Project/Entry editor from overwriting a newer persisted version merely because the Application service reloaded that newer version immediately before saving.
- Prevented an invalid acceptance/test data-root command from silently falling back to the normal Workbench data location.
- Prevented a rejected stale Entry save from being presented as an undifferentiated desktop error with no safe recovery guidance.

## [0.0.0] - 2026-05-12

### Added

- Initial repository documentation: Lastenheft, Pflichtenheft, architecture document, database design, license, README, and early UI mockup.
