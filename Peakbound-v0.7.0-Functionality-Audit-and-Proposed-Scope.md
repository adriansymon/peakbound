# Peakbound: Taiwan Edition
## v0.7.0 Expedition Intelligence — Functionality Audit and Proposed Enhancement Scope
**Review status:** Draft for owner approval — Steps 1 and 2 only  
**Accepted baseline:** v0.6.1 Interaction & Explorer Layout Refinement  
**Review date:** 2026-12-18 (Taiwan time)

## 1. Baseline integrity and audit method

The actual standalone v0.6.1 HTML was inspected without editing its source. Its SHA-256 before and after the audit was identical:

`68393022da3a7f7890e42a2ae9c447adfd26628bd57bff7b52b3ca466dee3085`

Evidence consisted of the source implementation, the accepted v0.6.1 release report and underlying five test-suite logs (735 checks passed at release), and 46 additional targeted Chromium checks in independent, disposable browser contexts. Those additional checks covered 1440×900 and 390×844 viewports, light and dark themes, all six main pages, catalog counts, existing modules, independent record/plan/goal state, progress calculations, restricted-record semantics, saved-state reload, and uncaught page errors. The test fixture was synthetic, not the owner's actual saved profile. No production file, deployed site, personal records or approved preview file was modified.

The 735 original checks were reviewed, not rerun as part of this design review. The additional 46 assertions passed. Some assertions intentionally confirm current limitations rather than declaring the observed behavior ideal. Physical iPhone, Safari/WebKit, Firefox, live third-party tile availability, and external geographic/access-source currency remain unverified. This is an application audit, not a fresh survey of trail or permit conditions.

## 2. Step 1 — Functionality audit

### 2.1 Catalog and progression facts confirmed from the embedded source/runtime

| Collection | Catalog entries |
|---|---:|
| Xiaobaiyue | 100 |
| Guguan Seven Heroes | 7 |
| Baiyue | 100 |
| Total | 207 |

Each catalog entry has a stable key, name, region, collection and catalog elevation; relevant source/access/evidence metadata is retained. The app has 7 explorer ranks, 16 achievement definitions, and 5 available interface languages. One distinct saved catalog record awards 100 XP; editing it does not add XP. Plans and goals award none.

| Existing catalog region grouping | Entries |
|---|---:|
| Northern Taiwan | 42 |
| Central Taiwan | 84 |
| Southern Taiwan | 38 |
| Eastern Taiwan | 40 |
| Outlying islands | 3 |
| Total | 207 |

These are counts in the accepted Peakbound catalog, not counts of all mountains within geographic boundaries.

The baseline has 97 published peak-grade entries, 21 forestry grade entries, 2 park/route grade entries and 87 ungraded entries. Grade classifications from different sources are not interchangeable. Three catalog entries currently carry the app's restricted-summit designation; seven entries in total are excluded from automated location matching by the existing evidence eligibility rules (including the restricted entries). These are properties of the saved catalog revision, not claims about today's access conditions.

### 2.2 View and control inventory

