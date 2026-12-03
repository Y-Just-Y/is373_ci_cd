# Newark Briefing Desk · Group Plan and Build

Source index for **3. Group content system + problem research**. Continue the same evolving group record through Plan, Build, Release and Improve.

- [Checked release and remaining team work](https://civic.lwdgyasteri.com/group-plan#checked-release)
- [Public group draft](https://y-just-y.github.io/is373_ci_cd/group-plan.html)
- [Current Build notes · December 1](https://y-just-y.github.io/is373_ci_cd/group-plan.html#current-build)
- [Edit the shared HTML source on GitHub](https://github.com/Y-Just-Y/is373_ci_cd/edit/main/group-plan.html) · [HTML source](../group-plan.html)
- [Read the Civic server copy](https://civic.lwdgyasteri.com/group-plan)
- [Group Plan repository folder](https://github.com/Y-Just-Y/is373_ci_cd/tree/main/group-plan)
- [Optional owner workspace editing mirror](https://chatgpt.com/space/page_d3ef2e17c7f48191ab04cb20e265efd4)

GitHub is the shared editing route for verified collaborators. Public copies are reviewed published snapshots; future source edits need review and publication, not automatic synchronization. Juan does not need owner workspace access to read the full draft.

## Current Build · Updated December 1, 2026 Eastern

At Derrick’s request, AI assisted the first briefing feature in the existing
Civic application. The live `/briefings` page lists imported meeting choices. A signed-in
owner can create, edit and reload a private draft and assign an existing Civic
account read-only reviewer access. Source-based drafting is the default: copied
evidence with citation IDs, not an AI summary. AI-assisted drafting requires an
explicit method choice.

The immutable source packet contains one meeting passage and up to four agenda
passages with the same event ID, not the full agenda or voting history. It retains
text, URLs, IDs, versions and hashes, with a warning when current sources change.
Revision conflicts preserve unsaved fields and block an older save. Private
briefings use a separate database from the public source corpus. Approval,
review decisions and public briefing publication are not implemented.

**AI technical checks, November 30 at 10:34 p.m. Eastern:** Black/Pylint and
**312 checks** passed: 290 unit/integration tests, 18 APP-003 contracts and four
real Chromium journeys. These include 20 new mocked-AI boundary tests. Additional
AI browser inspection covered desktop/390px rendering, saved edit/reload/process
restart, reviewer read-only access and a simulated source-change warning. These
are bounded technical checks. A later single live-model trial is documented below;
the mocked cases do not measure general model quality.

**Live trial:** disposable Civic accounts created and edited source-based drafts
and one actual `gpt-5-mini` draft. The AI trial used meeting 302235 (version 1)
and agenda records 517769/517770 (version 2), with allowed citations. AI inspection
found the listed November 24, 6:30 p.m. Eastern/Council Chamber schedule and the
towing/impound and salaries topics consistent with the saved packet, preserving
record stages without occurrence or voting claims. This is one example, not a
general-quality result or human review. Both draft methods, edits, the owner
session and reviewer boundary survived an ordinary app restart. Test accounts,
sessions and drafts were removed afterward.

**Recovery and usage:** four saved SQLite backups were restored into isolated
temporary files; integrity and every table’s content fingerprint matched.
Existing users, corpus, source versions and vectors were preserved; Caddy and
the nightly timer were unchanged. There was one generation, no embedding call
and no automatic retry; exact cost was not measured. Vector coverage remains
11 of 17 passages.

- [Issue #11](https://github.com/Y-Just-Y/my-app-studio/issues/11) · branch [`codex/newark-briefing-desk`](https://github.com/Y-Just-Y/my-app-studio/tree/codex/newark-briefing-desk), commit `574fc35f8dbc97b88e4aabd6fec9feeb77c2d151`.
- [Draft PR #12](https://github.com/Y-Just-Y/my-app-studio/pull/12), stacked on `codex/portfolio-peer-feedback`; no merge is claimed.
- [Feature guide](https://github.com/Y-Just-Y/my-app-studio/blob/codex/newark-briefing-desk/docs/newark-briefing-desk.md) · [local check receipt](https://github.com/Y-Just-Y/my-app-studio/blob/codex/newark-briefing-desk/docs/checks/newark-briefing-local-2026-11-30.json).
- **CI:** Linux and Windows both passed [run 46569865034](https://github.com/Y-Just-Y/my-app-studio/actions/runs/46569865034) for deployed application revision `574fc35`.
- **Hosted feature:** [Civic `/briefings`](https://civic.lwdgyasteri.com/briefings) activated November 30 at 10:43 p.m. Eastern. Briefings, its stylesheet, Ask Newark, research and the personal portfolio returned verified HTTPS 200; anonymous briefing creation returned 401.
- **Deployment/check receipt:** [hosted verification and recovery](https://github.com/Y-Just-Y/my-app-studio/blob/codex/newark-briefing-desk/docs/checks/newark-briefing-hosted-2026-11-30.json).
- **Group Build Canvas submission:** Pending; no completed Group Build is claimed.

This is AI-assisted implementation/checking requested by Derrick, not Juan’s own
build, test or review contribution. Juan’s Civic-account confirmation, further
work and cross-review remain pending, alongside the planned manual/AI comparison
and the approval/publication workflow. His previously verified GitHub WRITE
access is a separate fact. Current Canvas deadlines take precedence over the
older milestone dates retained below; no new deadline is inferred here.

### Public-data dashboard and weather clock · November 30

At Derrick's request, AI added automatically checked Treasury, IMF, Census,
council and Open-Meteo readings to the [Civic homepage](https://civic.lwdgyasteri.com/#civic-clock).
The working Newark clock uses America/New_York time; original condition-driven
weather scenes support reduced motion and a three-day model forecast. Census
compares the same 2025 ACS release for Newark, Jersey City and Paterson, with
margins of error. The world figure is government debt as percent GDP, excluding
private-sector debt. Estimates, projections and introduced-budget status retain
their labels.

Source `c621fa0` activated at 11:48 p.m. Eastern after
[Linux/Windows CI](https://github.com/Y-Just-Y/my-app-studio/actions/runs/46577815954)
passed. All five actual feeds returned `ok` over HTTPS. The local full check
passed 515 cases; Windows passed 513 with two OS-dependent symlink skips. At
11:50 p.m., a real scheduled run succeeded and skipped fresh providers correctly.
Minimum intervals are 15 minutes for weather, an hour for council/Treasury,
a day for Census and a week for IMF, inspected by a five-minute scheduler.
The browser checks the saved cache every minute. Publisher dates remain visible.

The selected council import added three sources: current coverage is 19 sources,
20 passages and 11 compatible vectors. Prior source versions, vector bytes,
reviewed budget facts and private database fingerprints were preserved. The new
December meeting is available lexically; complete semantic coverage needs the
explicit paid embedding step. The app-only recreation retained the cache;
four-database archives before and after activation passed separate restores.
Caddy and the existing nightly budget timer were preserved. The worker uses
only the private Census credential and made zero model/embedding requests.

[Issue #13](https://github.com/Y-Just-Y/my-app-studio/issues/13) ·
[Draft PR #14](https://github.com/Y-Just-Y/my-app-studio/pull/14) ·
[Sources/ETL/update guide](https://github.com/Y-Just-Y/my-app-studio/blob/codex/civic-live-data/docs/civic-live-data.md) ·
[Hosted check/recovery receipt](https://github.com/Y-Just-Y/my-app-studio/blob/codex/civic-live-data/docs/checks/civic-live-hosted-2026-11-30.json).
This does not establish Juan's contribution, human cross-review, the manual/AI
comparison, publication or a new Canvas submission.

### Guarded assistant and meeting summaries · December 1

Derrick requested an advanced Newark assistant, researched token/prompt-injection
safeguards and signed-in meeting summaries. [Ask Newark](https://civic.lwdgyasteri.com/ask)
can select one validated read-only tool for saved records, cached Newark weather
or same-year city statistics. Compatible numeric differences are calculated by
the server. No arbitrary URL, command, account/private-draft read or publication
tool is available; national/world debt remains separate dashboard context.

At the [Briefing desk](https://civic.lwdgyasteri.com/briefings), an explicit
**Summarize meeting** click produces a cited preview of one meeting passage and
up to four selected linked agenda passages. It does not save/share a draft or
establish complete minutes or voting outcomes. Source-based drafting remains
the default free path.

Source `36c7e53` activated December 1 at 12:35 a.m. Eastern after
[Linux/Windows CI](https://github.com/Y-Just-Y/my-app-studio/actions/runs/46583320283)
passed. Local checks passed 627 cases; Windows passed 625 with two OS-dependent
symlink skips. Controlled offline checks include 39 assistant/adversarial cases
and actual gateway/HTTP/ledger integration with a mock provider transport.

Two real paid operations used an isolated disposable member. The 2025 ACS answer
kept Newark's 20.7% poverty estimate (MOE ±3.5), Jersey City's 13.5% (MOE ±2.3)
and their server-calculated 7.2-percentage-point difference. The December 2
meeting summary cited three saved passages, retained the 12:30 p.m. Council
Chamber schedule, and distinguished first-reading agenda topics from adoption
or votes. Both UUID replays returned 409 without additional usage or draft writes;
an obvious credential override was refused before a model call.

Three actual Responses calls used 3,785 input and 759 output tokens (4,544 total),
with zero embeddings and zero automatic retries. Exact dollar cost was not measured.
The disposable account/sessions were removed while charges were retained.
All paid web paths share persistent authenticated request/token limits, including
ten operations/account and thirty/app per UTC day, daily token ceilings and a
one-million-token pilot allowance across days. Admins use the same limits.
Provider billing and other clients remain separate. These bounded checks do
not certify general model accuracy or injection resistance; citations need review.

An ordinary app-only restart preserved all four databases’ complete table
fingerprints, including charged usage and circuit state. A separate network-disabled
restore of the final four-database archive matched every archived table. Original
users/admin, drafts, corpus versions and vectors were preserved. Caddy, both
private environments, Compose and both timers were unchanged. Signed-out
desktop/390px pages retained readable login gates; signed-in UI uses controlled
Chromium fixtures plus the actual isolated HTTPS operations above. A later
Open-Meteo TLS handshake timeout kept the last good weather reading explicitly
stale while scheduled checks continued; certificate validation was unchanged.

[Issue #15](https://github.com/Y-Just-Y/my-app-studio/issues/15) ·
[Draft PR #16](https://github.com/Y-Just-Y/my-app-studio/pull/16) ·
[Use/operator guide](https://github.com/Y-Just-Y/my-app-studio/blob/codex/civic-assistant-guards/docs/civic-assistant.md) ·
[Primary-sourced safety research](https://github.com/Y-Just-Y/my-app-studio/blob/codex/civic-assistant-guards/docs/research/civic-ai-safety.md) ·
[Hosted trial/recovery receipt](https://github.com/Y-Just-Y/my-app-studio/blob/codex/civic-assistant-guards/docs/checks/civic-assistant-hosted-2026-12-01.json).
AI assisted implementation and checking at Derrick's request. Juan's own work,
cross-review, the manual/AI comparison, approval/publication and Group Build
Canvas submission remain separate pending tasks. No merge is claimed.

## Historical Plan index · November 17, 2026 snapshot

The original Plan below is retained with its proposed work, dates and receipts.
Its “planned” and “no results” statements describe that snapshot; use the current
Build notes above for the first implemented feature.

## Proposed workflow

Import a bounded selection of official Newark council records, normalize and version them, prepare a cited briefing, obtain the other teammate’s review, and publish only the approved revision. The full record contains the reader/problem, permitted-source scope, alternatives, stories and planned checks.

| Proposed work | Owner | Reviewer |
| --- | --- | --- |
| Source contract, ETL, versioning and repeat-import checks | Derrick | Juan |
| Briefing editor, review/publication and related checks | Juan | Derrick |

Architecture, integration and evaluation need joint decisions and named tasks. This split remains proposed.

## Status and starting evidence

**November 16, 2026:** Derrick reports that Juan agreed to the Newark Briefing Desk topic. Initial Plan publication `c9728b` passed [Actions](https://github.com/Y-Just-Y/is373_ci_cd/actions/runs/44004368448), and the public HTTPS mirror/repository links were verified for read-only review. Derrick’s original on-time Group Plan entry was submitted at 9:43 p.m. Eastern; its receipt was verified in Safari.

**November 17:** Derrick confirmed Juan’s GitHub username as `jyb4`. A WRITE invitation to this repository was created at 18:11:27 UTC, accepted, and active WRITE access was verified through GitHub. The Civic page and stylesheet were verified HTTPS200 after app-only deployment at 18:28:23 UTC; [PR10](https://github.com/Y-Just-Y/my-app-studio/pull/10), [Linux/Windows CI](https://github.com/Y-Just-Y/my-app-studio/actions/runs/44147712710), 291 local checks and desktop/390px inspection support this Plan-copy release.

**Updated Canvas receipts, November 17:** [individual attempt 2](https://njit.instructure.com/courses/70733/assignments/769188?submitted=2) succeeded at 1:29 p.m. Eastern and [Group Plan attempt 2](https://njit.instructure.com/courses/70733/assignments/769189?submitted=2) at 1:30 p.m. Both were verified in Safari and marked late by Canvas, with Additional comment exactly `Updated submission`. Both original November 16, 9:43 p.m. on-time attempts remain preserved. Receipt links require Canvas access. Juan’s own Group Plan entry remains pending.

The exact pilot, work split, Juan’s group research/review response and implementation remain pending confirmation. His supplied portfolio feedback is separate from group Plan/RAG walkthrough feedback. Group implementation and integrated checks are planned; verified WRITE permission does not establish a contribution or completed group review.

[Derrick’s existing individual RAG source](https://github.com/Y-Just-Y/my-app-studio/tree/codex/newark-civic-rag) and [Newark research](https://civic.lwdgyasteri.com/research) are a prior individual baseline, not completed group work or Juan’s contribution. AI assistance and actual contribution notes are identified in the full group draft.

This folder currently contains the group Plan index. The group implementation location will be recorded after agreement. Public read-only Plan links do not establish teammate review, editing access or repository collaboration.

## Checked release · December 1–2, 2026 Eastern

The [checked-release section](https://civic.lwdgyasteri.com/group-plan#checked-release) records the integrated source, draft, review and publication workflow, repeat imports, permissions and recovery.

Current Canvas Group Review 3 is due December 11 at 11:59 p.m. Eastern; the class demo must be complete by December 10 at 2:20 p.m. Each member submits their own contribution line. The earlier Plan and Build text above is historical; their old “not implemented” statements do not describe the current release. The original manual/AI experiment remains pending separately from the measured same-packet source-excerpt/AI presentation example.

**December 3 update.** Juan submitted published-briefing title search in [PR #23](https://github.com/Y-Just-Y/my-app-studio/pull/23). The [title-search check](https://civic.lwdgyasteri.com/group-plan#checked-release-title-search) records 55 passing tests on the exact PR, two additional findings, and 62 passing tests with a separate local correction. The November 24 briefing is assigned to Juan. His decision, both teammates’ personal checks, and publication remain pending.
