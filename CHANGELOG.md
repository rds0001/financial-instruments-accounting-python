# Changes

## 1.0.2 — 2026-12-21

Update PyYAML from 6.0.4 to 6.0.5 to fix YAML merge key regressions and limit
base-60 integer parsing (CVE-2026-142207).
Accounting calculations, public APIs and bundled reference data are unchanged.

## 1.0.1 — 2026-11-30

Update PyYAML from 6.0.3 to 6.0.4, including its fix for excessive CPU and
memory use when processing specially crafted YAML merge keys.
Accounting calculations, public APIs and bundled reference data are unchanged.

## 1.0.0 — 2026-09-21

Standalone Apache-2.0 financial-instruments-accounting Python library with granular
formulas, domain decisions, typed result/access APIs, packaged reference data and CLI.
Corrects POCI rate/change handling, cure-zero/rebuttal edge cases, hedge lower-of,
selected journal signs, FX interest basis and allowance reconciliation defects in
the ancestor reference engine. See docs/corrections.rst and the parity evidence.
Initial public Python release. R implementation and cross-language parity remain
separate future work.
