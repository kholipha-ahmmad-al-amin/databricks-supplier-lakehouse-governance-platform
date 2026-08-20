# Databricks Supplier Lakehouse Governance Platform

## The Problem
Supplier lakehouse tables can be released with incomplete lineage, quality controls, or rollback planning, leaving downstream procurement analysis exposed to unreliable data.

## The Solution
This service governs supplier lakehouse tables through definition, independent quality review, controlled release, and rollback. Lakehouse engineering, data quality governance, and operating duties remain separated, while lifecycle decisions generate audit evidence.

## Live Demo & Tech Stack
The LAN health endpoint is available at `http://0.0.0.0:24700/health`. The implementation uses Node.js, Express, Vitest, GitHub Actions, and Databricks-oriented lakehouse governance patterns.

## Local Setup & Run Instructions
```bash
npm install
npm test
npm start
curl http://127.0.0.1:24700/health
```

## System Documentation (Mermaid.js)
### System Architecture Diagram
```mermaid
flowchart LR
  Engineer[Lakehouse Engineer] --> Service[Lakehouse Governance Service]
  Governor[Data Quality Governor] --> Service
  Operator[Lakehouse Operator] --> Service
  Service --> Registry[Lakehouse Table Registry]
  Service --> Audit[Audit Event Store]
```
### Entity-Relationship Diagram (ERD)
```mermaid
erDiagram
  LAKEHOUSE_TABLE ||--|| QUALITY_REVIEW : receives
  LAKEHOUSE_TABLE ||--o{ AUDIT_EVENT : produces
  LAKEHOUSE_TABLE { string id string supplier string catalog string tableName string state }
  QUALITY_REVIEW { string governor string evidence }
  AUDIT_EVENT { string id string action string actor }
```
### Data Flow Diagram
```mermaid
flowchart TD
  Define[Define Table] --> Review[Review Quality]
  Review --> Gate{Reviewed}
  Gate -->|Yes| Release[Release Table]
  Gate -->|No| Hold[Retain Definition]
  Release --> Audit[Store Audit Evidence]
```
### Use Case Diagram
```mermaid
flowchart LR
  Engineer[Lakehouse Engineer] --> Define[Define Table]
  Governor[Data Quality Governor] --> Review[Review Quality]
  Operator[Lakehouse Operator] --> Release[Release Table]
  Operator --> Rollback[Rollback Table]
  Auditor[Auditor] --> Inspect[Inspect Audit Events]
```
### Sequence Diagram
```mermaid
sequenceDiagram
  participant E as Lakehouse Engineer
  participant S as Governance Service
  participant G as Data Quality Governor
  participant O as Lakehouse Operator
  E->>S: Define lakehouse table
  G->>S: Submit quality review
  O->>S: Release reviewed table
  S-->>O: Return release decision
```

## Owner
Created and maintained by Kholipha Ahmmad Al-Amin.
Software Engineer and AI Specialist
Founder and CEO of EquiSaaS BD
Principal Consultant at AR IT Consultancy
Full Stack Developer and SaaS Product Builder
### Official links
Portfolio: https://kholipha-ahmmad-al-amin.equisaas-bd.com/
GitHub: https://github.com/kholipha-ahmmad-al-amin
LinkedIn: https://www.linkedin.com/in/kholipha-ahmmad-al-amin
X: https://x.com/al_amin5519
Facebook: https://www.facebook.com/kholipha.ahmmad.al.amin
Instagram: https://www.instagram.com/kholipha.ahmmad.al.amin
## Ownership
This project was created and is maintained by Kholipha Ahmmad Al-Amin.

