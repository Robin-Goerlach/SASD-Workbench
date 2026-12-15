# Study workflows and personal development — requirements supplement

[Deutsch](046_Study_Workflows_and_Personal_Development.de.md)

**Date:** 2026-12-15  
**Status:** Requirements and proposed design; not implemented or released  
**Scope:** shared Workbench capabilities and Biblical Research specialization. This supplement extends [product requirements](010_Lastenheft.md), [functional specification](020_Pflichtenheft_MVP.md), [architecture](030_Architektur_Dokument.md), [database design](040_Database_Design.md), [cross-cutting features](045_Cross_Cutting_Features.md), [roadmap](050_Development_Roadmap.md) and [test strategy](070_Test_Strategy.md). It does not redefine the existing V1 release/acceptance gate.

## 1. Purpose and scope

A notebook should help users capture a question at the moment it arises, investigate it with traceable evidence, preserve useful discoveries, return to their original work and, voluntarily, apply insights in everyday life. A small question must not require a large project or a completed research form. Conversely, an investigation must be able to grow without moving or copying its evidence.

The Biblical Research profile is the motivating use case: studying forgiveness may lead to a question about repentance; a passing reference to a religious title may prompt an independent ten-minute investigation; a study of self-control may lead to an ongoing personal practice goal. Technical troubleshooting, language learning and general research can benefit from the same capture, branching, concept and practice mechanisms. Reuse is contingent on the cross-profile gate in 045, not a mandate to put everything in Domain. Biblical passages, textual languages, theology, preaching and spiritual-development content remain profile-specific. Translation-project workflows remain distinct; a word study may link to translation work without becoming a translation deliverable.

## 2. Vocabulary and identity

A study is a stable logical research object, initially represented by an Entry (e.g. research_question) with a template and typed links. Do not introduce a second independent QuickStudy store. The following dimensions are orthogonal; labels are illustrative open keys, not a closed enum or a final schema.

| Dimension | Examples |
|---|---|
| Kind | question, word/concept, topic, historical investigation, evidence comparison |
| Scope | quick, regular, long-running |
| Workflow | inbox, active, paused, provisionally closed, closed, archived |
| Evidence state | open, provisional, supported, disputed, insufficient evidence |
| Relationship | independent, side track of, follow-up, references, supports, contradicts |
| Practice | optional linked goal/plan, not a research conclusion or evidence rating |

Scope is not determined by elapsed time. A side track is a contextual relationship, not another storage type. A word study can be quick, long-running, independent or a side track. Evidence state is not workflow state and is not an automated verdict on truth. Closing a study need not resolve all questions. One study may serve multiple investigations; multiple inbound references must not duplicate it. A study may be reopened or expanded without changing its ID, references, notes or sources.

## 3. Quick Studies and Quick Capture (QS)

| ID | Functional requirement and acceptance intent |
|---|---|
| QS-001 | Create a study with a question or short title in a single capture flow; no mandatory kind, sources, conclusion or separate project wizard. Supply a predictable notebook/inbox target; allow later classification. |
| QS-002 | Optionally capture trigger, date, observation, original wording and source/location; distinguish an unverified recollection from a verified quotation. |
| QS-003 | Link relevant passages from the profile's scripture-reference adapter; textual references work before full Bible integration. |
| QS-004 | Link original-language evidence and compare available editions/translations with verse/edition and source identifiers. Missing editions must not be fabricated. |
| QS-005 | Attach or reference external literature, lexica, historical sources and other evidence; record provenance and access/rights status. |
| QS-006 | Record distinct interpretations with attribution, arguments, counterarguments and supporting/contradicting evidence. |
| QS-007 | Record an editable personal conclusion separately from observations, source claims and interpretation. |
| QS-008 | Create or link unresolved questions and optional follow-up/review dates; unresolved items remain discoverable after closure. |
| QS-009 | Pause, resume and reopen; after application restart recover committed work and the last usable context. Never claim an unsaved draft was saved. |
| QS-010 | Expand a quick study into regular or long-running scope without cloning, changing identity, or losing links, attachments, evidence or history. |
| QS-011 | Link multiple studies with semantic relations and navigate back to their origins. |
| QS-012 | Show possible existing matches via local search; user chooses reuse, link or new study. Never silently merge similar questions. |
| QS-013 | Link findings to reusable concept/knowledge records without removing the original provenance. |
| QS-014 | Capture offline on supported hosts; future mobile hosts must capture locally and synchronize only through a separately designed, conflict-aware sync layer. Voice input is optional, explicit and not required for offline usability. |
| QS-015 | Revise provisional findings, preserve provenance and, when revision history is available, make earlier conclusions retrievable; never imply that current activity history is full version history. |
| QS-016 | Present conflicting sources/arguments side by side, with uncertainty, context and origin; no automatic theological verdict. |

