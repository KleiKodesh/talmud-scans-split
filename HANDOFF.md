# Handoff: text-layer alignment on the scan (חולין דף ב.)

Goal: make the app's red text layer (stages 6+7) sit on the scan's ink, allowing slight font differences.

## Tools built (uncommitted, in daf-stages-app/diagnostics/)
- overlay-text-in-app.mjs: runs its own vite on port 5273, renders the daf, tints the text layer red, writes <out>.html plus -scan.png and -text.png (same clip).
  Run: PLAYWRIGHT_CHANNEL=chrome node diagnostics/overlay-text-in-app.mjs חולין 1 out.html
- reports/6-grid-baselines.mjs: `npm run diagnose -- חולין 1 --baselines [--lines]` gives per-line cell bottom minus ink baseline, plus a least-squares pitch.
- overlay-text-on-scan.mjs: obsolete SVG attempt, safe to delete.

## Measured before any change
- Commentary: text 1.5-2pt above the ink, constant. Grid pitch right (10.2).
- Gemara: offset slides +4pt to -2.5pt down the column. Cause: cells are an even division of an ink-trimmed band, so about 6pt short over 18 lines.

## Experiments in the working tree
1. respace-lines-to-one-height.ts: standalone slices use a least-squares ladder (lineThrough). Verified: gemara gap now a steady 2.5pt per line. Open: last cell of each column still short (step 8.6 vs 11.6).
2. TextLine.vue glyph shift 0.17*fontHeight: overshot (2pt high became 3-4pt low). REVERTED.

## Next
- Fix the last-cell fault, then tune the baseline offset (~2.5pt cell bottom to ink baseline) from measured numbers.
- Re-run the overlay, cross-correlate -scan.png against -text.png per band.
- Update 5-grid README when the stage-5 change settles.

## Constraints
- Scans are not committed; single-page PDFs are in C:\Users\Public\Documents\scans-split\<tractate>\NNNN.pdf (page numbers as the app counts, page 1 = דף ב.). A cloud session needs them uploaded.
- Never branch, never stash, one command per call, verify every claim by measurement.
