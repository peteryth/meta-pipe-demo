date: 2026-12-19T07:21:23.921796Z
query: ("Peritonitis"[MeSH] OR peritonitis[tiab]) AND ("Peritoneal Dialysis"[MeSH] OR "peritoneal dialysis"[tiab] OR "peritoneal dialysate"[tiab] OR CAPD[tiab] OR CCPD[tiab] OR APD[tiab] OR "PD-associated"[tiab] OR "PD-related"[tiab]) AND ("Anti-Bacterial Agents"[MeSH] OR "Anti-Bacterial Agents"[Pharmacological Action] OR antibiotic*[tiab] OR antimicrobial*[tiab] OR antibacterial*[tiab] OR intraperitoneal[tiab] OR vancomycin[tiab] OR teicoplanin[tiab] OR glycopeptide*[tiab] OR cefazolin[tiab] OR cephazolin[tiab] OR cephalothin[tiab] OR cefalotin[tiab] OR cephradine[tiab] OR cefuroxime[tiab] OR ceftazidime[tiab] OR ceftriaxone[tiab] OR cefotaxime[tiab] OR cefepime[tiab] OR cephalosporin*[tiab] OR aminoglycoside*[tiab] OR gentamicin[tiab] OR tobramycin[tiab] OR netilmicin[tiab] OR amikacin[tiab] OR imipenem[tiab] OR meropenem[tiab] OR carbapenem*[tiab] OR piperacillin[tiab] OR aztreonam[tiab] OR ciprofloxacin[tiab] OR ofloxacin[tiab] OR levofloxacin[tiab] OR quinolone*[tiab] OR fluoroquinolone*[tiab] OR clindamycin[tiab] OR rifampicin[tiab] OR rifampin[tiab] OR daptomycin[tiab] OR linezolid[tiab] OR "drug therapy"[sh]) AND (randomized controlled trial[pt] OR controlled clinical trial[pt] OR randomized[tiab] OR randomised[tiab] OR placebo[tiab] OR randomly[tiab] OR trial[tiab] OR groups[tiab] OR "drug therapy"[sh]) NOT (animals[mh] NOT humans[mh])
count: 1730
retrieved: 1730
total_available: 1730
esearch_count: 1730
unretrievable_ids: 
complete: true
mindate: 
maxdate: 
datetype: pdat
batch_size: 200

## Round-01 notes (2026-12-19)
- Sources run: PubMed (no API key, lower NCBI rate limit; 1,730 records, complete) and ClinicalTrials.gov API v2 (randomised, 11 records).
- Scopus NOT run: no API key available (user decision). Scopus query kept in queries.txt for a later round. Stage 02 gate A02.1 fails until then.
- Search run BEFORE PROSPERO registration (user decision); disclose as a protocol deviation.
- Sensitivity check: of 284 PubMed records tagged RCT/CCT for PD peritonitis without an antibiotic block, 151 were not retrieved; all 151 were non-antibiotic trials (catheters, PD fluids, connectors, training). No antibiotic treatment trial was missed.
- Abstract enrichment: 1,409/1,741 (80.9%) have abstracts; 332 unavailable (121 published before 1995). These screen as unclear → full text, never excluded on title alone.
- Contact email sent to NCBI was a generic tool address, not a personal one.
