# Architecture document — Analytics platform (v0.2)

> Résumé (FR) : dossier d'architecture (gabarit arc42 allégé, diagrammes C4) d'une plateforme analytique pour un client fictif. Version 0.1 : objectifs, exigences de qualité, contraintes, contexte, principes et conteneurs. Données 100 % synthétiques, aucun élément tiré d'un mandat réel.<br>Version 0.2 : décisions (ADR), risques, coûts et business case.

| Field | Value |
|---|---|
| Status | Draft |
| Version | 0.2 |
| Client | Client Démo (fictitious) |
| Author | Ebenezer MACLEAN |
| Last updated | 2026-11-29 |
| Decision makers | CIO, Head of Analytics |
| Templates | arc42 (lightweight) • C4 model • Azure Well-Architected Framework |

## 1. Introduction and goals

### 1.1 Requirements overview

- Provide store managers with a daily overview of their stores' performance
- Help the replenishment team plan replenishment more effectively and prevent stock-outs caused by operational inefficiencies
- Give directors a consolidated view of revenue, sales performance and replenishment efficiency
- Keep 3 years of sales and stock history so that directors and analysts can compare trends year over year

### 1.2 Quality goals

| # | Priority | Quality goal | Motivation | Target |
|---|---|---|---|---|
| QG1 | 1 | Data freshness | Store managers review the previous day's results before opening | Previous day's data available before 8:00 am ET on 98% of store opening days (QR3, QR4) |
| QG2 | 2 | Report responsiveness | Store managers have only a few minutes to check their report before opening | • Page fully rendered within 3 s, 98% of loads (QR1)<br>• Visuals refreshed within 3 s after a filter change, 98% of interactions (QR2) |
| QG3 | 3 | Personal data confidentiality | Loyalty program data is personal information protected under Québec's Law 25 | • 0 direct identifiers visible outside the authorized roles (QR7)<br>• 100% of loyalty data reads logged (QR8)<br>• 100% of exposure incidents handled and recorded (QR9) |
| QG4 | 4 | Mobile usability | Most store managers check their report on their mobile phone | • 100% of KPIs visible on a mobile phone screen without horizontal scrolling (QR5)<br>• 100% of filters usable by touch (QR6) |
| QG5 | 5 | Historical data completeness | Directors and analysts compare sales trends year over year | • 100% of days from the last 36 months available (QR10)<br>• 36-month reports rendered within 3 s, 98% of loads (QR1) |
| QG6 | 6 | Cost efficiency | The platform runs on an annual Fabric capacity budget capped by the organization | • Monthly Fabric cost within the monthly share of the approved annual budget, 12 months out of 12 (QR11)<br>• Alert sent when cost reaches 80% of that monthly share (QR11) |

### 1.3 Stakeholders

| Stakeholder | Main concern | Answered by |
|---|---|---|
| Directors | Compare sales trends and replenishment efficiency year over year | QG5 |
| Privacy officer | Keep loyalty data compliant with Law 25 and be alerted of any exposure | QG3 |
| Analysts | Query sales history, including loyalty data, for analysis | QG3, QG5 |
| Store managers | See results from the previous day on their mobile phone before opening | QG1, QG2, QG4 |
| Replenishment team | Review the previous day's stock levels and open purchase orders by store and product to prevent stock-outs | QG1, QG2 |
| Data team – implementation | Clear requirements and architecture decisions to build the pipelines, model and reports | QG1, QG2, QG3, QG4, QG5 |
| Data team – operations | Run and monitor the nightly load, capacity usage and access logs, and be alerted when something fails | QG1, QG3, QG6 |
| Budget owner | Keep the platform within the approved Fabric budget | QG6 |

## 2. Constraints

