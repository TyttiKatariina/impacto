## CQ15 (records): What information does each DPIA in the examples record, following the DPIA template?

Query: `sparql/cq15-records.rq` · data: `impacto.rdf`, `impacto-proposed-concepts.ttl`, `example.ttl`, `ai.ttl`, `dpv.ttl`, `eu-aiact.ttl`, `eu-gdpr.ttl`, `eu-rights.ttl`, `risk.ttl`, `tech.ttl`  
Rows: 22 · time: 1.8s · result: **answered**

| procedure | section | item | type | detail |
|---|---|---|---|---|
| ex:EX4-DPIAProcedure | 1 Scope and documentation | ex:EX4-DPIAScope | impacto:eu-gdpr-DPIAScope |  |
| ex:EX4-DPIAProcedure | 1 Scope and documentation | ex:EX4-DPIATeam | impacto:dpv-DPIATeam |  |
| ex:EX4-DPIAProcedure | 1 Scope and documentation | ex:EX4-DataFlow | impacto:dpv-DataFlowDiagram |  |
| ex:EX4-DPIAProcedure | 1 Scope and documentation | ex:EX4-EDPBGuidance | impacto:dpv-EDPBGuidance |  |
| ex:EX4-DPIAProcedure | 1 Scope and documentation | ex:EX4-Expiry | impacto:eu-gdpr-DPIAExpirationCondition |  |
| ex:EX4-DPIAProcedure | 1 Scope and documentation | ex:EX4-VersionLog | impacto:dpv-VersionLog |  |
| ex:EX4-DPIAProcedure | 2 Systematic description (Art. 35(7)(a)) | ex:EX4-LoanApproval | impacto:dpv-BusinessProcess |  |
| ex:EX4-DPIAProcedure | 2 Systematic description (Art. 35(7)(a)) | ex:EX4-Nature | impacto:dpv-ProcessingNature |  |
| ex:EX4-DPIAProcedure | 2 Systematic description (Art. 35(7)(a)) | ex:EX4-Relationship | impacto:dpv-ControllerDataSubjectRelationship |  |
| ex:EX4-DPIAProcedure | 2 Systematic description (Art. 35(7)(a)) | ex:EX4-StageCollection | impacto:dpv-ProcessingStage |  |
| ex:EX4-DPIAProcedure | 2 Systematic description (Art. 35(7)(a)) | ex:EX4-StageScoring | impacto:dpv-ProcessingStage |  |
| ex:EX4-DPIAProcedure | 2 Systematic description (Art. 35(7)(a)) | ex:EX4-Transfer | impacto:dpv-InternationalTransfer |  country US |
| ex:EX4-DPIAProcedure | 3 Risks (Art. 35(7)(c)) | ex:EX4-Risk-Availability | impacto:risk-DataAvailabilityThreat | level LowRisk sources ex:EX4-Outage ex:EX4-FallbackMode |
| ex:EX4-DPIAProcedure | 3 Risks (Art. 35(7)(c)) | ex:EX4-Risk-Confidentiality | impacto:risk-DataConfidentialityThreat | level HighRisk sources ex:EX4-UnlawfulAccess |
| ex:EX4-DPIAProcedure | 3 Risks (Art. 35(7)(c)) | ex:EX4-Risk-Integrity | impacto:risk-DataIntegrityThreat | level ModerateRisk sources ex:EX4-DesignDeviation ex:EX4-Malfunction |
| ex:EX4-DPIAProcedure | 4 Measures (Art. 35(7)(d), 35(8)) | ex:EX4-AccuracyReview | dpv:OrganisationalMeasure |  status Partially implemented |
| ex:EX4-DPIAProcedure | 4 Measures (Art. 35(7)(d), 35(8)) | ex:EX4-CodeOfConduct | impacto:eu-gdpr-ApprovedCodeOfConductCompliance |  status Implemented |
| ex:EX4-DPIAProcedure | 4 Measures (Art. 35(7)(d), 35(8)) | ex:EX4-Encryption | impacto:dpv-CybersecurityMeasure |  status Implemented |
| ex:EX4-DPIAProcedure | 4 Measures (Art. 35(7)(d), 35(8)) | ex:EX4-PrivacyNotice | impacto:dpv-InformationProvisionMeasure |  status Implemented |
| ex:EX4-DPIAProcedure | 4 Measures (Art. 35(7)(d), 35(8)) | ex:EX4-ProcessorContract | impacto:dpv-ContractualMeasure |  status Planned |
| ex:EX4-DPIAProcedure | 5 Risk evaluation and residual risk | ex:EX4-ResidualRisk | impacto:dpv-ResidualRiskAssessment | level LowRisk |
| ex:EX4-DPIAProcedure | 5 Risk evaluation and residual risk | ex:EX4-RiskPrioritisation | impacto:risk-RiskPrioritisation |  |
