# SOURCES: qpcr-trisomy

- Kyle's BMSC 240 L24 slide 14 (qPCR: fluorescence read every cycle with SYBR Green or a probe; quantified against a known control), and the request of 2026-11-30 (`docs/requests/2026-11-30-qpcr-trisomy.md`).
- Livak KJ, Schmittgen TD (2001). Analysis of relative gene expression data using real-time quantitative PCR and the 2^(-ΔΔCT) method. Methods 25:402-408. (ΔCt, ratio (1+E)^(-ΔCt).)
- Mann K, Ogilvie CM (2012). QF-PCR: application, overview and review of the literature. Prenat Diagn 32:309-314. (QF-PCR as the rapid aneuploidy test, STR peak ratios.)
- Chiu RWK et al. (2008). Noninvasive prenatal diagnosis of fetal chromosomal aneuploidy by massively parallel genomic sequencing of DNA in maternal plasma. PNAS 105:20458-20463. Also Fan HC et al. (2008) PNAS 105:16266-16271, and Lo YMD et al. (1997) Lancet 350:485-487 (fetal DNA in maternal plasma). (Fetal fraction, 1 + f/2, sequencing counts.)
- Statistics: SE of a difference of two means, σ√(2/n); wells needed n = 2(3σ/d)² (derived, CLAIMS C9).
- Model, parameters and self-test: index.html (`dCtFor()`, `ratioFromDCt()`, `plasmaExcess()`, `seDCt()`, `wellsNeeded()`, `verdictFor()`, `window.DEMOTEST`). No external text copied.

## Parts
- Built on Haiku take 2 (`takes/2.html`), with grafts from take 3 (`takes/3.html`): copies-per-cell pills, expected-value rows. See PICK.md.
- Forever AI Components, rewritten (not pasted): `inputs-switches/64-slide-segments.html` (segmented sample switch, arrow-key radio group); `charts-flow/15-crate-weekly-sales-chart.html` (crosshair readout on the curves).
- Licence: MIT, Copyright (c) 2026 Mr.I, text in `lib/licences/forever-ai-components-MIT.txt`; the notice comment is in the page head.
