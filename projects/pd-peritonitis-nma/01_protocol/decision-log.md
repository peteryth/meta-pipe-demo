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

### D003: Databases — PubMed, Scopus, CENTRAL (+ Embase if access) (confirmed by user 2026-12-19)

### D004: Population — all ages, paediatric trials in sensitivity analysis (confirmed by user 2026-12-19)

### D005: No date or language limits (confirmed by user 2026-12-19)

### D006: Primary outcome complete cure (ISPD 2022); reference node first-gen cephalosporin + aminoglycoside (provisional, set at node definition)

### D007: Dose/schedule/duration-only comparisons excluded from the main network; summarised separately if >=3 trials

### D008: Round-01 search — PubMed + ClinicalTrials.gov only (2026-12-19, user decision)
- No Scopus API key yet. The pipeline minimum (PubMed + Scopus) is not met; Scopus to be added as a later round before screening is finalised, or the omission disclosed as a limitation.

### D009: Search run before PROSPERO registration (2026-12-19, user decision)
- Deviation from strict mode. Register as soon as possible, state the search date honestly in PROSPERO field 5 (searches started), and disclose in Methods.

### D010: Title/abstract screening by two AI reviewers (2026-12-19)
- Reviewer 1 Claude Haiku, Reviewer 2 Claude Sonnet, isolated CLI calls; third-reviewer adjudication in session. kappa 0.595 (< 0.60 gate); advance-vs-exclude kappa 0.625. Resolution of the gate failure pending user decision.
- Dose/schedule/duration trials advanced as `maybe` so D007's separate sub-analysis can use them.

## Assumptions
1. Outcome definitions in older trials can be mapped to ISPD 2022 terms; unmappable ones flagged.
2. Episode-randomised data are analysed per episode.
3. IV/oral comparator arms kept as separate nodes rather than lumped with IP.

## Unresolved
1. Node definition (drug-level vs class-level lumping) — decide after screening with the NMA node-definition guide.
2. PROSPERO registration before the search (strict mode).
3. CRD420261566505 scope.