| # | Constraint | Type | Consequence for the architecture |
|---|---|---|---|
| C1 | Loyalty program data is personal information under Québec's Law 25 | Regulatory | Direct identifiers restricted to authorized roles, all loyalty data reads logged, incident register and notification process in place (QR7 to QR9) |
| C2 | All data hosted in Canada | Organizational | Fabric capacity and storage deployed in a Canadian region, and no service that stores data outside Canada |
| C3 | Microsoft Fabric is the only data platform (existing Microsoft contract) | Technical | All components (ingestion, storage, transformation, reports) built with Fabric items |
| C4 | Annual Fabric capacity budget, capped by the organization (amount to be confirmed) | Organizational | Capacity size chosen to fit the budget, with usage and cost monitored (QR11) |
| C5 | Data team of 3 people, proficient in SQL and Power BI, with no Spark experience | Organizational | SQL-based Fabric items favored over Spark notebooks to keep the platform maintainable by the team (see ADR-001, v0.2) |
| C6 | ERP (SQL Server) hosted on premises, reachable only from the client's network | Technical | ERP data cannot be reached directly from Fabric: a gateway inside the client's network or a private network link is required. Needs to be hosted and maintained by the client (Section 5) |

## 3. Context and scope

~~~mermaid
---
title: "System context (C4 level 1) — Analytics platform — Client Démo (fictitious) — v0.2"
---
flowchart LR
  manager["<b>Store manager</b><br/>[Person]<br/>Checks the previous day's<br/>sales and stock-outs"]
  director["<b>Director</b><br/>[Person]<br/>Compares sales trends and<br/>replenishment efficiency<br/>year over year"]
  replenishment["<b>Replenishment team</b><br/>[Person]<br/>Reviews the previous day's<br/>stock levels and open purchase<br/>orders by store and product<br/>to prevent stock-outs"]
  analyst["<b>Analyst</b><br/>[Person]<br/>Queries curated sales and<br/>stock history, including<br/>loyalty data, for analysis"]
  dataops["<b>Data team – operations</b><br/>[Person]<br/>Runs and monitors<br/>the nightly load"]
  subgraph scope["Scope: analytics platform"]
    platform["<b>Analytics platform</b><br/>[Software system]<br/>Integrates sales, stock and<br/>loyalty data, serves reports"]
  end
  pos["<b>Point-of-sale system</b><br/>[External software system]<br/>Records every<br/>in-store checkout"]
  erp["<b>ERP (purchasing and stock)</b><br/>[External software system]<br/>Manages purchasing and<br/>stock levels, on premises"]
  ols["<b>Online store</b><br/>[External software system]<br/>Records every<br/>online checkout"]
  crm["<b>CRM (loyalty program)</b><br/>[External software system]<br/>Manages loyalty members and<br/>their personal information"]
  xlsx["<b>Marketing promotions file</b><br/>[External file]<br/>Lists every<br/>marketing promotion"]
  manager -- "Views daily<br/>sales report<br/>[HTTPS]" --> platform
  director -- "Views weekly<br/>sales report<br/>[HTTPS]" --> platform
  replenishment -- "Views daily stock and<br/>purchasing report<br/>[HTTPS]" --> platform
  analyst -- "Queries curated sales<br/>and stock history<br/>[SQL]" --> platform
  platform -- "Sends load failure<br/>and delay alerts<br/>[Email]" --> dataops
  platform -- "Pulls daily<br/>sales export<br/>[SFTP, CSV]" --> pos
  platform -- "Pulls daily purchasing<br/>and stock data<br/>[SQL]" --> erp
  platform -- "Pulls daily online<br/>sales export<br/>[REST API]" --> ols
  platform -- "Pulls loyalty members<br/>[Protocol to confirm]" --> crm
  platform -- "Pulls marketing promotions<br/>when the file is updated<br/>[XLSX on SharePoint]" --> xlsx
  classDef person fill:#08427b,color:#ffffff,stroke:#052e56
  classDef system fill:#1168bd,color:#ffffff,stroke:#0b4884
  classDef external fill:#999999,color:#ffffff,stroke:#6b6b6b
  class manager,director,replenishment,analyst,dataops person
  class platform system
  class pos,erp,ols,crm,xlsx external
~~~

Legend: dark blue = person • blue = system in scope • grey = external system • arrow = from the initiator to the dependency, label = intent [protocol].

Assumptions: loyalty member data comes from an existing CRM (access protocol to be confirmed), the promotions file is stored on SharePoint.

## 4. Solution strategy

