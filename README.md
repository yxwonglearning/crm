# Low-Code Financial Solutions Platform

An ongoing development project for building configurable financial applications through reusable platform components, approval workflows and automation. Teams can define forms, data models and business rules, then use those configurations to run processes, generate documents and integrate with other systems.

## Product vision

Give business and technical teams a shared foundation for digitizing financial processes. Reusable infrastructure and low-code tools come first. Specialist engines and configured financial applications are potential extensions as their requirements become clear.

## Product objectives

- Reduce custom development for common data, workflow and document requirements.
- Make business rules, permissions and approval decisions explicit and traceable.
- Reuse configuration and integrations across multiple applications.

## Platform architecture

The four layers guide development and can evolve as requirements and implementation evidence mature.

```mermaid
graph BT
    L1["1. Core infrastructure"] --> L2["2. Low-code platform"]
    L2 --> L3["3. Financial business engines · proposed"]
    L3 --> L4["4. Configured financial solutions · proposed"]
    L2 --> L4
```

## Core platform capabilities

| Layer | Capabilities |
| --- | --- |
| Core infrastructure | Authentication, authorization, database persistence, security controls, audit and traceability, background processing, storage and integration infrastructure. |
| Low-code platform | Module and Form Builders, Formula Engine, Browser Buttons and field linkage, Approval Workflow, Automation Flow, API Connector, Dashboard Builder, Document Template Designer, PDF generation and import, OCR, permissions, organization structure, notifications and data import/export. |

## Potential financial business engines

Candidates include product configuration, financial calculations, credit scoring and decision rules, interest and repayment schedules, payment allocation, delinquency and aging, collection strategies, and transaction and ledger capabilities. Each candidate needs its own requirements, correctness criteria and implementation decision.

## Intended financial solutions

Digital customer onboarding, loan origination, credit assessment and decisioning, loan management, collections management, and financial analytics and reporting are reference use cases for evaluating the platform. Each would require separate configuration and validation.

## Technology stack

JavaScript, HTML and CSS for the web interface, Node.js and Express for the API, and MySQL with mysql2 for persistence. The document pipeline uses PDF.js, Chromium and Tesseract.js. Playwright supports browser testing.

## Current development status

The following reflects the development workspace. The public default branch may show an earlier snapshot.

| Status | Scope |
| --- | --- |
| Implemented | Authentication and permissions, configurable modules and forms, generated record views, approvals, automation, connectors, dashboards, notifications, document templates and PDF generation. |
| Partially implemented | PDF import, OCR and advanced document editing have focused test coverage. Broader compatibility, visual fidelity and manual acceptance remain in progress. |
| Planned or proposed | Integrated staging validation, finance enablement and evaluation of specialized engines and configured solutions. |
| Deferred | AI assistance, HR and payroll, and further sales-specific expansion. |
| Unverified | Production readiness, external-provider behavior and end-to-end permission parity across consumers. |

## High-level development roadmap

1. Scope staging, operations and production-readiness work alongside core platform development.
2. Complete the current document checkpoint and validate configuration, publication, intake, approval and PDF generation together. Exercise integrations and reporting in that staged workflow.
3. Assess finance enablement needs such as permission parity, maker-checker controls, effective dates, traceability and decimal correctness.
4. Stabilize execution, monitoring, replay and recovery, then evaluate whether specialist engines and financial solution configurations are justified.

See the [development roadmap](docs/product/roadmap.md) for priorities and approval checkpoints.

## Documentation

- [Product vision](docs/product/product-vision.md)
- [Platform architecture](docs/architecture/platform-architecture.md)
- [Development roadmap](docs/product/roadmap.md)

## Local development and setup

Install Node.js, npm and MySQL. From the repository root in PowerShell, install dependencies and create a local configuration file if one does not already exist.

```powershell
npm.cmd install
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

Configure your local database connection and choose local administrator credentials in `.env`. Then initialize the configured local database and start the app.

```powershell
npm.cmd run db:migrate
npm.cmd run db:seed
npm.cmd run dev
```

Open [localhost:3000](http://localhost:3000).

## Project background and learning objectives

The project began with customer and record management and grew into a broader low-code foundation. It is a practical portfolio project exploring business analysis, product management, system architecture, financial technology and low-code application development.
