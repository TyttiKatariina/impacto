## SHACL: negative

Data: `impacto.rdf`, `impacto-proposed-concepts.ttl`, `example-invalid.ttl` + DPV 2.3 modules

Conforms: **False** · violations: 28 · warnings: 36 · time: 227.2s

Part B (records, focus nodes in ex:): expected results: 36 · matched: 36 · missing: 0 · unexpected: 0 · **as expected**


| Focus node | Severity | Message |
|---|---|---|
| `ex:P1` | Violation | CQ1: the impact assessment of this process must contain a DPIA necessity assessment with status eu-gdpr:DPIARequired. |
| `ex:P1` | Violation | CQ2: a process that requires a DPIA must have a data controller. |
| `ex:P1` | Violation | CQ4: a process that requires a DPIA must state its jurisdiction. |
| `ex:P2` | Violation | CQ3: the impact assessment of this process must contain a DPIA necessity assessment with status eu-gdpr:DPIANotRequired. |
| `ex:P2-Necessity` | Violation | CQ1/CQ3: the DPIA necessity assessment must give its justification (the GDPR provision, list condition or exemption). |
| `ex:P2-Necessity` | Violation | CQ1/CQ3: the DPIA necessity assessment must have status eu-gdpr:DPIARequired or eu-gdpr:DPIANotRequired. |
| `ex:P2-Necessity` | Violation | CQ2: the controller is responsible for the DPIA (Art. 35(1)). |
| `ex:P3-Necessity` | Warning | CQ2: the controller has no data protection officer; where one is designated, the controller must seek their advice (Art. 35(2)). |
| `ex:P4` | Violation | CQ8/CQ9: Art. 27(1) excludes high-risk AI systems in the area of Annex III point 2 (critical infrastructure); the FRIA necessity status of this process should be impacto:eu-aiact-FRIAExempt. |
| `ex:P4` | Violation | CQ8: the deployer must be a body governed by public law or a private entity providing public services, or the system must be referred to in Annex III point 5(b) or 5(c). |
| `ex:P4-FRIANecessity` | Violation | CQ10: the FRIA requirement applies in the EU; the necessity assessment must state loc:EU. |
| `ex:P4-FRIANecessity` | Violation | CQ8/CQ9: the FRIA necessity assessment must give its justification (e.g. the Annex III point). |
| `ex:P4-FRIANecessity` | Violation | CQ8: the deployer is responsible for the FRIA (Art. 27(1)). |
| `ex:P5` | Violation | CQ8/CQ9: this process is implemented using a high-risk AI system, so its impact assessment must contain a FRIA necessity assessment with status impacto:eu-aiact-FRIARequired, impacto:eu-aiact-FRIANotRequired or impacto:eu-aiact-FRIAExempt. |
| `ex:P6` | Violation | CQ15: the DPIA must assess the risks to the rights and freedoms of data subjects (GDPR Art. 35(7)(c)). |
| `ex:P6` | Violation | CQ15: the DPIA must contain a systematic description of the processing and its purposes (GDPR Art. 35(7)(a)): link the processing with dpv:hasContext and give its purpose. |
| `ex:P6` | Violation | CQ15: the DPIA must record a residual risk assessment (impacto:dpv-ResidualRiskAssessment), which decides whether prior consultation is needed (GDPR Art. 36(1)). |
| `ex:P6` | Violation | CQ15: the DPIA must record the measures envisaged to address the risks (GDPR Art. 35(7)(d)). |
| `ex:P6` | Violation | CQ15: the DPIA must state its scope (impacto:eu-gdpr-DPIAScope). |
| `ex:P6` | Warning | CQ15: the DPIA template asks for a version log (impacto:dpv-VersionLog). |
| `ex:P6` | Warning | CQ15: the DPIA template asks for the team behind the DPIA (impacto:dpv-DPIATeam). |
| `ex:P7-Measure` | Violation | CQ15: each measure in the DPIA action plan must have an implementation status (impacto:dpv-ImplementationStatus: planned, partially implemented or implemented). |
| `ex:P7-Risk1` | Violation | CQ15: each risk in the DPIA must have a risk level (GDPR Art. 35(7)(c)). |
| `ex:P7-Risk1` | Warning | CQ15: the DPIA template asks for the risk sources of each risk (e.g. impacto:risk-UnlawfulEvent, impacto:risk-Malfunction). |
| `ex:P7-Risk2` | Violation | CQ15: a high risk in the DPIA must be addressed by a measure (dpv:isMitigatedByMeasure) (GDPR Art. 35(7)(d)). |
| `ex:P7-Transfer` | Violation | CQ15: an international transfer must name the third country (dpv:hasThirdCountry) (GDPR Chapter V). |
| `ex:P8` | Violation | CQ16: the FRIA must describe the complaint and redress arrangements (impacto:eu-aiact-RedressMechanism or impacto:eu-aiact-ComplaintMechanism) (AI Act Art. 27(1)(f)). |
| `ex:P8` | Violation | CQ16: the FRIA must describe the deployer's processes and tasks in which the system is used (impacto:eu-aiact-Task or impacto:eu-aiact-ProcessDescription) (AI Act Art. 27(1)(a)). |
| `ex:P8` | Violation | CQ16: the FRIA must describe the human oversight measures (a eu-aiact:DeployerHumanOversightMeasure, e.g. impacto:eu-aiact-HumanOversightTraining) (AI Act Art. 27(1)(e)). |
| `ex:P8` | Violation | CQ16: the FRIA must identify the specific risks of harm to the affected persons (impacto:risk-FundamentalRightsHarm) (AI Act Art. 27(1)(d)). |
| `ex:P8` | Violation | CQ16: the FRIA must name the categories of natural persons and groups likely to be affected (AI Act Art. 27(1)(c)). |
| `ex:P8` | Warning | CQ16: the FRIA template asks for mechanisms to monitor, evaluate, report and respond to risks (e.g. impacto:eu-aiact-MonitoringMechanism) (AI Act Art. 27(1)(f)). |
| `ex:P9-Harm` | Violation | CQ16: a fundamental rights harm must name the right it affects (dpv:hasImpactOn, e.g. eu-rights:A21-NonDiscrimination) (AI Act Art. 27(1)(d)). |
| `ex:P9-Harm` | Warning | CQ16: the FRIA template asks which affected group each harm falls on (dpv:hasHumanSubject). |
| `ex:P9-Redress` | Warning | CQ16: the FRIA template asks how complaints are received, processed and how complainants are told of redress; no complaint processing step (impacto:eu-aiact-ComplaintProcessing) is recorded. |
| `ex:P9-Redress` | Warning | CQ16: the FRIA template asks how complaints are received, processed and how complainants are told of redress; no redress information step (impacto:eu-aiact-ComplaintRedressInformation) is recorded. |
| `impacto:dpv-AffectedEntity` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:dpv-CommercialBenefit` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:dpv-DPIAExemptionA35` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:dpv-ProtectionOfCommercialInterest` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:dpv-ProtectionOfOperationalSecurity` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:dpv-ProtectionOfPublicInterest` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-ConsultationWithAffectedEntities` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-ConsultationWithMarketSurveillanceAuthority` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-ConsultationWithProvider` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-Exempt` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-FRIAIndicatesHighRisk` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-FRIAIndicatesLowRisk` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-FRIAIndicatesNoRisk` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-FRIANecessityDetermination` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-FRIANecessityStatus` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-FRIANotRequired` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-FRIANotificationPending` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-FRIANotificationSent` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-FRIANotificationStatus` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-FRIAOutcomeStatus` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-FRIAPermitsDeployment` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-FRIAProhibitsDeployment` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-FRIARequired` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-FRIARequiresConsultation` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-FRIARiskStatus` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-aiact-NotExempt` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-rights-AffectedRight` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
| `impacto:eu-rights-FundamentalRightsEngagement` | Warning | NFR3: an IMPACTO term should give its source (dct:source): the article or the template field it comes from. |
