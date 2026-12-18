# Peakbound Taiwan Edition v0.7.1
## Visual Harmony & Experience Refinement

This standalone build leaves v0.7.0 and v0.6.1 intact. Before switching files, export a JSON backup in Explorer → Data & backups. Open the new HTML in a JavaScript-enabled browser. Local storage can be separate for each file or browser. If you see a fresh profile, restore the backup there and check your records, plans and goals before retiring your previous copy.

## Seven approved improvements

1. **Calendar.** Moving to another month clears the selected day and returns to All plans. Today selects the current day.
2. **Discovery.** Start with three recommendations and reveal up to six more at a time. The count tracks visible results without repeating peaks.
3. **Keyboard focus.** Reset announces the result count and loading more moves focus to the first new card. Closing discovery returns focus to the opener or the planner discovery control if saving a first plan replaced the opener.
4. **Agenda.** Today and upcoming plans start expanded. Needs review and Unscheduled start collapsed. Rescheduling updates the plan grouping.
5. **Regional progress.** Base camp uses three cards above two on desktop and two pairs above a full-width fifth card on mobile. Explorer uses five compact rows with a selected-region breakdown.
6. **Passport.** The folio surfaces up to eight earned stamps first and opens the corresponding booklet. The full catalog remains available.
7. **Field journal.** Dated records retain their order. Records without an expedition date have their own group rather than an inferred climb date.

## Regression results

| Coverage | Result |
|---|---|
| Desktop and mobile workflows | 117 checks passed, zero reported errors across 1440 and 390 px in light and dark modes. The initial first-plan focus failure was corrected and the suite rerun. |
| Workflow examples | Discovery through all eligible peaks, planner editing and removal, regional navigation, map selection, goals, recording, XP, completion reveal, Passport, journal, Guide, About and backup export. |
| Six main views | 84 render measurements across 320, 390, 768, 844, 880, 1024 and 1440 px in both themes. |
| Localization | 240 view combinations across English, Traditional Chinese, Indonesian, Filipino and Vietnamese at 320, 390, 844 and 1440 px in both themes. No horizontal overflow reported in the document or checked modules. This checks layout, not translation quality. |
| Additional controls | Checked sound control expansion, celebration preference persistence, calendar keyboard interaction and cancellation. |
| Backup compatibility | Restored test exports from v0.7.0 at all seven widths and v0.6.1 at 390 px. Verified saved test progress after reload. Storage key peakbound.tw.v1 and schema version 1 retained. |
| Catalog | All 207 serialized peak objects matched the earlier builds. This verifies preservation, not independent geographic accuracy. |

With the same four-plan test profile in both themes, Base camp page height fell from 4,406 to 3,981 px at 1440 px and from 6,549 to 6,153 px at 390 px. Actual heights vary with saved content and language.

## Coverage limits

Automated checks used offline Chromium with responsive viewports, mobile emulation and WebGL disabled. Physical iPhone and Android devices, Safari, Firefox, live map tiles, GPU terrain, external photography and external site availability remain unverified. Before public deployment, check those on the intended hosting origin with a backed-up profile.

## SHA-256 integrity

- Standalone v0.7.1 — fa768e0fadc555001f9733c3ae81a4df934c79f95f35f7f32c7659038b5a8847
- Unchanged v0.7.0 — 77e081b38b56632970a7fcf658710bda9426acae616037d94dec5a02d568f8cc
- Unchanged v0.6.1 — 68393022da3a7f7890e42a2ae9c447adfd26628bd57bff7b52b3ca466dee3085