| Area | Existing behavior to preserve | Meaningful improvement |
|---|---|---|
| Opening and navigation | Centered crest spotlight, original brand lockup and avatars; welcome checklist, dismissal and recurrence preference; six main navigation destinations; responsive navigation and appearance | No opening, header, nav or brand redesign in v0.7.0. Offer contextual discovery through existing navigation. |
| Peak atlas | Atlas, Collected and Map subviews; 207 searchable entries; collection, region, record/planned status, difficulty (source-grouped), sorting, Reset, load-more, progress counter; earned Expedition Foil | Add a transparent optional discovery aid using existing preferences/filters and stable IDs, not another catalog. |
| Expedition map | Embedded offline reference and terrain, source attribution and info control, map modes, zoom/recenter, directory, smart initial selection, selected-summit portrait, profile and plan controls | Preserve geographic context and exact terrain/marker data. Link discovery, region and planner modules to existing map/atlas behavior. |
| Summit inspector | Summit facts, photography and credits, source/access references, optional date, notes, one photo, GPX/GPS evidence summaries where eligible, explicit declaration, record editing/removal, inspector-map-draft return, reward reveal | Keep original evidence, access and record rules. Never create a record from a plan, a suggestion or a checkmark. |
| Base camp | Explorer rank, four metrics, collection crest cards and milestones, personal goals, upcoming plans, regional progress bars, map preview and recent expeditions | Enhance the existing planner/region sections and add one concise contextual insight slot; no duplicate dashboard. |
| Passport | Collection selector, stamp booklet with earned and unearned entries, owner eyebrow; summit inspector links | Use existing collection completion state for special visual recognition. Do not issue duplicate stamps. |
| Trophy case | Existing 16 achievements, earned/in-progress grouping, progress details, 7 ranks and XP rule | Add limited optional retrospective milestones, distinct from existing achievement counts. Present existing completion awards, not new duplicate trophies. |
| Field journal | Chronological-by-record-date-or-log-time cards, one optional photograph and notes per record; open and edit the actual record; empty state | Keep record workflow; use links from insights. Rich multi-visit history, multiple photos, journal filtering and timeline redesign belong to proposed v0.8.0 (not this scope). |
| Explorer | Profile/avatar/nationality edit, aligned cards, appearance, ambient sound and volume, grouped language list, guide, Welcome checklist, backup/import/reset, About and original collaboration links, celebration preference; full-width statistics, year selection, history and collection distribution | Extend existing statistics with regional detail only if helpful and without altering the accepted card geometry. Do not duplicate Base camp. |
| Dialogs and cross-cutting controls | Glacier inline calendar for plan dates, centered checkbox styling, close/cancel, custom dropdowns, tooltip/info and guide/about navigation, five interface languages, responsive/light/dark styles | Reuse unchanged components and actual translations. Any new copy gets all five language versions. No new native select/calendar style. |

### 2.3 Saved state and data contract

- Schema/version `1`, local storage key `peakbound.tw.v1`. State includes profile, one record keyed by each catalog entry, plans keyed by each catalog entry, a list of personal goals, the optional celebration preference, and optional remembered map context.
- A record includes valid optional date, notes, compressed photo, original logged timestamp, normalized GPX/GPS evidence summary, and applicable permitted-area designation. A declared record is personal, not independently verified ascent certification. Dates use Asia/Taipei; unknown dates remain unknown.
- An expedition plan includes optional date, notes up to 500 characters, and four preparation reminder flags. Plans are independent of records; a past record may exist for a future plan of the same catalog entry.
- Personal goals support annual distinct recorded-entry counts, collection lifetime counts, and highest declared summit based on catalog elevation. Up to 100 goals are normalized by stable IDs. Goal completion is derived, not a separate award.
- Backups export version 1 profile, records, plans, goals and celebration preference. Import previews precede merge; existing local records/plans/goal IDs are preserved. Legacy tracker imports remain supported. Avatar photo is opt-in for backup. The remembered map context, appearance, volume/sound, language and welcome dismissal are local/session preferences rather than all being part of the portable backup.
- No cloud account, synchronization, server-side recommendation model, shared tracking, repeat-visit history or automatic live route verification exists. Do not imply otherwise.
- New derived displays should not require a state migration. If explicit discovery preferences need persistence, propose one optional validated field with backward-compatible defaults and clear export/import/reset behavior before implementation; no silent new required fields. All existing state, key names, credits, photo policy and import semantics must survive.

### 2.4 Prioritized findings from inspection and fresh tests

**F1 — Planner date and record semantics (high; address within planner scope).** The current planner sorts all plans by date under “Upcoming expeditions,” even past and undated entries. In a synthetic case, a past-date plan, a future plan for a previously recorded peak, and an undated plan appeared together. A “Recorded” badge means a catalog record exists; it is not evidence the specific upcoming plan has been fulfilled. Clarify date status and record status separately, without deleting or automatically completing plans.

