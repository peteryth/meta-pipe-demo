# Dual-Review Agreement

Records analyzed: 1741
Percent agreement: 0.937
Cohen's kappa: 0.595

## Confusion Matrix

| Reviewer A \ Reviewer B | exclude | include | maybe |
| --- | --- | --- | --- |
| exclude | 1545 | 0 | 0 |
| include | 3 | 6 | 3 |
| maybe | 98 | 6 | 80 |

## Notes (2026-12-19)

- Reviewer 1: Claude Haiku; Reviewer 2: Claude Sonnet. Both via the claude CLI in an isolated single-shot mode (no tools, no project settings), screening against `01_protocol/eligibility.md`. Independent passes.
- Three-category kappa 0.595 is **below the 0.60 gate**. Secondary advance (include+maybe) vs exclude kappa: 0.625 (Reviewer 1 advanced 196, Reviewer 2 advanced 95).
- Most disagreements (98/110) are Reviewer 1 "maybe" vs Reviewer 2 "exclude", mainly title-only editorials, reviews and case reports from before 2000.
- 110 disagreements adjudicated by a third reviewer (Claude, in session); reasons in `Final_Reason`. Final: 16 include, 88 maybe, 1,637 exclude.
- AI decisions still need human verification before submission (RAISE disclosure).