### Architecture principles
#### P1 — One definition per KPI (Single source of truth)
**Statement:** Every business KPI has one business definition and one calculation, reused by every consumer.<br>
**Rationale:** Store reports, analysts and the future forecasting model must show the same numbers. A team of three can maintain each rule in one place only.<br>
**Implications:**
- A new KPI starts with its business definition in the glossary
- Its calculation lives in a single shared layer, never duplicated in reports or notebooks

#### P2 — Least privilege
**Statement:** Users and services can only access the data their tasks require.<br>
**Rationale:** Law 25 requires that personal information be accessible only to those who need it for their duties (Section 2). Limiting access also contains the damage if an account or service is compromised. For example, analysts see loyalty behaviour, not member identities (QR7).<br>
**Implications:**
- Access is granted by role, through groups managed by the client, never to individual accounts
- Direct identifiers are hidden from roles that do not need them (includes all analyticl users).
- Services run under dedicated identities with only the permissions they need

#### P3 — Every data flow is automated and monitored
**Statement:** Every data flow runs without manual steps, and its failures or delays are detected and reported automatically.<br>
**Rationale:** Store reports must be ready before 8:00 am ET on store opening days (QR3), operations must be alerted within 15 min of a failure or delay (QR4), and the last 36 months of history must stay complete (QR10).<br>
**Implications:**
- No manual load or fix in production
- Each run writes an entry in the load log (start, end, status, rows received)
- Each flow has an alert for failure and for lateness
- Recovery steps are documented for each flow

## 5. Building block view

~~~mermaid
---
title: "Containers (C4 level 2) — Analytics platform — Client Démo (fictitious) — v0.2"
---
flowchart LR
  manager["Store manager<br/>[Person]"]
  director["Director<br/>[Person]"]
  replenishment["Replenishment team<br/>[Person]"]
  analyst["Analyst<br/>[Person]"]
  dataops["Data team – operations<br/>[Person]"]

  pos["Point-of-sale system<br/>[External software system]"]
  ols["Online store<br/>[External software system]"]
  crm["CRM (loyalty program)<br/>[External software system]"]
  xlsx["Marketing promotions file<br/>[External file on SharePoint]"]

  subgraph onprem["Client network (on-premises)"]
    gateway["On-premises data gateway<br/>[Infrastructure, operated by client IT]"]
    erp["ERP (purchasing and stock)<br/>[External software system, SQL Server]"]
  end

  subgraph platform["Analytics platform (Microsoft Fabric)"]
    pipeline["Ingestion pipelines<br/>[Container: Fabric Data Factory pipeline]<br/>Copies source data every night"]
    bronze["Raw data store<br/>[Container: Fabric Lakehouse, Delta tables]<br/>Keeps source data as received"]
    transform["Transformations<br/>[Container: T-SQL stored procedures]<br/>Cleans, conforms and models data"]
    silver["Cleaned data store<br/>[Container: Fabric Data Warehouse, silver schema]<br/>Deduplicated, standardized, validated data"]
    gold["Curated data store<br/>[Container: Fabric Data Warehouse, gold schema]<br/>Star schema for end-user consumption"]
    semantic["Semantic model<br/>[Container: Power BI semantic model, Direct Lake]<br/>Single definition of every KPI"]
    reports["Reports and app<br/>[Container: Power BI report and app]<br/>Daily store report, weekly sales report, daily stocks and purchasing report"]
  end

  pipeline -- "Reads daily export<br/>[SFTP, CSV]" --> pos
  pipeline -- "Reads purchasing and stock<br/>[Gateway connection]" --> gateway
  gateway -- "Queries<br/>[SQL]" --> erp
  pipeline -- "Reads online orders<br/>[REST API]" --> ols
  pipeline -- "Reads loyalty members<br/>[Protocol to confirm]" --> crm
  pipeline -- "Reads promotions<br/>[SharePoint, XLSX]" --> xlsx
  pipeline -- "Writes raw tables<br/>[OneLake, Delta]" --> bronze
  pipeline -- "Runs after ingestion<br/>[Stored procedure]" --> transform
  transform -- "Reads raw tables<br/>[SQL endpoint, T-SQL]" --> bronze
  transform -- "Writes cleaned tables<br/>[T-SQL]" --> silver
  transform -- "Writes curated tables<br/>[T-SQL]" --> gold
  semantic -- "Reads curated tables<br/>[Direct Lake]" --> gold
  reports -- "Reads KPIs<br/>[DAX]" --> semantic
  manager -- "Views daily report, often on mobile<br/>[HTTPS]" --> reports
  director -- "Views weekly review<br/>[HTTPS]" --> reports
  replenishment -- "Views stock-outs<br/>[HTTPS]" --> reports
  analyst -- "Explores data<br/>[SQL endpoint, TDS]" --> gold
  pipeline -- "Sends load failure<br/>and delay alerts<br/>[Email]" --> dataops

  classDef person fill:#08427b,color:#ffffff,stroke:#052e56
  classDef container fill:#438dd5,color:#ffffff,stroke:#2e6295
  classDef external fill:#999999,color:#ffffff,stroke:#6b6b6b
  classDef infra fill:#ffffff,color:#333333,stroke:#6b6b6b,stroke-dasharray:4 2
  class manager,director,replenishment,analyst,dataops person
  class pipeline,bronze,transform,silver,gold,semantic,reports container
  class pos,ols,crm,xlsx,erp external
  class gateway infra
