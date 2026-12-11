# APEXMOTION
Supplier Risk Intelligence and Autonomous Response Platform

## Client description
ApexMotion Global Manufacturing Ltd. manufactures components for electric vehicles (EVs), industrial electronics, battery management systems, motor controllers, and automotive control units across India, Germany, Mexico, Vietnam, and the United States, with primary plants in Bengaluru, Pune, Munich, Monterrey, Ho Chi Minh City, and Detroit, and a workforce of approximately 4,500 suppliers across 38 countries. The company manages roughly 65,000 different components sourced through a three-tier supply chain consisting of direct Tier-1 suppliers—for whom reliable performance data is available—as well as Tier-2 vendors (direct suppliers to Tier-1) and upstream Tier-3 vendors (suppliers to Tier-2), both of which offer limited operational visibility. Because ApexMotion operates on a mission-critical business model relying on Just-in-Time (JIT) manufacturing with minimal buffer inventory for select components, this lack of visibility into the lower tiers represents a key operational factor.

## Bussines problem
Over a single year, supply disruptions cost the company nearly **US$18 million** in production delays, expedited freight, penalties, rescheduling, and lost revenue, stemming from issues that were either detected too late or required slow, manual investigation. This operational vulnerability highlights the high stakes of the company's upstream blind spot: a fire at a sub-tier facility from which ApexMotion has never directly purchased goods can bring one of its own plants to a complete standstill, leaving almost no margin to react.

En los años recientes ApexMotion sufrió varias interrupciones de suministro que se detectaron demasiado tarde o se investigaron de forma manual, el impacto de negocio combinado —retrasos de producción, fletes urgentes (premium), penalizaciones contractuales, replanificación e ingresos perdidos— se estimó en aproximadamente US$18 millones. Ellos no consideran que los datos sean el problema, si no que tienen problema al conectar sus datos, comprender las dependencias ocultas entre proveedores, identificar los riesgos emergentes con suficiente anticipación y ayudar a nuestros equipos a decidir qué hacer antes de que la producción se vea afectada


## System description 
The objective of this initiative is to proactively identify which supplier is likely to disrupt production within the next 7 to 30 days. Beyond early detection, the solution must provide an evidence-backed justification explaining why the disruption is expected, pinpoint the exact manufacturing plants, products, and customer commitments at risk, and recommend actionable mitigation measures. All this information must be linked to the eight systems in use (ERP, procurement, contract repository, supplier quality, TMS and logistics, WMS and inventory, external data sources, and email), along with the evidence they provide to answer those questions.


## Nanocore incident 
To illustrate this operational challenge, ApexMotion points to a past incident logged under ID SR-2026-091, involving a fire at a semiconductor fabrication plant operated by NanoCore. While NanoCore is suspected to be a Tier-2 supplier providing the MCU-X91 component to one of ApexMotion's direct vendors, this relationship remains unconfirmed. The MCU-X91 is used across multiple assemblies—including a battery ECU, a motor controller, and a power management unit—potentially impacting production at the Bengaluru, Pune, and Munich facilities.

At the time of the alert, available data showed an inventory of approximately 142,000 units of MCU-X91 against an indicative daily burn rate of roughly 18,500 units, with a confirmed inbound shipment of about 80,000 units scheduled to arrive in 9 days, alongside awareness of a pre-approved alternative supplier. Because the link between NanoCore and ApexMotion’s supply chain is unverified, the delivery team must determine what additional data, entity relationships, evidence, and governance controls are required to properly investigate the incident. Crucially, any financial exposure, shortage duration, or mitigation benefit must be deterministically calculated from governed data and explicit assumptions—rather than estimated or fabricated by an AI model.

## Source Systems and Supporting Evidence
Q1. **Which supplier** could disrupt production within the next **7 to 30 days**?

Q2. **Why?** What is the supporting evidence?

Q3. Which **plants, products, and customer commitments** are affected?

Q4. **What actions** should be taken?

| System | Evidence Provided | Questions |
|---|---|---|
| ERP | Bills of materials (BOMs), production orders, and customer orders | Q3 |
| Procurement | Purchase orders (POs), confirmed deliveries, and alternative suppliers | Q1, Q2, Q4 |
| Contract Repository | Penalties, SLAs/timelines, and contractual restrictions | Q3, Q4 |
| Supplier Quality | Defect rates, audits, and corrective actions | Q1, Q2, Q4 |
| TMS & Logistics | Shipments, delays, and transit routes | Q1, Q2, Q4 |
| WMS & Inventory | Stock levels and warehouse locations | Q1, Q3, Q4 |
| External Sources | Fires, natural disasters, and breaking news | Q1, Q2 |
| Email | Supplier notices and early-warning signals | Q1, Q2 |

## Stakeholders and RACI (Proposed)

### Stakeholder Directory
| Stakeholder | Typical Role | Primary Concern |
|---|---|---|
| **Executive Sponsor (ES)** | VP – Global Supply Chain | Enterprise risk visibility, major decisions, ROI |
| **Procurement (Pr)** | Category managers / buyers | Supplier status, alternatives, contract constraints |
| **Supplier Quality (SQ)** | SQE / quality leaders | Defects, audits, CAPA, quality deterioration |
| **Planning (Pl)** | Production / material planners | Coverage, shortages, BOM impact, recovery plan |
| **Logistics (Lo)** | Transportation operations | Shipment delay, route alternatives, expedite options |
| **Plant Operations (PO)** | Plant managers | Production continuity and prioritization |
| **Finance (Fi)** | Controllers / FP&A | Financial exposure and mitigation cost |
| **Engineering (En)** | Product / component engineering | Alternate-part and supplier qualification |
| **Security / Compliance (SC)** | Security, audit, legal | Access, traceability, data protection, control boundaries |

### RACI Matrix
**R** Responsible, **A** Accountable, **C** Consulted, **I** Informed.

| Decision | ES | Pr | SQ | Pl | Lo | PO | Fi | En | SC |
|---|---|---|---|---|---|---|---|---|---|
| Declare and escalate risk | A/R | C | C | C | C | I | I | I | I |
| Manage supplier and alternative sourcing | C | A/R | C | C | I | I | C | C | C |
| Replan production and materials | I | C | I | A/R | C | C | I | I | I |
| Approve material or supplier for quality | I | C | A/R | I | I | I | I | C | I |
| Expedite or reroute shipments | I | C | I | C | A/R | I | C | I | I |
| Prioritize plant production | C | I | I | R | I | A | C | I | I |
| Approve financial exposure and mitigation spend | C | C | I | C | C | C | A/R | I | I |
| Qualify an alternative part | I | C | R | I | I | I | I | A/R | I |
| Contractual obligations and customer notifications | C | R | I | C | I | I | C | I | A |
| Platform access, data, and controls | C | I | I | I | I | I | I | I | A/R |

## Scope
| Phase | Purpose | Exit Criteria |
|---|---|---|
| Discovery | Understand the problem, data, and stakeholders | Key questions resolved |
| POC | Prove with the MCU-X91 case that evidence can be connected | Verifiable chain of evidence |
| MVP | Enable real users to investigate supply risks | Users validate decision support |
| Production readiness | Security, traceability, support, and governance controls | IT, Legal, and Business sign-off |
| Expansion | Additional parts, suppliers, and plants | Proven results demonstrated in MVP |


## Questions 

Questions I would ask the client before accepting the project: 
1. What restrictions are in place for each floor and department?
2. How is daily consumption calculated?
3. How frequently is the inventory updated?

