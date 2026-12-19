# Decision Log

**Project**: pd-peritonitis-nma
**Created**: 2026-12-19

## Decisions

### D000: Competitor scan — PENDING_REVIEW (2026-12-19)
- PROSPERO, INPLASY and OSF (2024-) plus PubMed SR/MA (last 3 years): no overlapping review. Report: `competitor-scan/report.md`.
- CRD42024529667 (vancomycin serum level and outcomes): adjudicated **different**.
- CRD420261566505 (cephalosporins for "bacterial peritonitis", ongoing 2026): title only; unclear whether PD or SBP. **User to open and confirm.**
- Older reviews: Cochrane 2014 (PMID 24771351, pairwise), proportional MA 2014 (PMID 25135487). No NMA found → novelty likely.
- Manual gates (connected_rct_network, transitivity, substantive_novelty) open until screening.

### D001: Analysis type — NMA candidate (2026-12-19)
- Many regimens, head-to-head trials, no universal comparator. Confirm at Stage 03b.

### D002: Study design — RCTs only (2026-12-19, user decision)

### D003: Databases — PubMed, Scopus, CENTRAL (+ Embase if access) (assumed default, awaiting user confirmation)

### D004: Population — all ages, paediatric trials in sensitivity analysis (assumed default, awaiting user confirmation)

### D005: No date or language limits (assumed default, awaiting user confirmation)

### D006: Primary outcome complete cure (ISPD 2022); reference node first-gen cephalosporin + aminoglycoside (provisional, set at node definition)

### D007: Dose/schedule/duration-only comparisons excluded from the main network; summarised separately if >=3 trials

## Assumptions
1. Outcome definitions in older trials can be mapped to ISPD 2022 terms; unmappable ones flagged.
2. Episode-randomised data are analysed per episode.
3. IV/oral comparator arms kept as separate nodes rather than lumped with IP.

## Unresolved
1. Node definition (drug-level vs class-level lumping) — decide after screening with the NMA node-definition guide.
2. PROSPERO registration before the search (strict mode).
3. CRD420261566505 scope.
