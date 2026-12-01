# CLAIMS: assembly-pcr

| # | Claim | Status | Where |
|---|---|---|---|
| C1 | A sequence that does not exist can be broken into primer-sized overlapping fragments that are synthesised. PCR on a mixture of all of them extends each fragment off its neighbours, and end primers then amplify only the correctly assembled piece. | KYLE (L24 s15) | whole demo |
| C2 | The oligos alternate between the top and bottom strands, and neighbours overlap (typically about 15-25 nt). In cycle 1 only every other junction is productive: where a top oligo's 3' end meets the next bottom oligo's 3' end, both are extended across the partner. At the alternate junctions two 5' ends meet and nothing is extended; those junctions become productive in later cycles, once extended products carry 3' ends into them. (Corrected 2026-11-30 after a drone caught the geometry.) No ligase is used. (Stemmer et al. 1995, Gene 164:49, "single-step assembly of a gene ... from large numbers of oligodeoxyribonucleotides".) | TEXTBOOK | strands |
| C3 | DNA polymerase adds nucleotides only to a 3' end. Strands are antiparallel. | TEXTBOOK | arrows, extension |
| C4 | In the ideal case each cycle joins neighbouring pieces, so the longest product roughly doubles in span per cycle. Full length takes about ceil(log2 n) cycles for n oligos. In practice many partial products remain. | STYLISED (ideal pairing) | cycle counter, histogram |
| C5 | End (outer) primers bind only the two ends, so only full-length assemblies are amplified exponentially. On a gel the smear of partial products becomes one band of the full length. | TEXTBOOK | gel |
| C6 | Polio: about 7.5 kb, about 150 primers up to 70 nt, oligos at about 20 cents a base, about $2000 in total. SARS-CoV-1 (about 30 kb) costs about $9,000 and smallpox (about 200 kb) about $55,000. | KYLE (L24 s16) | cost panel |
| C7 | Oligo count = genome length / (oligo length - overlap). At 70 nt with 20 nt overlaps this is 7500 / 50 = 150, matching Kyle's figure. | DERIVED | `oligoCount()` |
| C8 | The ability to make pathogen DNA from data is why gene synthesis orders are screened, for example against a blacklist (BLiSS). | KYLE (L24 s20) | one line |
| C9 | A whole synthetic bacterial chromosome has been built from oligos. The final steps used methods beyond PCR (Gibson et al. 2010, Science 329:52). | KYLE (L24 s17); TEXTBOOK (methods) | optional line |
| C10 | With strictly alternating oligos the count must be even: with an odd count the last oligo is on the same strand as the first, so no strand can be copied past it and full length never forms. Hence the demo's dial steps 4, 6, 8, 10, 12. | DERIVED (from C2, C3; DEMOTEST `simulate(5,20)`) | oligo dial |

## Science check (pick intern, 2026-11-30)

- C2, C3 and the C2 correction are drawn and tested: DEMOTEST simulates every pairing (n 4-12, overlap 15-25 nt). Every extension starts at the strand's own paired 3' end and copies its template. Cycle 1 extends only at 3'-3' junctions. In cycle 2, extended 3' ends reach every 5'-5' junction.
- C4: full length first appears at ceil(log2 n) in that simulation too, not only in the ideal tree (8 oligos give 3 cycles, 12 give 4). The picture's one-join-per-piece is labelled STYLISED on screen, and so is the full-length share on the gel.
- C6/C7 re-derived: 7,500/50 = 150 oligos, x 70 nt x $0.20 = $2,100 (slide about $2,000). 30,000/50 = 600, $8,400 (slide about $9,000). 200,000/50 = 4,000, $56,000 (slide about $55,000). The panel shows both the computed figure and the slide's.
- C5: shown as primers binding only the two ends of the full-length duplex, each extended from its 3' end. The full-length share (stylised) rises every primer cycle; the partial bands fade.
- C8: one line in the cost panel. C9: not shown.
