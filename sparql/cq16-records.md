## CQ16 (records): What information does each FRIA in the examples record, following the FRIA template?

Query: `sparql/cq16-records.rq` · data: `impacto.rdf`, `impacto-proposed-concepts.ttl`, `example.ttl`, `ai.ttl`, `dpv.ttl`, `eu-aiact.ttl`, `eu-gdpr.ttl`, `eu-rights.ttl`, `risk.ttl`, `tech.ttl`  
Rows: 35 · time: 1.8s · result: **answered**

| procedure | section | item | type | detail |
|---|---|---|---|---|
| ex:EX4-FRIAProcedure | 1 Tasks and use (Art. 27(1)(a)-(b)) | ex:EX4-FrequencyOfUse |  |  |
| ex:EX4-FRIAProcedure | 1 Tasks and use (Art. 27(1)(a)-(b)) | ex:EX4-PeriodOfUse |  |  |
| ex:EX4-FRIAProcedure | 1 Tasks and use (Art. 27(1)(a)-(b)) | ex:EX4-TaskScoring | impacto:eu-aiact-Task |  |
| ex:EX4-FRIAProcedure | 2 Affected groups (Art. 27(1)(c)) | ex:EX4-LowIncome | impacto:dpv-PersonsInVulnerableEconomicSituation |  |
| ex:EX4-FRIAProcedure | 2 Affected groups (Art. 27(1)(c)) | ex:EX4-MinorityEthnic | impacto:dpv-PersonsOfMinorityEthnicBackground |  |
| ex:EX4-FRIAProcedure | 2 Affected groups (Art. 27(1)(c)) | ex:EX4-PersonsWithDisabilities | impacto:dpv-PersonsWithDisabilities |  |
| ex:EX4-FRIAProcedure | 2 Affected groups (Art. 27(1)(c)) | ex:EX4-SociallyExcluded | impacto:dpv-PersonsInVulnerableSocialSituation |  |
| ex:EX4-FRIAProcedure | 2 Affected groups (Art. 27(1)(c)) | ex:EX4-ThirdCountryNationals | impacto:dpv-ThirdCountryNationals |  |
| ex:EX4-FRIAProcedure | 2 Affected groups (Art. 27(1)(c)) | ex:EX4-Women | impacto:dpv-Women |  |
| ex:EX4-FRIAProcedure | 3 Harms and rights (Art. 27(1)(d)) | ex:EX4-DataProtectionHarm | impacto:risk-DataProtectionHarm |  |
| ex:EX4-FRIAProcedure | 3 Harms and rights (Art. 27(1)(d)) | ex:EX4-DiscriminationHarm | impacto:risk-FundamentalRightsHarm | right eu-rights:A21-NonDiscrimination |
| ex:EX4-FRIAProcedure | 4 Human oversight (Art. 27(1)(e)) | ex:EX4-OversightAuthority | impacto:eu-aiact-HumanOversightAuthority |  |
| ex:EX4-FRIAProcedure | 4 Human oversight (Art. 27(1)(e)) | ex:EX4-OversightCompetence | impacto:eu-aiact-HumanOversightCompetence |  |
| ex:EX4-FRIAProcedure | 4 Human oversight (Art. 27(1)(e)) | ex:EX4-OversightSupport | impacto:eu-aiact-HumanOversightSupport |  |
| ex:EX4-FRIAProcedure | 4 Human oversight (Art. 27(1)(e)) | ex:EX4-OversightTraining | impacto:eu-aiact-HumanOversightTraining |  |
| ex:EX4-FRIAProcedure | 5 Governance and complaints (Art. 27(1)(f)) | ex:EX4-Evaluation | impacto:eu-aiact-EvaluationMechanism |  |
| ex:EX4-FRIAProcedure | 5 Governance and complaints (Art. 27(1)(f)) | ex:EX4-Monitoring | impacto:eu-aiact-MonitoringMechanism |  |
| ex:EX4-FRIAProcedure | 5 Governance and complaints (Art. 27(1)(f)) | ex:EX4-Redress | impacto:eu-aiact-RedressMechanism | steps ex:EX4-ComplaintProcessing ex:EX4-ComplaintReceiving ex:EX4-ComplaintRedressInfo |
| ex:EX4-FRIAProcedure | 5 Governance and complaints (Art. 27(1)(f)) | ex:EX4-Reporting | impacto:eu-aiact-ReportingMechanism |  |
| ex:EX4-FRIAProcedure | 5 Governance and complaints (Art. 27(1)(f)) | ex:EX4-Response | impacto:eu-aiact-ResponseMechanism |  |
| ex:EX5-FRIAProcedure | 1 Tasks and use (Art. 27(1)(a)-(b)) | ex:EX5-TaskAllocation | impacto:eu-aiact-Task |  |
| ex:EX5-FRIAProcedure | 2 Affected groups (Art. 27(1)(c)) | ex:EX5-Belief | impacto:dpv-PersonsOfBeliefGroups |  |
| ex:EX5-FRIAProcedure | 2 Affected groups (Art. 27(1)(c)) | ex:EX5-LGBTIQ | impacto:dpv-LGBTIQPlusPersons |  |
| ex:EX5-FRIAProcedure | 2 Affected groups (Art. 27(1)(c)) | ex:EX5-PersonsWithDisabilities | impacto:dpv-PersonsWithDisabilities |  |
| ex:EX5-FRIAProcedure | 2 Affected groups (Art. 27(1)(c)) | ex:EX5-RacialMinority | impacto:dpv-PersonsOfRacialMinorities |  |
| ex:EX5-FRIAProcedure | 2 Affected groups (Art. 27(1)(c)) | ex:EX5-Religious | impacto:dpv-PersonsOfReligiousGroups |  |
| ex:EX5-FRIAProcedure | 2 Affected groups (Art. 27(1)(c)) | ex:EX5-Students | impacto:dpv-GeneralPublic |  |
| ex:EX5-FRIAProcedure | 2 Affected groups (Art. 27(1)(c)) | ex:EX5-ThirdCountryNationals | impacto:dpv-ThirdCountryNationals |  |
| ex:EX5-FRIAProcedure | 2 Affected groups (Art. 27(1)(c)) | ex:EX5-Women | impacto:dpv-Women |  |
| ex:EX5-FRIAProcedure | 3 Harms and rights (Art. 27(1)(d)) | ex:EX5-AcademicFreedomHarm | impacto:risk-FundamentalRightsHarm | right impacto:eu-rights-AcademicFreedom |
| ex:EX5-FRIAProcedure | 3 Harms and rights (Art. 27(1)(d)) | ex:EX5-WorkersRightsHarm | impacto:risk-FundamentalRightsHarm | right impacto:eu-rights-WorkersRights |
| ex:EX5-FRIAProcedure | 4 Human oversight (Art. 27(1)(e)) | ex:EX5-OversightAuthority | impacto:eu-aiact-HumanOversightAuthority |  |
| ex:EX5-FRIAProcedure | 4 Human oversight (Art. 27(1)(e)) | ex:EX5-OversightTraining | impacto:eu-aiact-HumanOversightTraining |  |
| ex:EX5-FRIAProcedure | 5 Governance and complaints (Art. 27(1)(f)) | ex:EX5-Monitoring | impacto:eu-aiact-MonitoringMechanism |  |
| ex:EX5-FRIAProcedure | 5 Governance and complaints (Art. 27(1)(f)) | ex:EX5-Redress | impacto:eu-aiact-RedressMechanism | steps ex:EX5-ComplaintRedressInfo ex:EX5-ComplaintProcessing ex:EX5-ComplaintReceiving |
