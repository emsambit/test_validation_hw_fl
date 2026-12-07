# Specification-driven hardware validation

Start with [AGENTS.md](AGENTS.md), [SPECIFICATION.md](SPECIFICATION.md) and [RESULT_TEMPLATE.md](RESULT_TEMPLATE.md). Each stage contains a specialist `prompts.md`. This public repository contains review instructions, not validated hardware or executable test results. Keep private evidence outside this repository unless explicitly authorized.

## Stages
- [00_Governance](00_Governance/prompts.md) — Validation lead
- [01_Requirements](01_Requirements/prompts.md) — Requirements reviewer
- [02_Architecture](02_Architecture/prompts.md) — System architect
- [03_Schematic](03_Schematic/prompts.md) — Independent schematic reviewer
- [04_Component_Datasheets](04_Component_Datasheets/prompts.md) — Component reviewer
- [05_Simulation_Reports](05_Simulation_Reports/prompts.md) — Simulation reviewer
- [06_ERC_DRC_Reports](06_ERC_DRC_Reports/prompts.md) — EDA verification engineer
- [07_Power_Integrity](07_Power_Integrity/prompts.md) — Power review engineer
- [08_Signal_Integrity_EMC](08_Signal_Integrity_EMC/prompts.md) — SI/EMC reviewer
- [09_Thermal_Mechanical](09_Thermal_Mechanical/prompts.md) — Thermal and mechanical reviewer
- [10_Firmware_Interfaces](10_Firmware_Interfaces/prompts.md) — Embedded interface reviewer
- [11_FMEA_Risk_Register](11_FMEA_Risk_Register/prompts.md) — Reliability reviewer
- [12_PCB_Layout](12_PCB_Layout/prompts.md) — Independent layout reviewer
- [13_DFM_DFA_DFT](13_DFM_DFA_DFT/prompts.md) — Manufacturing reviewer
- [14_BOM_Sourcing](14_BOM_Sourcing/prompts.md) — Supply chain reviewer
- [15_Manufacturing_Outputs](15_Manufacturing_Outputs/prompts.md) — Release package reviewer
- [16_Bringup_Test_Plan](16_Bringup_Test_Plan/prompts.md) — Validation planner
- [17_Design_Review_Findings](17_Design_Review_Findings/prompts.md) — Independent verification coordinator
- [18_Release_Signoff](18_Release_Signoff/prompts.md) — Release authority assistant
- [19_Post_Fabrication_Validation](19_Post_Fabrication_Validation/prompts.md) — Bench validation reviewer
- [20_Integration_Validation](20_Integration_Validation/prompts.md) — System validation reviewer
- [21_Regression_Control](21_Regression_Control/prompts.md) — Configuration manager
- [22_Independent_Audit](22_Independent_Audit/prompts.md) — Independent auditor

Release requires independent qualified human approval. No tests have been executed by initializing this framework.
