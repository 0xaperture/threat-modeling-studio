# Threat Modeling Studio

<img src="assets/icon.png" width="160" alt="Threat Modeling Studio icon">

**Document-first cybersecurity decision support | Portfolio showcase | v1.2.1**

Threat Modeling Studio transforms architecture documentation into evidence-informed threat assessments, prioritized risks and defensive recommendations. It is designed to reduce the manual effort of threat modeling while retaining human judgment and traceability.

## Why I built it

Threat modeling should begin with understanding the system, not troubleshooting diagram syntax or manually maintaining intermediate models. My goal was to make the assessment workflow straightforward while preserving the analytical depth needed by security architects and reviewers.

**Upload → Assess → Review → Report**

## Capabilities

- Ingest PDFs, Word documents, diagrams and supported configuration files.
- AI-assisted STRIDE, LINDDUN, PASTA and DREAD analysis.
- Scenario-level candidate NIST SP 800-53 and MITRE ATT&CK mappings with rationale.
- Independent individual-threat and adversary-attack-path risk scores, with heat maps.
- Attack path correlation, prerequisites, blast radius, defensive disruption and detection opportunities.
- Evidence references, assumptions, unknowns and reviewer dispositions.
- Timestamped PDF, HTML, Markdown, CSV and JSON exports (CSV covers individual findings).

## Explore the project

| Resource | Description |
|---|---|
| [Architecture overview](docs/architecture.md) | Conceptual design and trust boundaries |
| [Risk methodology](docs/methodology.md) | Scoring, framework mapping and attack path reasoning |
| [Illustrative assessment](samples/assessment.md) | Fictional system, risk matrices and defensive findings |
| [Security and limitations](docs/security.md) | Data handling and validation boundaries |

## Project status

Version 1.2.1 is a local application prototype. Framework mappings are candidate mappings, not authoritative compliance determinations. Attack paths are hypotheses, not verified exploits. Live API and Windows end-to-end acceptance testing are not represented as completed here.

## Repository scope

This is a documentation-only portfolio. Application source code, prompts, credentials, real assessments and private architecture evidence are intentionally excluded. The sample is fictional and manually authored to illustrate the report format; it is not a live application export.

**Author:** Sonny Ayran

All rights reserved. No application source or software license is provided in this repository.