Expected interaction: enter question, save, return to reading; optionally open it immediately or leave it in an inbox. A follow-up can be scheduled independently of study status. Search and filters show inbox, paused, open questions, scope and linked topics where structured support exists. Mobile/speech, automated suggestions and external source fetching are later enhancements, not V1 promises.

**Illustrative Biblical acceptance scenario (not a theological conclusion):** A user hears the formula “Habemus Papam” and captures “Is the title Father/Holy Father compatible with Matthew 23:9?” The study records the wording and source; separates Latin/Italian/Greek usage, etymology and current usage; links Matthew 23:5–12, John 17:11 and 1 Corinthians 4:14–17; compares context, religious interpretations and counterarguments with attribution. A question about historical adoption of the title becomes a follow-up. No doctrinal answer is preloaded as a fact; examples are research prompts, not verified historical findings or bundled copyrighted texts.

## 4. Side Track Research (ST)

| ID | Functional requirement |
|---|---|
| ST-001 | Start a new or link an existing investigation from a study, passage, selected term, note, quotation or source. Capture origin ID and optional edition/anchor/selection context. |
| ST-002 | Preserve the originating reading/editor position and pending changes; save or explicitly preserve a draft before navigating. |
| ST-003 | Allow arbitrarily nested logical branching (subject to normal resource limits), with a breadcrumb and return action. No hard-coded two-level hierarchy. |
| ST-004 | Choose investigate now or defer to inbox; deferred track retains origin and can be found independently. |
| ST-005 | Find existing investigations by label, variant or content; reuse by reference rather than duplicate. |
| ST-006 | Promote to independent study or change scope while preserving original relation and identity. |
| ST-007 | Show inbound/outbound links, shared references and open questions; archived/deleted or unavailable origins have explicit fallback, not a crash or silent data loss. |
| ST-008 | Preserve relation direction; reject self/duplicate branching edges, prevent cycles in any hierarchical parent projection, and safely traverse cyclic non-hierarchical semantic graphs. Multiple origins are valid. |

A navigation stack belongs to the host/application session, separate from persisted research relations. A source anchor should retain a stable reference plus fallback metadata; a changed edition or missing location must be reported. Return to the exact available anchor or a clearly identified fallback. A graph visualization is optional later, not necessary to make research usable.

## 5. Word and Concept Studies (WC)

| ID | Functional requirement |
|---|---|
| WC-001 | Create a reusable concept record with preferred label, aliases, language, subject and linked studies; homonyms and distinct senses must remain distinguishable. |
| WC-002 | Record original forms/lemmas, transliteration, morphology, senses, context and examples with source and edition. Profile provides Hebrew, Aramaic, Greek and scripture metadata; generic core does not parse doctrine or grammar. |
| WC-003 | Compare contemporary definitions, historical usage, translation variants and related/contrasting concepts; distinguish word origin from meaning in context. |
| WC-004 | Link primary text, extra-biblical usage, lexica, commentaries, different theological interpretations and counterexamples. Store references/locators; respect license restrictions on text storage and redistribution. |
| WC-005 | Separate source excerpts, observations, hypotheses, interpretations, personal application, conclusions and unresolved questions; label evidence strength as user assessment. |
| WC-006 | Reuse a concept from multiple studies, navigate backlinks, suggest potential duplicate/related records with user confirmation and retain distinct sense identifiers. |
| WC-007 | Update concepts without overwriting original study evidence; search by labels, aliases, language and linked references when structured indexing is introduced. |

