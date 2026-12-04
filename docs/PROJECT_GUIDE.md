# SALESTORM system-design case study
SALESTORM explores a flash-sale architecture when demand spikes and inventory is scarce. The repository contains design decisions, SQL and a Vue visual walkthrough.
## Present the design
Start with the [system invariants](../SALESTORM_CodeRed/01_Requirements/system_invariants.md), review the [architecture options](../SALESTORM_CodeRed/02_HLD/architecture_options.md), then explain which transaction protects inventory and what a client should retry. To run the visual walkthrough, enter `CodeRed_SALESTORM_Visual_Experience`, install dependencies, and run `npm run dev`. Runtime scale and failure recovery require a separate implementation and test.
## Proposed review roles
These assignments are for preparing this write-up. Confirm historical contributions separately.
- Daniel · Check requirements and inventory consistency.
- Kanishkar · Review architecture choices and failure scenarios.
- Dharanish · Review the visual demonstration and the case-study narrative.
- Documentation assistant · Check source links, terminology and evidence claims.
