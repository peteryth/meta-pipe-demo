# PROSPERO Registration Draft — pd-peritonitis-nma

Drafted 2026-12-19 from `pico.yaml`, `eligibility.md`, `outcomes.md`, `search-plan.md` and `decision-log.md`.
Paste each section into the matching PROSPERO field. Items marked **[YOU]** need your details; items marked
**[CONFIRM]** follow defaults that still await your confirmation (decision log D003–D005).
Register **before** running the formal search (strict mode).

---

## 1. Review title

Empirical intraperitoneal antibiotic regimens for peritoneal dialysis-associated peritonitis: a systematic review and network meta-analysis of randomised controlled trials

## 2. Original language title

Same as above (English).

## 3. Anticipated or actual start date

2027-01-04 **[CONFIRM]**

## 4. Anticipated completion date

2027-09-30 **[CONFIRM]**

## 5. Stage of review at time of registration

| Stage | Started | Completed |
|---|---|---|
| Preliminary searches | Yes | No |
| Piloting of the study selection process | No | No |
| Formal screening of search results against eligibility criteria | No | No |
| Data extraction | No | No |
| Risk of bias (quality) assessment | No | No |
| Data analysis | No | No |

(Preliminary searches = scoping searches of PubMed and the PROSPERO/INPLASY/OSF registries on 2026-12-19.)

## 6–9. Named contact, email, address, affiliation

**[YOU]** Name, email, postal address and institution of the corresponding reviewer.

## 10. Review team members and their affiliations

**[YOU]** At least two reviewers (independent dual screening, extraction and risk-of-bias assessment), plus a third reviewer for disagreements.

## 11. Funding sources/sponsors

**[YOU]** e.g. "None."

## 12. Conflicts of interest

**[YOU]** e.g. "None known."

## 13. Collaborators

**[YOU]** Optional.

## 14. Review question

In patients receiving peritoneal dialysis who develop bacterial peritonitis, what are the comparative efficacy and safety of empirical antibiotic regimens given intraperitoneally (alone or in combination), compared with each other and with other empirical regimens, for complete cure, primary response, treatment failure, relapse, catheter removal, transfer to haemodialysis, death and adverse events?

## 15. Searches

We will search MEDLINE (via PubMed), Scopus and the Cochrane Central Register of Controlled Trials (CENTRAL), and Embase if institutional access is available **[CONFIRM]**, from inception to the search date, without language restrictions **[CONFIRM]**. The search combines terms for peritonitis, peritoneal dialysis, antibiotics (class names and individual agents) and a sensitive RCT filter. We will also search ClinicalTrials.gov and the WHO ICTRP for unpublished and ongoing trials, screen the reference lists of included trials, the 2014 Cochrane review of treatment for PD-associated peritonitis and the ISPD 2022 peritonitis guideline, and run forward citation tracking of included trials. The searches will be re-run before the final analysis.

## 16. URL to search strategy

Upload the PubMed strategy from `search-plan.md` as a PDF (draft below), or "Not yet available".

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

## 17. Condition or domain being studied

Peritoneal dialysis-associated peritonitis: infection of the peritoneal cavity in patients on peritoneal dialysis, the leading cause of PD technique failure and a significant cause of hospitalisation and death. Empirical therapy must start before culture results and cover both Gram-positive and Gram-negative organisms. The ISPD 2022 guideline recommends intraperitoneal vancomycin or a first-generation cephalosporin plus a third-generation cephalosporin or an aminoglycoside, but the comparative evidence comes from small head-to-head trials and has not been synthesised in a network meta-analysis.

## 18. Participants/population

