# IMPACTO evaluation v1.1: template concepts

This document records the second evaluation of IMPACTO. The first evaluation (v1.0, `competency-questions.html`)
covered the 72 terms in `impacto.rdf` with 14 competency questions (CQ1-CQ14). Redoing the analysis against the
DPIA and FRIA templates produced 64 more terms, which are in `impacto-proposed-concepts.ttl` but not yet in
`impacto.rdf`. This evaluation adds two competency questions for those terms (CQ15, CQ16), extends the SHACL
shapes, the worked examples and the negative tests, runs everything again, and adds OOPS! and FOOPS!.

> **Update of 14 December 2026 (v1.1.1).** After the first v1.1 run, the index was updated and these fixes were applied.
> Sections 0 and 1 give the current results; sections 3 to 7 keep the 12 December record, and their numbers refer to the old files.
>
> 1. `impacto.rdf`, `impacto.ttl` and `impacto.jsonld` are now generated from `index.html` (term sections and the two template
>    tables) with `index_to_rdf.py`. They hold all **133 terms (130 concepts and 3 properties)**, so the published file and the
>    proposed file now agree: same terms, labels, definitions and parents (checked term by term, 0 differences).
> 2. `impacto:eu-aiact-PeriodOfUse` and `impacto:eu-aiact-FrequencyOfUse` were removed. FRIA item (b) reuses `dpv:hasDuration`
>    and `dpv:hasFrequency` (both in DPV 2.3, range `dpv:Duration` / `dpv:Frequency`). EX4 now records both; CQ11 and CQ16 list
>    the DPV properties instead of the two removed concepts.
> 3. Every term in `impacto-proposed-concepts.ttl` now has `skos:note "Proposed for: ..."`, taken from the index.
> 5. The external terms that OOPS! reported as untyped are now declared in the files: `dpv:hasContext a rdf:Property`
>    (in `impacto.rdf`/`.ttl`/`.jsonld` and `impacto-proposed-concepts.ttl`; the generator adds it for every external property an
>    IMPACTO property specialises) and `schema:WebPage a rdfs:Class`, `schema:name`, `schema:url a rdf:Property`
>    (in `impacto-proposed-concepts.ttl`). SPARQL and SHACL results are unchanged.
>    The proposed-concepts file also gets an `owl:Ontology` declaration. **OOPS! now reports no pitfalls** on `impacto.rdf`, on the
>    proposed file and on both merged (run from the official OOPS! Docker image, because the public service was down; see `results/oops/oops.md`).
> 4. The FRIA exemption is recorded as a status, not as context: `dpv:hasStatus impacto:eu-aiact-FRIARequired, impacto:eu-aiact-NotExempt`
>    (EX2, EX4, EX5) and `dpv:hasStatus impacto:eu-aiact-FRIAExempt, impacto:eu-aiact-Exempt` (EX3). `NotExempt` and `Exempt` are
>    narrower than `impacto:eu-aiact-FRIANecessityStatus`, so they fit `dpv:hasStatus`. `dpv:isNotApplicableFor` was considered and
>    not used: in DPV 2.3 its range is `dpv:Scope` and its subject is the thing that does not apply.

## 0. Current results (14 December 2026)

| Check | Data | Result |
|---|---|---|
| SPARQL, CQ1-CQ16 | `impacto.rdf` + `impacto-proposed-concepts.ttl` + `example.ttl` + DPV 2.3 | **16 of 16 answered**, no term NOT FOUND (CQ11 28 rows, CQ15 44, CQ16 43; records: CQ15 22, CQ16 35) |
| SPARQL, CQ1-CQ16, published file only | new `impacto.rdf` + `example.ttl` + DPV 2.3 | **16 of 16 answered** (before: CQ14, CQ15 and CQ16 failed) |
| SHACL Part A, published ontology | new `impacto.rdf` + DPV 2.3 | **Conforms, 0 violations**, 133 warnings (NFR3: the source is recorded as `skos:note "Source: ..."`, not `dct:source`) |
| SHACL Part A, ontology with proposed file | + `impacto-proposed-concepts.ttl` | **Conforms, 0 violations** (before: 64), 28 warnings (NFR3: the 28 v1.0 terms that have no `dct:source` in either file) |
| SHACL Part B, worked examples EX1-EX5 | ontology + `example.ttl` | **0 results on the records, as expected** |
| SHACL Part B, negative tests P1-P9 | ontology + `tests/example-invalid.ttl` | **28 violations and 8 warnings on the records, exactly as expected** (36 of 36 matched); 28 more warnings are the ontology NFR3 warnings above |
| OOPS! | `impacto.rdf`, `impacto-proposed-concepts.ttl`, both merged | **no pitfalls** (12 Dec: P34 and P35, both Important) |

