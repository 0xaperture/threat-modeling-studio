# Conceptual architecture

The application is a local Python/Streamlit workspace with persistent SQLite project storage and an external AI inference service. This is a logical overview, not a deployment specification or source disclosure.

![Conceptual workflow](../assets/workflow.png)

| Layer | Responsibility |
|---|---|
| Workspace | Project creation, evidence selection, methodology configuration and reviewer disposition |
| Evidence processing | Extract text, normalize supported images and track coverage |
| Assessment | Interpret evidence, identify threats and propose framework mappings and correlated paths |
| Risk evaluation | Deterministic score normalization, heat maps and disposition-aware summaries |
| Persistence | Local project evidence, assessment history and review state |
| Reporting | Timestamped report snapshots and structured exports |

## Trust boundaries

Evidence originates outside the application and must be treated as untrusted. Selected evidence crosses the local-to-external-service boundary only when the user authorizes assessment. AI responses are unverified analytical candidates. Reviewers evaluate evidence, assumptions and control applicability before relying on findings. Exported reports may contain sensitive data and require appropriate handling.

The document-first design removes mandatory diagram rendering, browser automation and intermediate architecture approvals. Mermaid source is optional; attack path reports use ordered stages rather than a full graph engine.
