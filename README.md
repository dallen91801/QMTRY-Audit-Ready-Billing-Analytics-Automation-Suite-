# Audit-Ready Billing Analytics: Solution Design (AWS)

> **Status: solution design, not yet implemented.** This repository holds the design for an AWS-hosted billing and payment reconciliation platform: problem, requirements, reference architecture, delivery plan and controls. It contains no code or CDK stacks yet. The working analytics pattern (tested models, evidence bundles, dashboards) is in [Interoperability Analytics Engine](https://github.com/dallen91801/QMTRY-Interoperability-Analytics-Engine) and [Claims Denials Dashboard](https://github.com/dallen91801/QMTRY-Lauch-Dashboard-CLAIMS-PIPELINE-).

## 1. Problem
Finance and revenue cycle teams reconcile expected payments (based on contracts) against actual remittances by hand, in spreadsheets. Underpayments go unnoticed, variance explanations take days, and auditors receive screenshots instead of evidence.

## 2. Objectives and success metrics
| Objective | Metric | Target |
|---|---|---|
| Find underpayments | Expected vs paid variance identified per claim | 100% of remittances reconciled daily |
| Explain variances faster | Time from variance detected to explanation | < 1 business day (from ~5) |
| Audit readiness | Reports traceable to source files with immutable logs | 100% of published reports |
| Recover revenue | Underpayment dollars recovered | Baseline in phase 0; target set by sponsor |

## 3. Stakeholders
CFO or VP of revenue cycle (sponsor) · payer contracting · patient financial services · finance and reconciliation analysts · internal audit and compliance · cloud / IT security · data engineering.

## 4. Reference architecture

```mermaid
flowchart LR
  A["835 remittances<br/>and billing extracts"] --> B["S3 landing<br/>KMS, object lock"]
  B --> C["Step Functions<br/>orchestration"]
  C --> D["SQS queues<br/>with dead-letter queues"]
  D --> E["Lambda / Glue<br/>parse and normalize"]
  E --> F[("S3 curated + Glue Catalog")]
  F --> G["Athena<br/>expected vs paid"]
  G --> H["QuickSight dashboards"]
  G --> I["Variance explainer<br/>(LLM drafts narrative,<br/>analyst approves)"]
  C --> J["CloudWatch + SNS alerts"]
```

## 5. Controls
| Control | Implementation |
|---|---|
| Encryption | KMS keys for S3, DynamoDB and SQS; TLS in transit |
| Immutability | S3 Object Lock on raw files and published reports |
| Least privilege | Per-stack IAM roles; no human write access to curated data |
| Monitoring | CloudWatch alarms on queue age and dead-letter queues; SNS to on-call |
| Human in the loop | AI-generated variance explanations are drafts until an analyst approves them, and each one cites the contract term |
| HIPAA | BAA with AWS; HIPAA-eligible services only; PHI minimized in analytics layer |

## 6. Delivery plan
| Phase | Deliverables | Exit criteria | Duration |
|---|---|---|---|
| 0. Discovery | Current-state reconciliation process, contract inventory, baseline variance | Sponsor approves charter | 3 weeks |
| 1. Landing zone | Accounts, KMS, S3 with object lock, IAM, logging (infrastructure as code) | Security review passed | 3 weeks |
| 2. Ingest | 835 parsing, orchestration, queues, alerts | 30 days of remittances processed with zero unexplained drops | 5 weeks |
| 3. Reconcile | Contract rate tables, Athena variance logic, dashboards | Finance UAT sign-off on 3 payers | 5 weeks |
| 4. Explain | Variance explainer with approval workflow | Audit reviews 20 sample explanations | 4 weeks |

## 7. Risks
| Risk | Mitigation |
|---|---|
| Contract terms are incomplete or not machine-readable | Start with the top 3 payers by volume; contracting team owns the rate tables |
| AI explanations are wrong or unsupported | Analyst approval required; every explanation cites the source contract term |
| Cloud cost overrun | Budgets and alerts per account; serverless-first design |
| Audit finds gaps in lineage | Object lock and run manifests from phase 1 |