**F2 — Elevation metric semantics (high; address within milestone/insight scope).** Base camp's “Highest recorded” takes the largest catalog elevation from all recorded entries, whereas Explorer's “Highest declared summit” excludes restricted and permitted-area records. In a synthetic fixture with a permitted-area entry and a normal declared summit, Base camp returned 3,492 m, Explorer 1,092 m. Align to a shared eligibility-aware declared-summit calculation and wording; retain all existing record, collection, stamp and XP credit. Do not reinterpret permitted-area visits as summits.

**F3 — Discovery is currently filter/sort-driven (medium).** The app has sophisticated Atlas filters and a rank-based Explorer progression sort. The rank represents game progress, not readiness. A new discovery feature must explain matches and avoid using XP/rank or achievement pressure to select dangerous terrain. The existing sort and its source-system disclaimer are preserved unless explicitly approved otherwise.

**F4 — Regional progress exists already (medium).** The five-region Base camp module already shows per-region counts and bars. It is not a new feature from scratch. Enhance that module with explicit filter links and optionally detailed breakdown in Explorer Statistics. Use catalog-assigned regions once per entry; no new jurisdiction assignment.

**F5 — Existing milestones overlap proposed progression features (medium).** Collection cards already show thresholds (10/25/50/75/100 for the two 100-entry collections; 1/3/5/7 for Guguan), XP and medal totals, and the Trophy case already awards each full-collection achievement. Recognize the existing completion condition visually rather than adding a duplicate reward. Personal milestones must be distinct, optional and retrospective.

**F6 — Journal is one record per catalog entry (future phase).** A repeat visit edits an existing entry rather than creating a second visit event. Unknown dates sort by logged time in the existing recent list, but do not count in dated-year totals. Avoid language claiming number of actual hikes/visits or record dates for undated data. A multi-visit event model is a separate data architecture discussion for v0.8.0.

**F7 — Existing Base camp is already information-rich (design guardrail).** It already contains rank, metrics, planner, goals, collections, regional counts, map and recent expeditions. New insight content should consolidate and link, not add repeated rows, redundant metrics or promotional filler.

## 3. Step 2 — Proposed v0.7.0 functional scope (pending approval)

### 3.1 Personalized summit discovery — “Discover your next peak”
**Goal:** Turn the existing directory into an optional, understandable way to find catalog entries relevant to the explorer's chosen interests.

**Scope:** A small Base camp discovery entry point opens a focused collection of candidate peaks in/linked to Peak atlas. Candidate matching is local and deterministic, based on explicit collection, region, optional elevation range and any explicitly selected personal goal. Show a limited set (suggest 3 initially) with a plain-language reason, original name/photo/collection/region/elevation and original access/reference cues. Summit profile and Plan expedition use existing handlers. Provide Explore all or clear preferences. Fresh users see neutral options, not assumptions about experience; returning users can use a chosen goal. Existing records are excluded by default; already-planned entries are excluded from the new-discovery shortlist by default, but are still accessible in the planner and Atlas.

**Boundaries:** No GPS/location tracking, machine-learning service, live availability predictions, rank-to-difficulty recommendation, estimated readiness, route advice, or permission inference. Do not proactively suggest restricted or unresolved location/access-reference candidates; original catalog retains them with existing notices. Unknown grades do not become “easy.” Explicit filter matches do not imply safety. Preserve all Atlas browsing, map and search functions.

**Acceptance:** Fresh/returning, narrowly filtered, no matches, all catalog entries recorded, invalid legacy preference and restricted/reference cases work; each reason is traceable to the filter/goal; no records, XP, plans or permissions are changed until the user acts through existing controls.

### 3.2 Regional exploration progress — enhance existing Base camp region module
**Goal:** Give a meaningful sense of geographic coverage of the catalog.

**Scope:** Keep the five existing counts and denominators. Add percentage/remaining progress and explicit View region in Atlas (sets that region and opens the existing directory; other filters cleared only as an explicit action, with the active filter visible). An optional detailed breakdown by collection can live within Explorer Statistics and use its established year selector; distinguish lifetime coverage from selected-year recorded entries. Keep region assignments stable. Show zero, partial and full completion states.