Inclusion: patients of any age **[CONFIRM]** on chronic peritoneal dialysis (CAPD or APD) with an episode of bacterial PD-associated peritonitis (ISPD definition, or the trial's own definition where it is close to ISPD).
Exclusion: fungal, tuberculous or mycobacterial peritonitis; spontaneous bacterial peritonitis outside PD; trials restricted to a single organism or to culture-directed therapy.

## 19. Intervention(s), exposure(s)

Empirical antibiotic regimens given intraperitoneally, as monotherapy or combination therapy, e.g. a glycopeptide (vancomycin, teicoplanin) or first-generation cephalosporin (cefazolin, cephalothin) for Gram-positive cover combined with ceftazidime, cefepime, an aminoglycoside (gentamicin, tobramycin, netilmicin, amikacin) or a carbapenem for Gram-negative cover; or IP monotherapy (e.g. cefepime, imipenem, a glycopeptide). Network nodes will be defined at drug-combination level, with lumping into classes considered only where clinically justified and decided before analysis.

## 20. Comparator(s)/control

Any other empirical antibiotic regimen given IP, intravenously or orally. Non-IP regimens form separate nodes. The provisional reference treatment is a first-generation cephalosporin plus an aminoglycoside, to be confirmed when nodes are defined.

## 21. Types of study to be included

Randomised controlled trials (parallel group, randomised by patient or by peritonitis episode) comparing two or more empirical antibiotic regimens, at least one given intraperitoneally.
Excluded: quasi-randomised and non-randomised studies; prophylaxis trials; trials comparing adjuncts only (e.g. urokinase, lavage) with identical antibiotics in all arms; trials comparing only dose, schedule or duration of the same regimen (summarised separately if three or more exist).

## 22. Main outcome(s)

Complete cure: resolution of peritonitis with the randomised regimen, without relapse or recurrence, catheter removal or death within 4 weeks of completing therapy (ISPD 2022).
Timing and effect measures: assessed once per episode at the end of the episode (therapy plus the 4-week relapse window); risk ratio with 95% credible interval, also expressed as absolute difference per 1,000.

## 23. Additional outcome(s)

- Primary response (effluent leucocyte count <100/µL by day 10)
- Treatment failure (refractory peritonitis or regimen change for lack of response)
- Relapse
- Catheter removal
- Permanent transfer to haemodialysis
- Death (peritonitis-related; all-cause if not separated)
- Adverse events: ototoxicity, nephrotoxicity or loss of residual kidney function, any drug-related adverse event

Effect measure: risk ratio.

## 24. Data extraction (selection and coding)

Two reviewers will independently screen titles and abstracts, then full texts, against the eligibility criteria; disagreements are resolved by discussion or a third reviewer, and agreement is reported as Cohen's kappa. Large-language-model assistance may be used as an additional screener and extractor; every AI decision will be checked by a human reviewer, and AI use will be disclosed (RAISE). Two reviewers will independently extract, using a piloted form: trial characteristics (year, country, design, unit of randomisation), population (age, CAPD/APD, residual kidney function, organism mix, culture-negative proportion), regimens (drugs, route, dose, continuous vs intermittent dosing, duration), outcome definitions and event counts. Authors will be contacted for missing data.

## 25. Risk of bias (quality) assessment

Two reviewers will independently assess each trial with the Cochrane RoB 2 tool for each main outcome. Risk of bias due to missing evidence will be assessed with ROB-MEN.

## 26. Strategy for data synthesis

We will first do pairwise random-effects meta-analyses for every direct comparison. If the network is connected and transitivity is plausible (assessed by comparing the distribution of the pre-specified effect modifiers across comparisons), we will fit a Bayesian random-effects network meta-analysis (R, gemtc) with a binomial likelihood and logit link, and run a frequentist NMA (netmeta) as a sensitivity analysis. Results will be reported as RRs with 95% credible intervals versus the reference regimen and in a league table. Heterogeneity will be assessed with τ² and inconsistency with node-splitting and design-by-treatment interaction models. Conclusions will follow the GRADE minimally contextualised framework rather than rankings alone (SUCRA reported as supportive). If the network is disconnected or transitivity implausible, we will report pairwise meta-analyses and a narrative synthesis instead. Zero-event arms will be handled within the binomial model; double-zero trials are retained.

## 27. Analysis of subgroups or subsets

Pre-specified effect modifiers, explored with network meta-regression or subgroup analysis if data allow: trial era (before vs after 2000), CAPD vs APD, paediatric vs adult trials, continuous vs intermittent IP dosing, proportion of Gram-negative and culture-negative episodes, MRSA prevalence.
Sensitivity analyses: excluding trials at high risk of bias; excluding paediatric-only trials; excluding trials whose outcome definitions could not be mapped to ISPD terms; excluding episode-randomised trials with multiple episodes per patient.

## 28. Type and method of review

Systematic review; network meta-analysis; intervention review. Health area: renal and urogenital; infections and infestations.

## 29. Language

English.

## 30. Country

**[YOU]**

## 31. Other registration details

None.

## 32. GRADE assessment

Certainty of evidence for each comparison and outcome will be rated with CINeMA (within-study bias, reporting bias, indirectness, imprecision, heterogeneity, incoherence).

---

### Notes for submission
- Dual review is required in strict mode: list at least two reviewers in field 10.
- Once registered, put the CRD number in `pico.yaml` → `registration.id` and `registration.date`, and set `status: registered`.
