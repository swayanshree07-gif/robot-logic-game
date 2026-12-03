# Test results

**Date:** 2026-12-03 · **Result:** all suites and checks pass (306/306 unit tests, 40/40 levels proved solvable).

## Environment

| | |
|---|---|
| OS | Ubuntu 24.04.5 LTS, Linux 7.0.0-42-generic |
| CPU | 13th Gen Intel Core i5-13450HX |
| RAM | 15 GiB |
| GPU | NVIDIA GeForce RTX 5050 Laptop GPU, driver 595.99.02 (not used — no GPU workloads) |
| Node.js | v18.19.1 |
| Python | 3.12.3 |

## Summary

| Suite / check | Command | Passed | Failed | Skipped | Duration | Status |
|---|---|---|---|---|---|---|
| Unit + level tests | `node --test test/` | 306 | 0 | 0 | 10.4 s | ✅ |
| Static browser check | `node scripts/check-static.mjs` | 41 modules | 0 | 0 | 2.4 s | ✅ |
| Docs check | `node scripts/check-docs.mjs` | 6 docs | 0 | 0 | 0.1 s | ✅ |
| Solvability proof | `node scripts/verify-levels.mjs` | 40 levels / 92 floors | 0 | 0 | 112.3 s | ✅ |
| Level report (par vs optimum) | `node scripts/level-report.mjs` | 40 levels | 0 | 0 | 0.4 s | ✅ |
| Scripted demo | `node scripts/demo.mjs` | all steps | 0 | 0 | 4.0 s | ✅ |

Not run: `scripts/screenshots.sh` and `tools/capture-media.sh` — these produce screenshots/media, not pass/fail checks (they need Firefox).

Raw output: [docs/test-results/](test-results/).

## Key metrics

- **Solver proof:** 92 test floors across 40 levels; 88 proved by the solver's optimum, 4 by the shipped solution (search cap reached); 0 failures; 112.2 s total.
- **Par:** every level's par is at or above the solver optimum (see [par-table.md](par-table.md)).

![Par vs optimum per level](media/par-chart.png)

## Fixed

Nothing — no failures were found, so no code was changed.

## Still failing / skipped

None.