~~~

Legend: dark blue = person • blue = container inside the platform • grey = external system • dashed white = infrastructure operated by client IT • arrow = from the initiator to the dependency, label = intent [protocol].

| Container | Technology | Responsibility | Data classification |
|---|---|---|---|
| Ingestion pipelines | Fabric Data Factory pipeline | Copies the five sources every night, runs the transformations, sends alerts | Restricted |
| Raw data store | Fabric Lakehouse, Delta tables | Keeps source data as received, with 3 years of history | Restricted |
| Transformations | T-SQL stored procedures | Deduplicates, standardizes and validates data, then builds the star schema | Restricted |
| Cleaned data store | Fabric Data Warehouse, silver schema | Holds validated, conformed data | Restricted |
| Curated data store | Fabric Data Warehouse, gold schema | Star schema, members' direct identifiers excluded (P2) | Confidential |
| Semantic model | Power BI semantic model, Direct Lake | Single definition of every KPI (P1) | Confidential |
| Reports and app | Power BI report and app | Daily store report before opening, weekly executive view, stock-outs | Confidential |

Data classification levels: Public • Internal • Confidential • Restricted — definitions in Section 8 (Data classification)

## 6. Runtime view

To be completed in a later version.

## 7. Deployment view

To be completed in a later version.

## 8. Crosscutting concepts
### 8.1 Data classification

| Level | Definition | Examples (Client Démo) |
|---|---|---|
| Public | Can be published without harm | Store addresses, opening hours |
| Internal | For employees only, limited harm if disclosed | Sales and stock by store, KPIs |
| Confidential | Restricted to named roles, business harm if disclosed | Margins, supplier costs and terms |
| Restricted | Personal information, harm to individuals if disclosed (Law 25) | Direct identifiers of loyalty members (name, email, phone, loyalty card number) |

A container is classified at the highest level of the data it stores, processes or transfers

### 8.2 Security enforcement

Each access rule is enforced at one defined point. A rule is never left to a layer that does not apply it, and SQL row-level security is never defined on a table read by a Direct Lake semantic model (it would force a fallback to DirectQuery, or be ignored by Direct Lake on OneLake).

| Control | Rule | Enforced in | Applies to |
|---|---|---|---|
| Access to layers | Bronze and silver restricted to the data team, gold readable by analysts | Fabric workspace roles (one workspace per layer) | All users |
| Direct identifiers | Identifiers kept in silver, visible only to the restricted role named in P2. Gold holds pseudonymized keys only | Silver workspace and warehouse permissions | Data team, restricted role |
| Report rows | Each store manager sees only their store, directors see all stores | Power BI semantic model, dynamic RLS on `USERPRINCIPALNAME()`, fixed identity connection | Report readers |
| SQL access to gold | Read access granted on gold schemas or views only, never on silver | Warehouse permissions (GRANT) | Analysts |
| SQL rows (if required) | Same rule as report rows | Secure views over gold tables, never RLS on the tables themselves | Analysts querying in SQL |
| Security mapping | One table (links each user to its authorized stores) feeds both the semantic model RLS and the secure views | Gold warehouse. The nightly pipeline reads Entra ID group membership (one group per store, one per cross-store role, maintained by Infrastructure) through Microsoft Graph into bronze, then a stored procedure rebuilds the table | — |