**Boundaries:** No new map geometry, edits to coordinates/region assignments, inferred administrative boundaries, location tracking, or claim of complete geographic exploration beyond this catalog. No second redundant region dashboard. No new region reward required in this enhancement.

**Acceptance:** Counts total 207 in lifetime catalog; per-region values and links agree with current filters and records; annual subsets use actual dated records only, and undated records remain visible in lifetime totals; cross-region counts do not double-count a catalog key.

### 3.3 Expedition planner enhancement — “Expedition planner”
**Goal:** Make existing plans easier to review over time while preserving the distinction between planning and recording.

**Scope:** Expand the existing Base camp planner, not a new main navigation page. Provide an agenda/calendar overview with Today or upcoming, dates passed (needs review), and without target date. Preserve optional dates, the approved inline date picker, four preparation reminders and notes; maintain Edit, View on map, Remove and Add expedition. A day selection reveals the plans for that date; selecting a plan opens the same edit dialog. Keep chronological sorting, a clear undated bucket, and the record-exists designation separate from planning status. If a user has a record, it may link to that record but does not prove that a new plan occurred. A future plan remains future even if the same peak was visited before.

**Boundaries:** No automatic completion, removal, archival, notifications/calendar export, trip logistics estimates, live weather data or access/permit certification in this release. A past target date is a neutral prompt to edit/remove, not a failure. Four checked reminders indicate only personal checklist completion.

**Acceptance:** Correct Taipei date handling (today/past/future/undated), multiple plans on a single date, leap/month boundaries, edit/cancel/delete/backup and map return flow. No changes to records, XP, medals or goals from planning. Keep current footer, mobile scrolling and calendar accessibility.

### 3.4 Personal exploration milestones — limited retrospective recognition
**Goal:** Celebrate real personal development without creating competitive or potentially unsafe incentives.

**Scope:** Review the 16 existing achievements and personal-goal types; add a small set of genuinely distinct milestones, proposed examples: first eligible recorded summit in each region as an explorer's retrospective coverage moment, a first declared summit at/above 3,000 m (retrospective optional detail, subject to selection), and annual recorded-entry goal completion using existing targets. Regional milestones may be displayed as personal highlights rather than five additional permanent awards; annual goal completion is shown from its existing state rather than counted as a second medal by default. Clarify the shared highest-declared-summit metric across Base camp and Explorer using the same permitted-area exclusion already implemented in Explorer, including legacy restricted records. Show earned state from saved data; where record dates are unknown, indicate date not recorded. Respect skip-celebrations globally.

**Boundaries:** Keep the existing 16 definitions and 7 ranks. No extra XP, speed, elevation bonuses, distance bonuses, streak pressure, urgent countdowns, public ranking, risk-based challenges, verification claims or pressure to visit restricted areas. Do not treat a plan as an ascent. Do not infer readiness or eligibility from achievements.

**Acceptance:** Same number of unique records and XP before/after feature; completion and edits/removals recompute correctly; imported legacy records derive state; restricted/permitted records remain entitled to existing catalog credit while excluded from highest declared summit; historical imports do not trigger a flood of new celebration dialogs.

### 3.5 Collection completion experience — existing awards, enhanced presentation
**Goal:** Give the end of a collection a memorable and visually meaningful moment.

**Scope:** Enhance the existing collection crest card, Passport and Trophy case presentation when completion conditions already hold. Introduce a prestigious crest/certificate-style display (personal collection completion, not an official certificate), short summary, and a re-openable completed-collection view. First genuine transition to completion via a new saved entry may add one contextual reveal to the existing celebration rather than open a chain of dialogs. Previously complete collections display the recognition silently. Use existing catalog-entry completion rules, stamps, cumulative XP and collection titles/progress. Respect the celebration preference and reduced motion.

