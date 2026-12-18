# Peakbound v0.6.1
## Interaction & Explorer Layout Refinement
Release date: 2026-12-18 (Taiwan time)

### Approved scope
- **Glacier Inline Calendar:** optional date button opens a rounded calendar within the planner's scrollable body. The original native modal retains its separate stationary action footer. The date uses the existing ISO date-only plan format. Month controls, arrow keys, Home/End, Page Up/Down, Enter/Space, Today, Clear and Escape are supported.
- **Integrated Header:** Preparation reminders now use the approved internal heading, hairline dividers, 44px minimum reminder rows and centered SVG ticks. Native checkbox semantics remain intact, including welcome, consent, backup, declaration and celebration controls.
- **Smart Context Default:** a fresh map shows an empty prompt with explicit Yushan and Datun Shan chips. A returning map prioritizes the last explicitly viewed, selected or planned valid summit; if absent, it uses the earliest upcoming/undated saved plan, otherwise the prompt. Restored state is labeled Continue exploring. Filtering out a selected peak does not select a different one automatically. Explicit inspector-to-map positioning and draft return remain available.
- **Full-width below with aligned cards:** profile and settings share matching desktop top and bottom edges at widths of 880px and above. Below 880px they stack with matched margins and consistent spacing. All four statistics metrics, history, collection distribution, year selector and disclaimer remain below.
- **Celebration preference:** the permanent control is now in Explorer Settings; the celebration modal retains its opt-out control and both use the same existing saved preference.

### Baseline integrity
- Baseline: peakbound-taiwan-0.6.0-expedition-progression.html
- Baseline SHA-256: 427224221010db7d7ae477375f2e8ff4863b822cc5f8336cbd09f06b5740adb4
- Release: peakbound-taiwan-0.6.1-interaction-explorer-layout.html
- Release SHA-256: 68393022da3a7f7890e42a2ae9c447adfd26628bd57bff7b52b3ca466dee3085
- SOURCE catalog and GEO_REVIEW provenance objects: exact byte match to v0.6.0.
- All 76 embedded base64 asset payloads: exact byte match, including approved brand artwork, profile imagery, icons and geographic imagery.
- 207 mountains retained; collection counts 100 / 100 / 7.
- Existing storage key and backup schema version 1 unchanged. The only optional new local state field is a validated summit context key; it is not a summit record, and is not exported in backups. Legacy plans can provide context after import.
- Original collaboration URLs and logo payloads retained; four About items and all five language labels retained.
- JavaScript syntax checks passed.

### Browser tests
Chromium 158.0.8127.0, actual standalone HTML opened locally. Offline testing exercises the embedded assets and terrain without relying on remote tile services.

| Suite | Passed |
|---|---:|
| Responsive layout and new controls: 1440×900, 1024×768, 880×700, 768×1024, 390×844, 320×568, 844×390; both light and dark themes | 315 |
| Existing interface regression: navigation, Guide & tips, quick-start checklist, sound volume, language choices, About panels, original collaboration logo images and new-tab link routing, persistence | 344 |
| Saved-state and migration flow: v0.6.0 state, saved map context, search filtering, five localized planner/calendar languages, plan editing, summit reward, settings synchronization, backup export and mobile import | 26 |
| Real desktop/mobile record workflow: goals, inspector-to-map draft return, declaration tick, summit record and reveal, XP, passport, journal, edit without extra XP, settings, backup checkbox | 30 |
| Real desktop/mobile map regression: offline terrain, attribution, circular info, directory selection, camera focus, reference mode, plan saving | 20 |
| **Total** | **735** |

All listed suites passed. During development the test harness had overly strict locator/count/case assumptions; those were corrected and the corresponding suites rerun. An actual declaration-checkbox pointer interception discovered during testing was fixed and verified on desktop and mobile.

### Testing boundaries
- Mobile dimensions and touch/device pixel ratio were simulated in Chromium, not tested on a physical iPhone. Safari/WebKit and Firefox were not installed in the test environment.
- External live terrain/satellite tile servers and collaboration websites were not tested for availability; embedded map functionality and actual external-link destinations were verified. Link navigation was intercepted to validate the exact target URL without querying the live services.
- Original v0.6.0 and approval prototype files were not overwritten.
- A local HTML file opened in iOS Files/ChatGPT Quick Look may not run all JavaScript; use a normal browser or GitHub Pages instead.
- Back up the existing progress before replacing a deployed index.html. A different file URL, browser, domain, or private-browsing session may have separate local storage even though the data schema is compatible.