See P2 (section 4) and QR7 (section 10) for the rule itself.

## 9. Architecture decisions

| ADR | Decision | Status | Date |
|---|---|---|---|
| [ADR-001](adr/ADR-001-transformation-engine.md) | Transformation engine for the silver and gold layers | Accepted | 2026-11-29
| [ADR-002](adr/ADR-002-capacity-and-licensing.md) | Capacity size and Power BI licensing model | Accepted | 2026-11-29


## 10. Quality requirements

| # | Pillar | Scenario | Measure | Measured by |
|---|---|---|---|---|
| QR1 | Performance efficiency | A user opens a report page on a mobile phone or desktop, for any period up to 36 months, with up to 55 concurrent users | All visuals on the page rendered within 3 s (from page open to last visual rendered) for 98% of page loads over each month | Report performance telemetry before each report release and usage telemetry (page load duration per view) |
| QR2 | Performance efficiency | A user changes a filter on a report page, under the same conditions as QR1 | All visuals refreshed within 3 s (from filter selection to last visual refreshed) for 98% of filter changes over each month | Report performance telemetry before each report release and monthly scripted performance test log |
| QR3 | Reliability | On a store opening day, the nightly load brings in the previous day's sales and stock data | Previous day's data loaded in store reports before 8:00 am ET for all in-scope stores on 98% of store opening days over each quarter | Nightly load log (one row per run and store: start/end time, latest business date, rows received vs expected) |
| QR4 | Operational excellence | The nightly load fails, or has not completed by 7:00 am ET | Data team - operations alerted within 15 min for 100% of cases | Nightly load log vs Alert history |
| QR5 | Usability | A store manager opens the daily report on a mobile phone (375 px wide screen) | 100% of KPIs readable (≥ 9 px) without horizontal scrolling or zooming, vertical scrolling allowed | Mobile layout test checklist on a 375 px screen at each report release |
| QR6 | Usability | A store manager changes the store and date filters on the mobile report | • 100% of filters meet the minimum touch target size (44 × 44 px)<br>• Store and date changed in ≤ 3 taps from anywhere on the report | Mobile layout test checklist (target sizes and tap count), at each report release |
| QR7 | Security | A store manager, director or analyst queries or exports sales that include loyalty purchases | 0 direct identifiers (name, email, phone, loyalty card number) returned outside the Data Team | Access test log (one query and one export test per role) at each release |
| QR8 | Security | Any user or process reads the loyalty tables | 100% of reads logged with user and timestamp. Logs kept 12 months | Audit log
| QR9 | Security | Direct identifiers from loyalty data are exposed outside the authorized roles (report, export or shared file) | • Privacy officer alerted within 1 h of detection<br>• Exposure removed within 4 h<br>• Risk of serious injury to the individuals concerned assessed within 24 h<br>• If the risk of serious injury is confirmed: Québec's privacy regulator (CAI) and the individuals concerned notified promptly, target within 72 h of the assessment<br>• 100% of incidents recorded in the incident register | Incident register (detection, alert, removal, assessment and notification timestamps) |
| QR10 | Reliability | An analyst queries any day of the last 36 months | 100% of days present | Daily data completeness check log (business dates present vs expected over 36 months) |
| QR11 | Cost optimization | The platform runs at its normal monthly volume | • Fabric cost within the monthly share of the approved annual budget, 12 months out of 12<br>• Alert sent when cost reaches 80% of that monthly share | Monthly cost report vs budget, and alert history |

## 11. Risks and technical debt

