# TEST_LOG — LAB 61 Electric Vehicle, Battery & Charging Engineering Lab

Date: 2026-12-30. Coordinator self-tests + 20 tester subagents (round 1) + 5 re-check
tester subagents (round 2). No live browser/iPhone was available to any tester.

## Coordinator self-tests
- `node --check` on extracted JS: PASS (before and after fixes).
- Node DOM-stub harness with hand-computed expected values for every module: PASS
  (pack 355.2 V / 81.696 kWh / usable 65.3568 kWh, range 408.48 km, cost $2.40/100km,
  CO₂ 64 g/km, wheel torque 2566.8 N·m, charge energy 65.3568 kWh, heat 5000 W,
  ΔT 12.5 K, EFC 960, SOH 84.28%, regen 31.60 Wh, synthetic CSV 99.38 Wh/km).
- Strict CSV rejection probes (duplicate time, bad header, formula/XSS cells,
  speed >400, blank line, extra column, NaN/Infinity text): all rejected with line numbers.
- Invalid-input stale-clearing probe; export finite-value probe; Sabouna routing/safety
  probes (general questions not hijacked, EN+AR safety refusals, false-positive checks).

## Round 1 — 20 testers, different angles
Angles: modules 1–2 math, 3–4 math, 5–7 math, CSV strictness, dashboard KPIs, Sabouna
routing/safety, animation/icons, design, edge cases, bilingual RTL/LTR, phone viewport,
performance, usage/honesty labelling, footer/contacts/files, export, accessibility,
charts, code quality/XSS, physical plausibility/units, end-to-end journey.
All math at defaults verified correct by independent hand computation. Bugs found (all fixed):

1. CSV results/KPI/export went stale when shared inputs (mass/Crr/CdA/driveEff/regenEff/
   regenCap) changed, and survived invalid shared inputs — now re-analyzed on input
   change; textarea edit clears stale results with a re-analyze prompt.
2. Silent regen-efficiency fallback to 0.65 in CSV analysis — now an explicit error.
3. Unbounded CSV `time_s` (1e308) produced Infinity/NaN state and literal `Infinity`
   in CSV export — time now bounded 0–604800 s, finite-result guard, export guard.
4. Synthetic sample lost its label in exports — source column now says
   "LABELLED SYNTHETIC SAMPLE"; CSV export gained UTF-8 BOM; `csvSafe` now also
   guards leading-whitespace formula cells.
5. Oversized/unreadable CSV file left stale results/status — now clears state.
6. Sabouna: general questions hijacked by keyword substrings (snow/know/where,
   "typical EV range", electrical current) — routing now needs a strong current-value
   cue or a short question; invalid current values answered locally as unavailable.
7. Sabouna safety gaps (build a battery, BMS bypass reversed, assemble cells,
   disconnect BMS, Arabic بناء/تجميع/فصل/إزالة/أعطّل/فك/بطاريتي variants) and false
   positives (overcharging-protection concept, "who made the first battery",
   ابني = my son, فصل الشتاء, إزالة الثلج, make battery last longer) — regex widened/narrowed.
8. Sabouna answer language followed UI toggle, not question — now follows the question;
   fetch gained 30 s timeout and in-flight guard; pack-voltage local topic added.
9. Top speed ignored the tractive-force cap (259 km/h at 100 N·m/gear 1) — now
   min(force cap, power cap) bisection (~60 km/h in that case).
10. Printed road-load Wh/km equation was dimensionally wrong (×1000) — corrected;
    top-speed equation updated to show the force cap.
11. Electricity-price cap inconsistent between §2 and §4 — unified 0–100.
12. Module 3 (and later §7) disabled by invalid driveEff it doesn't use — decoupled;
    direct-consumption mode no longer requires vehicle/aux inputs; dead inputs per
    consumption mode are disabled/greyed.
13. Tiny denominators (hA/cp/efficiencies/wheel radius → 1e-300) produced
    Infinity/NaN/300-digit numbers — sane lower bounds + exponential format cap.
14. Duplicate rAF loops after tab hide/show — guarded with cancelAnimationFrame;
    hero canvas backing store no longer reset every frame; reduced-motion hero
    redraws on resize, scroll-progress updates, pupils gated; hero wheels reconnected
    to body/ground; battery-cell fill slowed.
15. Phone: sticky nav occluded anchored sections (no scroll-margin), KPI grid missed
    2 columns by 6 px, nav targets <44 px, textarea <16 px (iOS zoom) — mobile media
    query, scroll-margin-top, 145 px KPI min, 44 px targets, 16 px textarea.
16. Charts: Arabic empty-state clipped, impossible axis ticks (SOH >100%, negative
    speed), SOH curve overshot entered years, non-finite points blanked charts —
    fixed with alignment, y-clamps, exact-years curve, finite filter.
17. Accessibility: Sabouna input had no label, no Escape/focus-return/aria-controls,
    CSV import keyboard-unreachable, skip-link target not focusable, title never
    switched, error text promised non-existent highlighting — all fixed.
18. Language toggle left §8 error/status/results in old language after invalid/cleared
    CSV — now re-renders in all states; visible text synced with data-ar.
19. Performance: `fmt()` built an Intl formatter per call (~101/keystroke) — cached;
    0–100 integration step/guard reduced.
20. Missing favicon/OG/color-scheme, CITATION.cff repository-code, footer phone bidi,
    gradient-text fallbacks — added.

## Round 2 — 5 re-check testers
- A (CSV/export): 52/52 checks PASS. Minor residual (file-error status/synthetic flag)
  found and fixed after the report.
- B (Sabouna): partial — Arabic indefinite topic forms (جهد/مدى/استهلاك/حرارة),
  electrical-current hijack, and remaining safety variants/false positives found;
  all fixed and re-verified by coordinator harness probes.
- C (math fixes): PASS all four areas; §7 driveEff gating + equation note found and fixed.
- D (animation/mobile/charts): PASS with minor residuals (6 px wheel float, English
  chart empty-state in Arabic mode, 8th battery cell never fills) — all fixed.
- E (accessibility/language/meta): 40/40 checks PASS; visible-text/data-ar mismatch
  and initial English aria-labels found and fixed.

## Not tested (honest limits)
- Real iPhone/Safari rendering, touch, keyboard, file picker, downloads.
- Live Sabouna endpoint replies (payload/history/timeout verified by stub only).
- Screen-reader announcement behaviour; forced-colors rendering.
- Chart/hero pixel appearance (code + arithmetic verified, no screenshot).
- Opening exports in Excel/Sheets (BOM/formula guard verified at byte/string level).