**Boundaries:** No duplicate completion achievements or stamp/card grants, no additional XP, no fake externally issued certificates, no design changes to approved lockup or other trophies, no new collectible economy. Distinguish catalog completion and permitted-area visit credit accurately rather than claiming every literal summit was climbed.

**Acceptance:** Test 0%, near completion, 100% across all three catalog sizes, import, record removal, re-addition, suppressed celebration, no duplicate rewards, and direct navigation from Passport/Trophy case/Base camp.

### 3.6 Expedition insights — “Your expedition outlook”
**Goal:** Make the established Base camp actionable rather than more crowded.

**Scope:** One compact, contextual summary within the existing Base camp structure. Use only derived saved-state facts: nearest dated plan, outstanding reminder items, active personal goal progress, latest recorded expedition (date if genuinely provided), or an unrecorded collection/region gap. Keep the content limited (suggest up to three relevant facts/actions). Provide existing direct actions such as Edit plan, View goal, View record or open discovery. New explorer: neutral first steps. Returning explorer: factual progress and chosen goals. At completion: recognition, no forced recommendation.

**Boundaries:** No duplicate regional/collection/plan modules, no live forecasting, automated coaching, safety claims, predictive completion dates, fitness or health assessment, motivational pressure, or background storage. Do not use the word “AI” unless a separately approved real model/service is implemented.

**Acceptance:** States are traceable to true saved records or explicitly chosen goals, empty/no-date/complete states are clear, local edits reflect immediately, no redundant controls, and responsive layout uses the existing hierarchy.

## 4. Proposed implementation boundaries and priority

| Priority | Work |
|---|---|
| P0 — shared correctness gates | F1 planner status/date distinction; F2 shared declared-summit semantics; no state/XP loss |
| P1 — core expedition companion | 3.1 discovery, 3.2 regional progress, 3.3 planner |
| P2 — meaningful celebration and continuity | 3.4 milestones, 3.5 collection completion, 3.6 insight summary |

All six are **proposed** within v0.7.0, subject to approval. No implementation now. Sequential integration after approval is recommended to isolate regressions.

### Design invariants for Step 3 and 4
- Source of truth: accepted v0.6.1, original brand icon and type, existing Glacier Liquid with Ambient Glow material and approved UI. Reuse actual embedded images/icons; no substituted approximation.
- Retain six main navigation views, approved Unified Glacier Card and Compact Alpine Banner systems, Centered Crest Spotlight entry, unified dimensional TW medallion, both collaborator logos and URLs, and original approved modals, planner and responsive Explorer layout.
- Reuse Merriweather/Inter typography, existing CJK fallback, warm cream/sage glass, Alpine forest/dim gold contrast, established radii, button styles, typography and interaction semantics from the actual stylesheet. Use existing mobile stacked patterns, fixed dialog header/footer, semantic controls, keyboard navigation and reduced motion.
- In Step 3–4, provide 2–3 concrete variants per approved enhancement, with desktop and mobile views in light and dark themes, rendered from actual isolated source-based prototypes. Show fresh/returning, populated/empty and applicable completed/undated/filtered states. Any prototype-only data will be visibly marked.
- Keep v0.6.1 untouched until owner explicitly approves preferred designs. Implementation then produces a separate v0.7.0 standalone HTML release; repeat existing regression suites plus new scenario tests.

### Explicitly deferred / out of scope
New navigation tabs, app-wide redesign, image/brand replacements, new geographic datasets/coordinates, external maps or routing changes, live weather/permits, route or risk recommendations, social/leaderboards, cloud sync/accounts, AI service, repeated-visit record model, expanded journal/media system, new XP rules, or a major generalized storage migration.

## 5. Approval requested

Approval of this document approves only the functional scope for design exploration, not a visual design or implementation. The suggested next review is Step 3 (two to three concrete options per approved area) and Step 4 (responsive rendered previews). Owner may approve all six scopes, request scope changes, defer specific enhancements, or refine milestone examples. Preserve the original baseline and its functionality until design choices have been explicitly confirmed.