| # | Risk or technical debt | Probability | Impact | Mitigation | Owner |
|---|---|---|---|---|---|
| R1 | CRM integration protocol unknown (assumption in section 3). Loyalty data could be late or need a different ingestion pattern | Medium | High | Confirm the protocol with the CRM vendor during discovery. Plan a file export fallback | Solution architect |
| R2 | F8 sizing not validated (pilot only). The capacity could be undersized and throttle reports or nightly loads | Medium | Medium | Pay-as-you-go for the first 3 months, load measured with Capacity Metrics, reservation only after validation (ADR-002) | Data platform lead |
| R3 | On-premises data gateway hosted by the client's IT. A gateway outage stops the ERP load and breaks QR3 | Medium | High | Gateway cluster with 2 nodes, alert on gateway status, support agreement with client IT | Client IT infrastructure manager |
| R4 | Saved hours not reallocated. Benefits in 13.3 would not be realized (at 50% reallocation, payback rises to about 5 years) | Medium | High | Business commitment on time reallocation before go-live. Compilation time measured at 3 and 6 months (13.3) | Business sponsor |
| R5 | Purview Audit (Standard) keeps audit logs for 180 days, QR8 requires 12 months | High | Medium | Audit (Premium) retention policy (licensing to confirm) or export of audit logs to client storage through the Office 365 Management Activity API | Security and compliance officer |
| R6 | Row-level security depends on Entra ID groups maintained by Infrastructure (8.2). A missing or outdated membership gives a wrong access | Medium | High | Data quality checks in the nightly load (store without manager, unknown user), quarterly access review, joiner and mover process agreed with Infrastructure | Infrastructure manager |
| R7 | Existing Power BI Pro licenses unknown. The annual run cost could be overstated by 12,312 | Medium | Medium | Confirm the Microsoft agreement content before budget approval | Budget owner |
| R8 | Technical debt: transformations written in T-SQL are tied to the Fabric warehouse (ADR-001) | Low | Medium | Logic kept in versioned SQL scripts, decision documented in ADR-001, revisited if the platform changes | Data team lead |

## 12. Glossary

| Term | Definition |
|---|---|
| CAI | Commission d'accès à l'information du Québec, the regulator to notify of any confidentiality incident that presents a risk of serious injury (Law 25) |
| CRM | Customer relationship management system. Here, the existing system that holds loyalty members' data |
| Direct identifier | Data that identifies a loyalty member on its own: name, email, phone or loyalty card number |
| Store opening day | Any day the stores are open, weekends included (assumption to be confirmed) |

## 13. Cost estimate and business case

> Prices checked on 2026-11-29 (Canada Central, CAD, list prices) — sources: Microsoft Fabric pricing page, Power BI pricing page. All costs expressed in CAD. Estimate, not a quote.

### 13.1 Cost basis

#### 13.1.1 Cost drivers and assumptions

| Driver | Value | Source / assumption |
|---|---|---|
| Report readers | 49 | Case: 40 store managers, 5 directors, 4 supply planners |
| Authors | 5 | Case: 3 data team + 2 analysts publishing their own reports |
| Capacity size | F8 | Pilot sizing (fictitious), to be revalidated in M6 with Capacity Metrics |
| Capacity hours per month | 730 | Case: capacity runs 24/7 (nightly load, daytime reports), no pause |
| OneLake storage | 50 GB | Case: estimate for 3 years of history |
| Existing Power BI Pro licenses | 0 | Assumption: not included in current Microsoft agreement (unknown, to confirm with client) |

#### 13.1.2 Unit prices

| Item | Unit price | Unit | Source |
|---|---|---|---|
| F8 capacity, pay-as-you-go | 2.247 | per hour (8 CU × 0.2809) | Microsoft Fabric pricing page |
| F8 capacity, 1-year reservation | 975.139 | per month | Microsoft Fabric pricing page |
| F64 capacity, 1-year reservation | 7,801.107 | per month | Microsoft Fabric pricing page |
| OneLake storage, hot tier | 0.0351 | per GB per month | Microsoft Fabric pricing page |
| Power BI Pro | 19.00 | per user per month | Power BI pricing page (Canada) |

### 13.2 Annual run cost (CAD)