This file lives in `evaluation/` of the IMPACTO repository. Paths such as `sparql/`, `scripts/` and `results/` are inside `evaluation/`; the ontology, `impacto-shapes.ttl`, `example.ttl` and `tests/` are at the repository root. Every result can be reproduced with `scripts/run_all.sh` (see [Reproducing the evaluation](#8-reproducing-the-evaluation)).

**Evaluation date:** 12 December 2026, rerun 14 December 2026 · **IMPACTO commit evaluated:** `0a58b5d` (`main`, 12 Dec 2026) · **DPV:** 2.3

## Contents

0. [Current results (14 December 2026)](#0-current-results-14-december-2026)
1. [Summary of results (12 December 2026)](#1-summary-of-results-12-december-2026-before-the-fixes)
2. [Method](#2-method)
3. [Step 1: identifying the new concepts](#3-step-1-identifying-the-new-concepts)
4. [Step 2: competency questions CQ15 and CQ16](#4-step-2-competency-questions-cq15-and-cq16)
5. [Step 3: SPARQL evaluation](#5-step-3-sparql-evaluation)
6. [Step 4: SHACL validation](#6-step-4-shacl-validation)
7. [Step 5: OOPS! and FOOPS!](#7-step-5-oops-and-foops)
8. [Reproducing the evaluation](#8-reproducing-the-evaluation)
9. [Issues found and recommended fixes](#9-issues-found-and-recommended-fixes)
10. [Files](#10-files)

---

## 1. Summary of results (12 December 2026, before the fixes)

| Check | Data | Result |
|---|---|---|
| SPARQL, CQ1-CQ14 (v1.0 questions, rerun) | `impacto.rdf` + `impacto-proposed-concepts.ttl` + `example.ttl` + DPV 2.3 | **14 of 14 answered** |
| SPARQL, CQ15-CQ16 (new questions), term queries | same | **2 of 2 answered**: all 85 listed terms found (44 + 41 rows) |
| SPARQL, CQ15-CQ16, record queries | same | **answered** from EX4 and EX5 (22 and 33 rows) |
| SPARQL, all questions, published file only | `impacto.rdf` + `example.ttl` + DPV 2.3 | **CQ14, CQ15, CQ16 fail**: the 64 new terms and `impacto:tech-usesDocumentation` are NOT FOUND |
| SHACL Part A, published ontology | `impacto.rdf` + DPV 2.3 | Conforms, **72 warnings** (no term has `dct:source`) |
| SHACL Part A, ontology with new terms | `impacto.rdf` + `impacto-proposed-concepts.ttl` + DPV 2.3 | Does not conform: **64 violations** (new terms lack the `Proposed for:` note), 29 warnings (no `dct:source`). All 64 parents exist in DPV 2.3. |
| SHACL Part B, worked examples EX1-EX5 | ontology + `example.ttl` | **0 results on the records, as expected** |
| SHACL Part B, negative tests P1-P9 | ontology + `tests/example-invalid.ttl` | **28 violations and 8 warnings on the records, exactly as expected** (v1.0: 13 + 1; new: 15 + 7) |
| OOPS! | merged ontology, RDF/XML | **2 pitfalls**, both *Important*, none *Critical*: P34 untyped class (`schema:WebPage`), P35 untyped property (`dpv:hasContext`) |
| FOOPS! | RDF file on GitHub | **0.50**; the ontology IRI `https://tyttikatariina.github.io/IMPACTO/` scores **0.04** because it returns 404 |

In short: the new concepts answer the new questions and are well placed under DPV, and the shapes catch every
broken record. What fails is publication, not modelling: the new terms are not yet in the published ontology files,
they lack the `Proposed for:` note the v1.0 shapes require, and neither the ontology IRI nor the `w3id.org/impacto` namespace
resolves. Section 9 lists every issue with a fix.

## 2. Method

The method is the same as v1.0, so the results are comparable:

* **Competency questions** are the functional requirements. Each new question comes from the DPIA or FRIA template and the article it implements.
* **SPARQL.** A *term query* lists the concepts and relations that answer a question and checks that each one is defined (has an English `skos:prefLabel`) in IMPACTO or DPV, with its parent, and which examples use it. A term with no label, or no row at all, is reported as NOT FOUND and the question fails. A *record query* answers the question for the worked examples. Queries run with Apache Jena ARQ 5.2.0, as in v1.0.
* **SHACL.** Part A checks the ontology (NFR1 interoperability, NFR3 usability). Part B checks that records written with IMPACTO hold what each question needs. The examples must give no Part B results, and the negative test file must give exactly the expected results. pySHACL 0.30 with no inference and advanced (SHACL-AF) mode on.
* **OOPS!** detects modelling pitfalls; **FOOPS!** tests FAIR publication. Both are run through their public web services (the 14 December OOPS! rerun used the official OOPS! Docker image, because the public service was down).

Data used:

| Data | Source |
|---|---|
| `impacto.rdf`, `impacto-proposed-concepts.ttl`, `DPIARequiredConditions.ttl` | github.com/tyttikatariina/IMPACTO, commit `0a58b5d` |
| DPV 2.3 modules `dpv`, `risk`, `tech`, `ai`, `eu-gdpr`, `eu-aiact`, `eu-rights` | `https://raw.githubusercontent.com/w3c/dpv/master/2.3/...` |
| `example.ttl`, `tests/example-invalid.ttl`, `impacto-shapes.ttl` | repository root (v1.0 files extended) |

> **Why both ontology files?** The new terms exist only in `impacto-proposed-concepts.ttl`. The evaluation therefore
> merges it with `impacto.rdf`. Each check was also run on `impacto.rdf` alone to show what the published file supports today.

## 3. Step 1: identifying the new concepts

`scripts/new_concepts_table.py` compares the subjects in the IMPACTO namespace in the two files:

| | Terms |
|---|---|
| `impacto.rdf` (published) | 72 |
| `impacto-proposed-concepts.ttl` | 135 (132 concepts, 3 properties) |
| in both | 71 |
| only in `impacto-proposed-concepts.ttl` | **64**: 63 new terms, plus `impacto:tech-usesDocumentation` |
| only in `impacto.rdf` | 1: `impacto:usesDocumentation` (the same property under its old name) |

By source: 31 come from the DPIA template, 32 from the FRIA template, and 1 from AI Act Art. 26(9).
By the DPV module they are proposed for (the prefix of each local name): 29 `dpv`, 15 `risk`, 14 `eu-aiact`, 3 `eu-gdpr`, 2 `eu-rights`, 1 `tech`.

Each parent term was checked against DPV 2.3: **all 64 parents exist** (SHACL shape `shapes:IMPACTOParentDefinedShape`, section 6).

The full list, with parent, template field, question and the example that uses each term, is in
[`results/new-concepts.md`](results/new-concepts.md).

## 4. Step 2: competency questions CQ15 and CQ16

Six narrower questions were drafted first; one question per template was chosen instead, so that each question maps to
one template. The rows of each query are grouped by the part of the template and the article they answer, so a failure can still be traced to an article.

| ID | Competency question | Law | Template | New terms | Concepts and relations checked |
|---|---|---|---|---|---|
| CQ15 | What information does a DPIA record, following the DPIA template? | GDPR Art. 35(1), 35(7)(a)-(d), 35(8) | DPIA template | 31 + 1 shared | **Procedure:** `eu-gdpr:DPIAProcedure`, `dpv:hasScope`, `dpv:hasContext`, `dpv:hasEntity`, `dpv:hasDuration`, `impacto:tech-usesDocumentation`. **Scope and documentation:** `impacto:eu-gdpr-DPIAScope`, `impacto:dpv-DPIATeam`, `impacto:dpv-VersionLog`, `impacto:dpv-EDPBGuidance`, `impacto:eu-gdpr-DPIAExpirationCondition`. **Art. 35(7)(a):** `impacto:dpv-BusinessProcess`, `impacto:dpv-ProcessingNature`, `impacto:dpv-ProcessingStage`, `impacto:dpv-ControllerDataSubjectRelationship`, `impacto:dpv-InternationalTransfer`, `impacto:dpv-DataFlowDiagram`, `dct:isPartOf`, `dpv:hasThirdCountry`. **Art. 35(7)(c):** `impacto:risk-DataThreat` and its 3 subtypes, `impacto:risk-AbnormalEvent`, `-NonDefaultEvent`, `-UnlawfulEvent`, `-DeviationFromDefault`, `-DeviationFromDesign`, `-Malfunction`, `-ModulatingFactor`, `-RiskMetric`, `-RiskPrioritisation`, `impacto:dpv-ResidualRiskAssessment`, `dpv:hasRisk`, `risk:hasRiskSource`, `dpv:hasRiskLevel`. **Art. 35(7)(d), 35(8):** `impacto:dpv-CybersecurityMeasure`, `-ContractualMeasure`, `-InformationProvisionMeasure`, `-DataQuality`, `impacto:eu-gdpr-ApprovedCodeOfConductCompliance`, `impacto:dpv-ImplementationStatus`, `dpv:isMitigatedByMeasure`, `dpv:hasStatus` |
| CQ16 | What information does a FRIA record, following the FRIA template? | AI Act Art. 27(1)(a)-(f), 27(3) | FRIA template | 32 + 1 shared | **Art. 27(1)(a)-(b):** `impacto:eu-aiact-FRIAProcedure`, `impacto:eu-aiact-Task`, `impacto:eu-aiact-FirstUse`, `impacto:tech-usesDocumentation`, `dpv:hasContext`, `dct:isPartOf`. **Art. 27(1)(c):** `impacto:dpv-HumanGroup`, `-GeneralPublic`, `-Women`, `-Woman`, `-LGBTIQPlusPersons`, `-PersonsWithDisabilities`, `-PersonWithDisabilities`, `-PersonsInVulnerableEconomicSituation`, `-PersonsInVulnerableSocialSituation`, `-PersonsOfBeliefGroups`, `-PersonsOfReligiousGroups`, `-PersonsOfMinorityEthnicBackground`, `-PersonsOfRacialMinorities`, `-ThirdCountryNationals`, `dpv:hasHumanSubject`. **Art. 27(1)(d):** `impacto:risk-FundamentalRightsHarm`, `impacto:risk-DataProtectionHarm`, `impacto:eu-rights-WorkersRights`, `impacto:eu-rights-AcademicFreedom`, `dpv:hasImpact`, `dpv:hasImpactOn`. **Art. 27(1)(e):** `impacto:eu-aiact-HumanOversightTraining`, `-Competence`, `-Authority`, `-Support`. **Art. 27(1)(f):** `impacto:eu-aiact-MonitoringMechanism`, `-EvaluationMechanism`, `-ReportingMechanism`, `-ResponseMechanism`, `-RedressMechanism`, `-ComplaintReceiving`, `-ComplaintProcessing`, `-ComplaintRedressInformation`, `dpv:hasOrganisationalMeasure`, `dct:hasPart` |

`impacto:tech-usesDocumentation` is listed in both questions (and in CQ14): 31 + 32 + 1 shared = the 64 new terms.

**Relation to the v1.0 questions.** CQ15 extends CQ5 (DPIA procedure) with the content of each part of the DPIA.
CQ16 extends CQ11 (FRIA procedure) with the template's affected groups, rights, oversight and complaint steps.
CQ15 and CQ16 form a seventh DPIA/FRIA pair alongside CQ1/CQ8 … CQ7/CQ13: both link a procedure to its parts with `dpv:hasContext`, `dpv:hasRisk`/`dpv:hasImpact` and measures, and `impacto:tech-usesDocumentation` connects them (EX4's FRIA uses its DPIA, AI Act Art. 27(4)).

### New worked examples

`example.ttl` keeps EX1-EX3 unchanged and adds two examples that carry out the assessments. The organisations are fictional.

| Example | Process | AI Act | DPIA | FRIA | Questions |
|---|---|---|---|---|---|
| EX4 | A bank in Ireland establishes the credit score of loan applicants with an AI system. | Annex III 5(b) | Required (`eu-gdpr:C4a`, `C6`, `C9`), **carried out** | Required (`annex3:C5b`; Art. 27(1) applies to every deployer of a 5(b) system), **carried out** | CQ15, CQ16 |
| EX5 | A public university in Finland allocates teaching and evaluates staff with an AI system. | Annex III 4(b) | Required (`eu-gdpr:C4a`, `C9`) | Required (`annex3:C4b`, body governed by public law), **carried out** | CQ16 |

EX4 uses 53 of the 64 new terms and EX5 adds 7 more (the remaining affected groups, workers' rights and academic freedom). Four terms are answered from the
ontology only: `impacto:dpv-HumanGroup` and `impacto:risk-DataThreat` (parents of terms that are used) and
`impacto:dpv-Woman` and `impacto:dpv-PersonWithDisabilities` (the individual forms of `Women` and `PersonsWithDisabilities`, see issue 4).

## 5. Step 3: SPARQL evaluation

Query files: `sparql/cq01.rq` … `cq16.rq`, `sparql/cq15-records.rq`, `sparql/cq16-records.rq`.
CQ1-CQ14 are the v1.0 queries, extracted unchanged from `competency-questions.html` by `scripts/extract_cq.py` (only a PREFIX block is added).
Full result tables are in [`results/sparql/`](results/sparql/) (with the new terms) and [`results/sparql-impacto-rdf-only/`](results/sparql-impacto-rdf-only/) (published file only).

| CQ | Query | Rows | Result (with new terms) | Result (`impacto.rdf` only) |
|---|---|---|---|---|
| CQ1 | `cq01.rq` | 8 | answered | answered |
| CQ2 | `cq02.rq` | 7 | answered | answered |
| CQ3 | `cq03.rq` | 9 | answered | answered |
| CQ4 | `cq04.rq` | 73 | answered (EX1: 1, EX2: 28, EX4: 22, EX5: 22 jurisdictions) | answered |
| CQ5 | `cq05.rq` | 14 | answered | answered |
| CQ6 | `cq06.rq` | 9 | answered | answered |
| CQ7 | `cq07.rq` | 6 | answered | answered |
| CQ8 | `cq08.rq` | 13 | answered | answered |
| CQ9 | `cq09.rq` | 8 | answered | answered |
| CQ10 | `cq10.rq` | 4 | answered (EX2-EX5) | answered |
| CQ11 | `cq11.rq` | 28 | answered | answered |
| CQ12 | `cq12.rq` | 9 | answered | answered |
| CQ13 | `cq13.rq` | 12 | answered | answered |
| CQ14 | `cq14.rq` | 8 | answered | **not answered**: `impacto:tech-usesDocumentation` NOT FOUND |
| CQ15 | `cq15.rq` | 44 | **answered**: all 44 terms found | **not answered**: 32 terms NOT FOUND |
| CQ15 | `cq15-records.rq` | 22 | **answered** from EX4 | answered |
| CQ16 | `cq16.rq` | 41 | **answered**: all 41 terms found | **not answered**: 33 terms NOT FOUND |
| CQ16 | `cq16-records.rq` | 33 | **answered** from EX4 and EX5 | answered, but only 20 rows: without the hierarchy the oversight and governance measures are not recognised |

The CQ1-CQ14 results are unchanged from v1.0 for EX1-EX3 (CQ4 still gives EX1 1 jurisdiction and EX2 28).

**CQ14 regression.** The v1.0 page reports CQ14 as answered with `impacto:tech-usesDocumentation`, but the current
`impacto.rdf` names that property `impacto:usesDocumentation`. CQ14 passes only with the proposed file (issue 2).

Excerpt of the CQ15 record query for EX4 (full table in `results/sparql/cq15-records.md`):

| Section | Item | Type | Detail |
|---|---|---|---|
| Scope and documentation | `ex:EX4-DPIAScope` | `impacto:eu-gdpr-DPIAScope` | |
| Systematic description | `ex:EX4-Transfer` | `impacto:dpv-InternationalTransfer` | country US |
| Risks | `ex:EX4-Risk-Confidentiality` | `impacto:risk-DataConfidentialityThreat` | level HighRisk, source `ex:EX4-UnlawfulAccess` |
| Measures | `ex:EX4-ProcessorContract` | `impacto:dpv-ContractualMeasure` | status Planned |
| Residual risk | `ex:EX4-ResidualRisk` | `impacto:dpv-ResidualRiskAssessment` | level LowRisk |

## 6. Step 4: SHACL validation

`impacto-shapes.ttl` keeps every v1.0 shape unchanged and adds 12 shapes. Each message names the question and the article.

| Shape | Part | Checks | Severity | Source |
|---|---|---|---|---|
| `shapes:IMPACTOParentDefinedShape` | A | the parent of each IMPACTO term is defined (has a label) in DPV or IMPACTO; run with DPV loaded | Violation | NFR1 |
| `shapes:IMPACTOTermSourceShape` | A | each IMPACTO term has `dct:source` | Warning | NFR3 |
| `shapes:DPIAProcedureShape` | B | a DPIA has a scope (`impacto:eu-gdpr-DPIAScope`), a described processing with a purpose, risks, measures and a residual risk assessment | Violation | GDPR Art. 35(7)(a), (c), (d), 36(1) |
| `shapes:DPIAProcedureDocumentationShape` | B | a DPIA names its team and has a version log | Warning | DPIA template |
| `shapes:DPIARiskShape` | B | each DPIA risk has a level and a risk source; a high risk has a measure | Violation (source: Warning) | Art. 35(7)(c), (d) |
| `shapes:DPIAMeasureStatusShape` | B | each DPIA measure has an implementation status | Violation | DPIA template action plan |
| `shapes:InternationalTransferShape` | B | an international transfer names the third country | Violation | GDPR Chapter V |
| `shapes:FRIAProcedureShape` | B | a FRIA describes tasks, affected groups, harms, human oversight and complaint/redress arrangements | Violation | AI Act Art. 27(1)(a), (c), (d), (e), (f) |
| `shapes:FRIAGovernanceShape` | B | a FRIA has a monitoring, evaluation, reporting or response mechanism | Warning | Art. 27(1)(f) |
| `shapes:FundamentalRightsHarmShape` | B | a harm names the right it affects (and, as a warning, the group) | Violation / Warning | Art. 27(1)(d) |
| `shapes:RedressMechanismShape` | B | a redress mechanism has the receiving, processing and redress information steps | Warning | FRIA template |

Reports are in [`results/shacl/`](results/shacl/) as Markdown and JSON.

### Part A: the ontology

| Run | Data | Conforms | Violations | Warnings |
|---|---|---|---|---|
| `ontology-published` | `impacto.rdf` + DPV 2.3 | yes | 0 | 72: no term in `impacto.rdf` has `dct:source` |
| `ontology` | + `impacto-proposed-concepts.ttl` | no | 64: `NFR1: an IMPACTO term must record the DPV module it is proposed for (skos:note "Proposed for: ...")`, one per new term | 29: terms with no `dct:source` in either file (28 v1.0 terms such as `impacto:eu-aiact-FRIARequired`, and `impacto:usesDocumentation`) |

No parent violations: every one of the 136 terms is placed under a term that DPV 2.3 or IMPACTO defines.
The 64 violations are a documentation gap, not a modelling one: the proposed file records the module in `skos:notation`
and a comment, but not in the `skos:note "Proposed for: ..."` that `impacto.rdf` and the v1.0 shape use (issue 1).

### Part B: the records

| Run | Data | Results on records (`ex:`) | Expected | Verdict |
|---|---|---|---|---|
| `examples` | ontology + `example.ttl` (EX1-EX5) | 0 | 0 | **as expected** |
| `negative` | ontology + `tests/example-invalid.ttl` (P1-P9) | 28 violations, 8 warnings | 28 violations, 8 warnings (`tests/expected-negative.json`) | **as expected**: 36 of 36 matched, none missing, none unexpected |

(The Part A results above appear in these runs too, because the ontology is part of the data graph; they are left out of the Part B comparison.)

New negative records and what the shapes report on them:

| Focus node | Severity | Message |
|---|---|---|
| `ex:P6` | Violation | CQ15: the DPIA must state its scope (impacto:eu-gdpr-DPIAScope). |
| `ex:P6` | Violation | CQ15: the DPIA must contain a systematic description of the processing and its purposes (GDPR Art. 35(7)(a)) … |
| `ex:P6` | Violation | CQ15: the DPIA must assess the risks to the rights and freedoms of data subjects (GDPR Art. 35(7)(c)). |
| `ex:P6` | Violation | CQ15: the DPIA must record the measures envisaged to address the risks (GDPR Art. 35(7)(d)). |
| `ex:P6` | Violation | CQ15: the DPIA must record a residual risk assessment … (GDPR Art. 36(1)). |
| `ex:P6` | Warning | CQ15: the DPIA template asks for the team behind the DPIA (impacto:dpv-DPIATeam). |
| `ex:P6` | Warning | CQ15: the DPIA template asks for a version log (impacto:dpv-VersionLog). |
| `ex:P7-Risk1` | Violation | CQ15: each risk in the DPIA must have a risk level (GDPR Art. 35(7)(c)). |
| `ex:P7-Risk1` | Warning | CQ15: the DPIA template asks for the risk sources of each risk … |
| `ex:P7-Risk2` | Violation | CQ15: a high risk in the DPIA must be addressed by a measure (dpv:isMitigatedByMeasure) (GDPR Art. 35(7)(d)). |
| `ex:P7-Measure` | Violation | CQ15: each measure in the DPIA action plan must have an implementation status … |
| `ex:P7-Transfer` | Violation | CQ15: an international transfer must name the third country (dpv:hasThirdCountry) (GDPR Chapter V). |
| `ex:P8` | Violation | CQ16: the FRIA must describe the deployer's processes and tasks … (AI Act Art. 27(1)(a)). |
| `ex:P8` | Violation | CQ16: the FRIA must name the categories of natural persons and groups likely to be affected (AI Act Art. 27(1)(c)). |
| `ex:P8` | Violation | CQ16: the FRIA must identify the specific risks of harm … (AI Act Art. 27(1)(d)). |
| `ex:P8` | Violation | CQ16: the FRIA must describe the human oversight measures … (AI Act Art. 27(1)(e)). |
| `ex:P8` | Violation | CQ16: the FRIA must describe the complaint and redress arrangements … (AI Act Art. 27(1)(f)). |
| `ex:P8` | Warning | CQ16: the FRIA template asks for mechanisms to monitor, evaluate, report and respond to risks … |
| `ex:P9-Harm` | Violation | CQ16: a fundamental rights harm must name the right it affects … (AI Act Art. 27(1)(d)). |
| `ex:P9-Harm` | Warning | CQ16: the FRIA template asks which affected group each harm falls on (dpv:hasHumanSubject). |
| `ex:P9-Redress` | Warning | CQ16: … no complaint processing step (impacto:eu-aiact-ComplaintProcessing) is recorded. |
| `ex:P9-Redress` | Warning | CQ16: … no redress information step (impacto:eu-aiact-ComplaintRedressInformation) is recorded. |

The 13 violations and 1 warning of v1.0 (P1-P5) are reported exactly as before; see `results/shacl/negative.md`.

**Two notes on running the shapes.** `shapes:DPIARiskShape` and `shapes:DPIAMeasureStatusShape` use SPARQL-based targets
(SHACL Advanced Features), so pySHACL must run with `-a`/`advanced=True`; without it those two shapes are silently skipped.
The Part A parent check needs the DPV modules in the data graph, which makes a run take about 2.5 minutes.

## 7. Step 5: OOPS! and FOOPS!

Both services were called from the Claude desktop browser on 12 December 2026 (the evaluation container cannot reach `linkeddata.es`).
Details: [`results/oops/oops.md`](results/oops/oops.md), [`results/foops/foops.md`](results/foops/foops.md).

### OOPS!

| Input | Pitfalls |
|---|---|
| `impacto.rdf` | none: the file types its terms as `skos:Concept` only, so OOPS!, which checks OWL/RDFS classes and properties, has almost nothing to test |
| `impacto-proposed-concepts.ttl` | not scanned: the service accepts RDF/XML only |
| `impacto.rdf` + proposed, as RDF/XML ([`results/oops/impacto-merged.rdf`](results/oops/impacto-merged.rdf)) | **P34** untyped class `schema:WebPage` (Important); **P35** untyped property `dpv:hasContext` (Important). No critical pitfalls. |

Both pitfalls come from references to external vocabularies that are not declared in the file, and clear once DPV and schema.org terms are declared or imported.

### FOOPS!

| URI | Score | Why |
|---|---|---|
| `https://w3id.org/impacto/` | 0.08 | 404: no w3id redirect registered |
| `https://tyttikatariina.github.io/IMPACTO/` (ontology IRI) | 0.04 | 404: GitHub Pages serves the repository at `/impacto/` (lowercase) |
| `https://tyttikatariina.github.io/impacto/` | 0.15 | resolves, but serves HTML only |
| `https://raw.githubusercontent.com/tyttikatariina/impacto/main/impacto.rdf` | **0.50** | metadata complete (OM1 6/6), CC BY 4.0 licence resolves, version 1.0; fails persistence, registry and term checks |

## 8. Reproducing the evaluation

Requirements: Python 3.10+, `pip install rdflib pyshacl`, Java 17+, Apache Jena 5.x (`arq`).

```bash
# 1. the repository and DPV 2.3
git clone https://github.com/tyttikatariina/IMPACTO.git
cd IMPACTO/evaluation
mkdir dpv && cd dpv
for f in dpv/dpv.ttl risk/risk.ttl tech/tech.ttl ai/ai.ttl legal/eu/gdpr/eu-gdpr.ttl \
         legal/eu/aiact/eu-aiact.ttl legal/eu/rights/eu-rights.ttl; do
  curl -sfLO https://raw.githubusercontent.com/w3c/dpv/master/2.3/$f
done
cd ..

# 2. everything (SPARQL with and without the new terms, four SHACL runs) into results/
scripts/run_all.sh dpv /path/to/apache-jena-5.2.0/bin/arq   # the repository root defaults to ..

# single steps
arq --data ../impacto.rdf --data ../impacto-proposed-concepts.ttl --data ../example.ttl \
    --data dpv/dpv.ttl --data dpv/risk.ttl --data dpv/tech.ttl --data dpv/eu-gdpr.ttl \
    --data dpv/eu-aiact.ttl --data dpv/eu-rights.ttl --query sparql/cq15.rq
pyshacl -a -s ../impacto-shapes.ttl -f table merged-data.ttl   # pyshacl takes one data file: merge first, or use scripts/run_shacl.py
```

`scripts/run_shacl.py` merges any number of data files and the DPV modules, runs pySHACL without inference and with advanced mode,
and compares the results on the records with `../tests/expected-*.json`. `scripts/run_sparql.py` runs every query with ARQ and
writes one Markdown table per query.

OOPS!: `POST https://oops.linkeddata.es/rest` with `<OOPSRequest><OntologyContent><![CDATA[ ...RDF/XML... ]]></OntologyContent><OutputFormat>XML</OutputFormat></OOPSRequest>`.
FOOPS!: `POST https://foops.linkeddata.es/assessOntology` with `{"ontologyUri": "..."}`, or the web form at foops.linkeddata.es.

## 9. Issues found and recommended fixes

Ordered by impact. Issues 1, 2 and part of 9 were fixed on 14 December 2026 (see the update note at the top); the rest are still open.

| # | Issue | Evidence | Recommended fix |
|---|---|---|---|
| 1 | **The 64 new terms are not in the published ontology** (`impacto.rdf`, `impacto.jsonld`), and lack `skos:note "Proposed for: ..."` | SPARQL on `impacto.rdf` only: CQ15/CQ16 fail. SHACL Part A: 64 violations | Merge `impacto-proposed-concepts.ttl` into `impacto.rdf`/`.jsonld`, adding the `Proposed for:` note (derivable from the `skos:notation` prefix)  **Fixed 14 Dec 2026** (new `impacto.rdf`/`.ttl`/`.jsonld`, notes added). |
| 2 | **`usesDocumentation` has two names** | `impacto.rdf`: `impacto:usesDocumentation`; proposed file and CQ14: `impacto:tech-usesDocumentation`. CQ14 fails on `impacto.rdf` | Keep `impacto:tech-usesDocumentation` (matches the naming convention); also consider whether `tech:hasDocumentation` (DPV 2.3, "Indicates documentation associated with technology") already covers it  **Fixed 14 Dec 2026** (the new `impacto.rdf` uses `impacto:tech-usesDocumentation`). |
| 3 | **Ontology IRI and namespace do not resolve** | FOOPS!: `tyttikatariina.github.io/IMPACTO/` 404, `w3id.org/impacto/` 404 | Register `w3id.org/impacto` with content negotiation (RDF and HTML), then use it consistently as ontology IRI and term namespace (README already announces it); or at least change `IMPACTO` to `impacto` in the IRIs |
| 4 | **Affected groups modelled two ways** | `impacto:dpv-Women` and `impacto:dpv-GeneralPublic` are under `impacto:dpv-HumanGroup`; the 8 `Persons…` groups, defined as "a group of natural persons", are under `dpv:VulnerableHuman`; `Woman`/`Women` and `PersonWithDisabilities`/`PersonsWithDisabilities` duplicate each other | Pick one pattern: groups under `impacto:dpv-HumanGroup` (with `skos:related dpv:VulnerableHuman` where relevant), or individuals under `dpv:VulnerableHuman`. Drop the duplicates (`Woman`, `PersonWithDisabilities`) or document why both are needed |
| 5 | **Implementation status has no values** | the definition names "planned, partially implemented or implemented", but no such concepts exist; EX4 had to invent `ex:Planned` etc. | Add `impacto:dpv-MeasurePlanned`, `-MeasurePartiallyImplemented`, `-MeasureImplemented` under `impacto:dpv-ImplementationStatus` |
| 6 | **Overlaps with existing terms** | `impacto:eu-aiact-RedressMechanism` (new) vs `impacto:eu-aiact-ComplaintMechanism` (CQ11); `impacto:dpv-ResidualRiskAssessment` vs `dpv:ResidualRisk`/`dpv:hasResidualRisk`; `impacto:dpv-ControllerDataSubjectRelationship` vs `dpv:hasRelationWithDataSubject` (DPV 2.3) | Relate them (`skos:broader`/`skos:related`) or explain the difference in `skos:scopeNote`; the CQ16 shape accepts either redress or complaint mechanism for now |
| 7 | **`impacto.rdf` is pure SKOS** | OOPS! finds nothing to check; FOOPS! VOC3/VOC4 "No ontology terms found" | Type each term as `rdfs:Class` (as the proposed file does) or `owl:Class`, and properties as `rdf:Property` |
| 8 | **No `dct:source` on the v1.0 terms** | SHACL warning on all 72 terms of `impacto.rdf` (29 still missing after merging) | Add sources as in the proposed file |
| 9 | **Invalid creation date** | `dct:created "YYYY-MM-DD"^^xsd:date` in `impacto.rdf` (rdflib reports it on every load) | Set the real date; add `dct:issued` and a citation (FOOPS! OM2, OM3, OM5.2)  **Partly fixed:** the placeholder was removed from the new files; the real date still needs adding. |
| 10 | **README does not match the repository** (fixed 14 Dec 2026 in the repository README) | names `impacto.ttl`, `information-requirements.ttl`, `proposed-concepts.ttl`, `DPIAConditions.ttl`, `hapt*`, which are absent or named differently; `competency-questions.html` points to `sparql/` and `tests/`, which are not in the repository | Add this folder's `sparql/`, `tests/`, `scripts/`, `results/` and update the README table |
| 11 | **Part/whole relations** | DPV 2.3 has no `dpv:isPartOf`/`dpv:hasPart`; it uses `dct:isPartOf`/`dct:hasPart` | Use `dct:` (as the examples now do) when linking a business process, task or complaint step to its whole |
| 12 | OOPS! P34, P35 | see section 7 | Declare `schema:WebPage a rdfs:Class` and `dpv:hasContext a rdf:Property`, or import DPV. **Fixed 14 Dec 2026: OOPS! reports no pitfalls.** |

## 10. Files

| Path | Content | Status |
|---|---|---|
| `EVALUATION.md` | this document | new |
| `sparql/cq01.rq` … `cq14.rq` | v1.0 queries, extracted from `competency-questions.html` | extracted |
| `sparql/cq15.rq`, `sparql/cq16.rq` | term queries for the new questions | new |
| `sparql/cq15-records.rq`, `sparql/cq16-records.rq` | the new questions answered from the examples | new |
| `../impacto-shapes.ttl` | v1.0 shapes + 2 Part A and 10 Part B shapes | extended |
| `../example.ttl` | EX1-EX3 unchanged, EX4 and EX5 added | extended |
| `../tests/example-invalid.ttl` | P1-P5 unchanged, P6-P9 added | extended |
| `../tests/expected-negative.json`, `../tests/expected-examples.json` | expected SHACL results on the records | new |
| `scripts/run_all.sh` | runs everything | new |
| `scripts/run_sparql.py`, `scripts/run_shacl.py` | SPARQL (ARQ) and SHACL (pySHACL) runners with Markdown output | new |
| `scripts/extract_cq.py`, `scripts/make_cq_queries.py`, `scripts/new_concepts_table.py`, `scripts/prefixes.rq` | helpers | new |
| `results/new-concepts.md` | the 64 new terms | generated |
| `results/sparql/`, `results/sparql-impacto-rdf-only/` | one table per query, `summary.json` | generated |
| `results/shacl/` | four SHACL reports (Markdown + JSON) | generated |
| `results/oops/oops.md`, `results/oops/impacto-merged.rdf` | OOPS! results and the file scanned | generated |
| `results/foops/foops.md` | FOOPS! results | generated |