Example: a forgiveness study leads to “What is repentance?” Distinguish regret, remorse, change of mind, change of conduct and related concepts as questions to investigate, not fixed synonyms. Record the original-language term and context, compare translations, review biblical cases and historical sources, document divergent interpretations and derive personal application separately. A later study about mercy links the same concept record. The personal knowledge lexicon is user-maintained and source-backed; it is not an authoritative dictionary or a replacement for the separate translation workbench.

## 6. Voluntary personal development / training (PT)

The aim is to assist application of knowledge through self-chosen goals, concrete practices and reflection. The generic practice mechanism is a candidate for reuse by learning/research profiles; spiritual training, scripture selections and pastoral/theological meaning belong to the Biblical Research profile. It is not a medical, therapeutic or pastoral decision system.

| ID | Functional requirement |
|---|---|
| PT-001 | Define, edit, pause, complete or abandon a personal goal with motivation, optional target period and linked studies/concepts. No compulsory schedule or fixed progression. |
| PT-002 | Link scripture, sources and user-selected principles to a goal, plan or individual exercise; distinguish template suggestions from user commitments. |
| PT-003 | Create editable exercises with context, intended action, optional frequency, notes, optional reminder and review date. Support one-off or repeated practice. |
| PT-004 | Record reflections optionally: what happened, response, alternative response, helpful principle/source, next intention; also prepare for anticipated situations. |
| PT-005 | Record completion of user-chosen activities and qualitative reflections; permit missed, skipped, paused and rescheduled activities without guilt-based messaging. No moral or spiritual maturity score, ranking, streak pressure or inferred character judgement. |
| PT-006 | Offer user-created reusable plans/templates, configurable phases and an explicit choice to start a new instance; template edits must not rewrite past reflections or existing commitments. |
| PT-007 | Offer opt-in reminders with neutral text, discreet default notifications, snooze/disable, and no public display of private content. Offline operation does not require external accounts or AI. |
| PT-008 | Keep private reflections out of general search previews, telemetry, automatic activity descriptions and ordinary shared exports by default; require clear user-controlled inclusion, including for any external AI or sync. Complete backup/recovery remains explicit and protected; never claim encryption that is not implemented. |
| PT-009 | Review a goal over time through user-authored reflections and optional factual activity history; no comparison against other people or doctrinal/moral compliance assessment. |
| PT-010 | Enable study → practice → reflection → new question/study; retain links and privacy boundaries rather than copying sensitive text. |

Example: Galatians 5:22–23 as a user-selected starting point for self-control; related passages might include Proverbs 16:32, 25:28, James 1:19–20 and 1 Corinthians 9:25–27. Optional four-phase plan: understand; observe triggers; choose and try an alternative response (e.g. think before answering); reflect and revise. Four weeks is only an editable example. Other possible subjects are patience, love, joy, peace, kindness, goodness, faith/faithfulness, mildness, forgiveness, humility, listening, handling criticism, gratitude, overcoming prejudice, conflict resolution, teaching, ministry, study routines and prayer. Terms vary by translation. The program supports the person's own choices; it must not judge belief, spirituality, health or moral worth.

Privacy gate: before storing sensitive personal reflection in a feature marketed as private, document threat model and actual protection; use scoped search/export/notification/log policies, isolated local data where appropriate, clear backup inclusion, access controls/encryption when available. Do not promise isolation from users of the same OS account, administrators, or a compromised device. No remote data transfer unless explicitly selected. Deletion behavior and backup retention must be clear. Use fictional data in public examples and automated tests.

