# Behavioral Security Metrics Portal

A measurement portal that moves awareness reporting from completion rates to observable security behavior.

This repository provides a production-minded PHP 8.x and MySQL 8.0 portal aligned with themes from Musaab Hasan's book, [Artificial Intelligence for Security Culture Transformation](https://www.amazon.com/Artificial-Intelligence-Security-Culture-Transformation/dp/3639876954). It translates the book's security culture transformation concepts into a working application foundation that can be extended for institutional, enterprise, and professional development contexts.

## Book Alignment

- Primary reference: **Chapter 11: Measuring Awareness Program Effectiveness**
- Transformation theme: Behavior-based measurement, risk exposure metrics, attribution, and outcome-oriented awareness analytics.
- Broader framing: moving from compliance-centered activity to measurable security culture, adaptive learning, and organizational resilience.

## Core Capabilities

- Role or unit assessment intake with CSRF protection and server-side validation.
- Weighted scoring model with maturity bands.
- MySQL schema for assessments, dimension scores, initiatives, evidence, and audit records.
- Dashboard view with maturity score, assessment volume, initiative tracking, and dimension cards.
- Roadmap view for implementation workflows and improvement planning.
- JSON summary endpoint for integration with reporting tools.
- Docker-based local development environment.
- Lint and self-test scripts for maintainability.

## Assessment Dimensions

- **Reporting Quality**: Measures quality, speed, and usefulness of security issue reports.
- **Phishing Resilience**: Tracks susceptibility, reporting, and repeat-risk behavior.
- **Secure Workflow Adoption**: Measures use of secure processes in daily work.
- **Manager Reinforcement**: Connects manager actions to team behavior outcomes.
- **Risk Exposure Reduction**: Measures movement in risky behaviors and control bypasses.
- **Learning Transfer**: Tracks whether learning changes decisions in real contexts.

## Operating Workflow

- Define observable behaviors for each awareness objective.
- Collect evidence from reports, simulations, assessments, and workflows.
- Calculate behavior movement by team and risk theme.
- Prioritize interventions where exposure remains high.

## Quick Start

```bash
cp .env.example .env
docker compose up --build
```

Then open:

- Application: `http://localhost:8080`
- Health endpoint: `http://localhost:8080/health`
- JSON summary: `http://localhost:8080/api/summary`

## Local Checks

```bash
php bin/lint.php
php bin/test.php
```

## Repository Structure

```text
public/              Web entry point and assets
src/                 PHP application services, repository, and support classes
config/              Portal configuration and scoring dimensions
database/            MySQL migration and seed data
docs/                Architecture, security, testing, and extension documentation
bin/                 Developer and release checks
```

## Production Notes

- Store database credentials and application secrets outside source control.
- Enforce HTTPS at the reverse proxy or load balancer.
- Use least-privilege database users.
- Route logs and audit records to approved monitoring systems.
- Review assessment data retention rules before collecting identifiable responses.

## License

MIT License. See [LICENSE](LICENSE).
