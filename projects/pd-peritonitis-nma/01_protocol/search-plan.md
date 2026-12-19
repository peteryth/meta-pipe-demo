# Search Plan

## Databases (D003)

| Database | Priority | Notes |
|---|---|---|
| PubMed/MEDLINE | Mandatory | |
| Scopus | Mandatory | API key needed |
| Cochrane CENTRAL | Recommended | Hand export, imported with the pipeline's CENTRAL importer |
| Embase | If access | Many older European trials |
| ClinicalTrials.gov, WHO ICTRP | Supplementary | Unpublished / ongoing trials |
| Cochrane 2014 review (PMID 24771351) | Reference check | Its included-trial list is screened in full |

## Round-01 status (2026-12-19)

Run: PubMed (1,730) + ClinicalTrials.gov (11) = 1,741 unique records. Scopus pending an API key (D008). The final PubMed string is in `02_search/round-01/queries.txt` (more sensitive than the draft below: Cochrane-style RCT filter, more drug names).

## PubMed draft string

```
("Peritonitis"[MeSH] OR peritonitis[tiab])
AND ("Peritoneal Dialysis"[MeSH] OR "peritoneal dialysis"[tiab] OR CAPD[tiab] OR APD[tiab] OR "PD-associated"[tiab] OR "PD-related"[tiab])
AND ("Anti-Bacterial Agents"[MeSH] OR antibiotic*[tiab] OR antimicrobial*[tiab] OR intraperitoneal[tiab]
     OR vancomycin[tiab] OR teicoplanin[tiab] OR cefazolin[tiab] OR cephalothin[tiab] OR ceftazidime[tiab] OR cefepime[tiab]
     OR cephalosporin*[tiab] OR aminoglycoside*[tiab] OR gentamicin[tiab] OR tobramycin[tiab] OR netilmicin[tiab] OR amikacin[tiab]
     OR imipenem[tiab] OR meropenem[tiab] OR ciprofloxacin[tiab] OR ofloxacin[tiab])
AND (randomized controlled trial[pt] OR controlled clinical trial[pt] OR randomi*[tiab] OR randomly[tiab] OR trial[ti])
NOT (animals[mh] NOT humans[mh])
```

Rough yield check (2026-12-19): about 69 PubMed records tagged RCT.

## Filters
- **Date**: none (inception to search date)
- **Language**: none
- **Study type**: RCT filter (Cochrane highly sensitive strategy)

## Rounds
- Round 01: all databases
- Round 02: reference lists of included trials, the Cochrane 2014 review and ISPD 2022 guideline
- Round 03: forward citation tracking of included trials

## Expected yield
- 500-1,200 records after deduplication; 30-50 eligible RCTs (the Cochrane 2014 review included 36 trials on treatment, not all empirical-regimen comparisons).