| Cost item | A: F8 pay-as-you-go + Pro | B: F8 reserved + Pro | C: F64 reserved, free viewers | Formula |
|---|---|---|---|---|
| Capacity | 19,683.72 | 11,701.67 | 93,613.28 | • A: hourly price × capacity hours (730) × 12<br>• B, C: reserved monthly price × 12 |
| Power BI licenses | 12,312.00 | 12,312.00 | 1,140.00 | (Users needing Pro − existing Pro licenses) × Pro price × 12<br>• A, B: 49 readers + 5 authors = 54<br>• C: 5 authors |
| OneLake storage | 21.06 | 21.06 | 21.06 | Storage (50 GB, hot tier: data read daily) × price per GB per month × 12 |
| Operations (0.4 FTE) | 40,000.00 | 40,000.00 | 40,000.00 | Assumption (case) |
| **Total per year** | **72,016.78** | **64,034.73** | **134,774.34** | Sum of the rows above |
| Cost per report reader per month | 122.48 | 108.90 | 229.21 | Total ÷ readers (49) ÷ 12 |

*Drivers in 13.1.1, unit prices in 13.1.2.*

*One-off costs: implementation 180,000 (fixed-price quote, fictitious) + training 10,000. Not included in the annual run cost (see the 3-year TCO in 13.3).*

**Range (option B):** 51,700 – 75,700 per year. Low: Pro licenses already included in the Microsoft agreement (−12,312). High: capacity resized to F16 reserved (+11,702)

**Confidence:** medium, because F8 sizing is not yet validated (M6) and Pro licensing in the current Microsoft agreement is unknown. Prices are list prices checked on 2026-11-29 and may change, review before any budget commitment

### 13.3 Business case (one page)

**Problem or opportunity:** Management has no consolidated view of sales and supply performance. Each day, 40 store managers compile the previous day's figures by hand (till exports + Excel), and 4 supply planners reconcile ERP stock with sales every week. The current reporting module (10,000 per year) produces no shared, trusted figures.

**Options:**
- Status quo (Excel reports)
- Option B: Fabric F8 reserved + Power BI Pro (cheapest option in 13.2, options A and C rejected, see ADR-XXX)

**Costs (3-year TCO):** 382,104 = one-off costs 190,000 (implementation 180,000 + training 10,000) + 3 × annual run cost 64,035 (13.2, option B)

**Quantified benefits (per year):** 192,400
- Store managers: 40 × 0.25 h × 360 days × 40 $/h = 144,000
- Supply planners: 4 × 4 h × 48 weeks × 50 $/h = 38,400
- Retired reporting module: 10,000

**ROI (3 years) and payback period:**
- ROI = (3 × 192,400 − 382,104) ÷ 382,104 ≈ **51%**
- Payback = 190,000 ÷ (192,400 − 64,035) ≈ **1.5 years (about 18 months)**

**Unquantified benefits:**
- Fewer lost sales through better stock-out tracking (no validated figure from finance)
- A single trusted version of the figures for managers and directors
- Governed access to personal data (Law 25)
- A platform reusable for further use cases

**Main risks:**
- Saved hours are only a real gain if the time is reallocated. At 50% of hours actually reallocated, payback rises to about 5 years and the 3-year ROI drops to about −20%. This is the main sensitivity of the case
- F8 sizing is not validated (pilot only, M6). A move to F16 would add about 11,700 per year (13.2 range)
- Existing Pro licenses are unknown. If already included in the Microsoft agreement, the annual cost drops by 12,312
- See the risk register (section 11) for the gateway hosted by the client's IT (QR3) and the CRM protocol

**Recommendation:** **Go** for option B, with the capacity on pay-as-you-go for the first 3 months until F8 sizing is confirmed, then a 1-year reservation (extra cost about 2,000)

**Confidence:** **medium**, because costs are well bounded but benefits rely on time reallocation that the business must commit to.

**Success indicators (measured after go-live):**
- QR3 met: data available on time on at least 98% of store opening days (section 10)
- Store managers' daily compilation time: from 15 min to under 2 min, measured by a survey at 3 and 6 months
- Supply planners' weekly reconciliation time: from 4 h to under 1 h
- Adoption: at least 45 of the 49 readers open the reports each month (usage metrics)
- Legacy reporting module retired within 6 months of go-live