## 7. Implementation boundary and staged delivery

Use existing Project/Entry/Template/Tag/Collection/EntryLink/Attachment/Search and neutral research-question/source templates first. Existing V1 workflow may approximate a study via manual template and links; do not label it as dedicated feature implementation. Proposed early post-V1 slice: question capture, inbox/status, stable link/reuse, origin/return, basic concept template and an optional goal/exercise/reflection template subject to privacy review. Add structured metadata only when filtering, anchor fidelity, integrity or privacy cannot be met with existing primitives. No migration in this documentation change.

Later: structured study facets, typed concept senses and source locators, backlink explorer, editable plans and occurrences, reminder scheduling, private export/search policies, mobile and sync, optional graph/duplicate suggestions. Existing V1 acceptance stays intact; avoid blocking personal study on full Bible corpus, graph, automation, mobile, AI or translation workbench. Establish concrete feature slices and acceptance evidence before announcing availability. Core services remain host-neutral; profile/host adapters handle scripture selection, terminology, notifications and permissions. No theology, health judgement or hard-coded profile vocabulary in the shared Domain.

Persistence constraints: stable IDs, transactional create/link where the use case promises both, idempotent retry, optimistic version checking, no destructive promotion, explicit relation lifecycle and archive/restore handling. Preserve references on export/backup with stable IDs and versioned metadata; respect source licenses and private selections. Migrate forward with new numbered migrations; use open vocabulary following ADR-002. Activity descriptions must not expose sensitive text, and committed domain mutations retain ADR-003 guarantees. No unapproved cross-project/data-root access; any later sync must preserve relationships and explicit conflicts without silent last-write-wins.

## 8. Acceptance and traceability

| Scenario | Covers | Required evidence before claiming completion |
|---|---|---|
| A-Q1 | QS-001,002,008,009,014 | offline capture with only question; restart, inbox, deferred review, resume; no required online dependency |
| A-Q2 | QS-003–007,015,016 | cited edition and locator, attributed opposing arguments, editable personal conclusion, missing source and explicit uncertainty; revision behavior |
| A-Q3 | QS-010–013 | same study ID and source/attachment links after expansion; duplicate suggestions never merge silently; concept backlink |
| A-S1 | ST-001–004 | three-level branch from passage/entry, save/draft safety, exact return or fallback, deferred track survives restart |
| A-S2 | ST-005–008 | shared child, promotion, inbound links, self/duplicate and hierarchical-cycle rejection, cyclic graph traversal, archived/missing origin |
| A-W1 | WC-001–007 | same label with two senses, aliases, source locators, evidence/interpretation separation, cross-study reuse and update |
| A-P1 | PT-001–006,009,010 | optional plan and exercises, skipped/paused/rescheduled, template revision independence, reflection linked to follow-up; no scores/rankings |
| A-P2 | PT-007,008 | notification off by default, discreet preview, no private text in logs/ordinary export or unauthorized search/AI/sync; explicit protected backup/recovery, retention and deletion behavior |
| A-X1 | all applicable | transactional failure/rollback, concurrent editing, restart, migration from existing database, export/restore stable links and privacy, offline and cross-profile reuse |

Add focused Domain/Application/Infrastructure tests and host interaction tests for each implemented slice; actual desktop/mobile interaction must be manually validated where automation does not cover it. Run the existing smoke gate and verify production composition when implementing shared services. Use synthetic fixtures, never real sensitive diaries. These are future acceptance cases, not test results.

## 9. Open decisions

Exact metadata/storage shape, cross-project scope, private-search and export implementation, notification host API, sync and conflict model, localized terminology, available and licensed Bible/lexicon sources, source anchors for editions and optional dedicated host remain to be decided before the corresponding implementation. Core admission requires at least two plausible profiles and a concrete neutral abstraction. No new external dependency or release commitment is made here.
