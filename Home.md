# FRWSS — Project Wiki

**Financial Reconciliation and Workflow Support System** · Group A · University of Peradeniya

FRWSS is an academic reconciliation and workflow platform. It matches financial records, routes exceptions through a controlled review process, and maintains a tamper-evident audit chain. Payments and refunds are simulated; the application does not move real funds.

## Start here

- [Live interactive demo](https://frwss-demo.onrender.com/): select **Try Interactive Demo** to explore the synthetic dataset without credentials.
- [Project README](https://github.com/Prabuddha-B/financial-reconciliation-workflow-system/blob/main/README.md): installation, modules, roles, testing and contributors.
- [Deployment guide](https://github.com/Prabuddha-B/financial-reconciliation-workflow-system/blob/main/DEPLOYMENT.md): Docker, Render Free and Neon PostgreSQL setup.
- [Demo access guide](https://github.com/Prabuddha-B/financial-reconciliation-workflow-system/blob/main/DEMO.md): permitted operations and restrictions.
- [Releases](https://github.com/Prabuddha-B/financial-reconciliation-workflow-system/releases): versioned capstone releases.

## Architecture

The Java 21 Spring Boot application renders Thymeleaf views, applies Spring Security authorization, and separates controllers, services, repositories and PostgreSQL persistence. Reconciliation, workflow and SHA-256 hash-chained audit services provide the core functionality. CI uses isolated H2 and PostgreSQL test databases, never the live Neon database.

## Demonstration walkthrough

1. Open the live demo and sign in using interactive demo access.
2. Explore the Dashboard and sample ingestion files. Upload synthetic data only.
3. Review exact, partial and one-to-many reconciliation results and orphan records.
4. Explore workflow, audit logs, tax estimates, simulated payments and reports.
5. From Administration, open User Management and Tax Configurations; guest access is view-only.
6. Open **Meet the Team** in the footer for the cinematic contributor presentation.

The four evaluator roles retain their existing permissions. The demo account has a restricted session and cannot administer accounts, approve protected workflows or modify tax settings.

## Release and maintenance

Target final capstone version: **v1.0.0**. Feature development is frozen following final verification. Critical defects or security corrections may be handled through a reviewed patch release; do not introduce unrelated features. The repository remains available for evaluation and is not archived.

## Hosting and limitations

The live service uses Render Free and a separate synthetic Neon database branch. Idle services may take time to wake. Free service and database quotas apply. Do not upload confidential records or use the application for real financial transactions.

## Team

Navindu Rajamanthri · Prabuddha Bandara · Sandaru Ruvishan · Nikhila Eranda


## Live application screenshots

### Login and interactive demo access

<img width="609" height="707" alt="clipboard" src="https://github.com/user-attachments/assets/ff691307-6d58-49d3-8b67-23c0f4ff3d98" />


### Cinematic team presentation

<img width="624" height="725" alt="clipboard" src="https://github.com/user-attachments/assets/22f2c760-c8af-4866-9796-10e23f0823b9" />
