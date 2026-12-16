# Analytical methodology

| Method | Role |
|---|---|
| STRIDE | Identify security threat categories |
| LINDDUN | Identify privacy threats |
| PASTA | Inform risk-centric scenarios |
| DREAD | AI-assisted threat evaluation |
| MITRE ATT&CK | Describe candidate adversary behaviors |
| NIST SP 800-53 | Identify candidate defensive controls |

## Risk scoring

Likelihood and impact are each estimated on a 1–5 ordinal scale. Raw risk = likelihood × impact. Normalized score = ceiling(raw risk × 10 / 25). Low: 1–3; medium: 4–6; high: 7–8; critical: 9–10. Missing inputs remain unscored. The overall individual-threat score is the maximum non-rejected scored finding, not an average. Attack paths have a separate maximum using independently estimated feasibility and business impact. These are application-specific ordinal indicators, not probabilities or official NIST scoring.

## Adversary attack path analysis

Correlate related findings using documented architecture relationships and explicitly stated assumptions. Describe plausible stages, prerequisites, affected assets, defensive controls and detection opportunities. ATT&CK is a behavior vocabulary, not a mandatory linear kill chain. Do not sum individual risk scores to calculate path risk. Rejected paths and paths linked to rejected findings are excluded from aggregate path risk.

## Evidence and review

Distinguish observed documentation, inference and unknowns. Candidate framework identifiers and rationales require authoritative verification. A missing documented control is not proof that the control is absent. A hypothetical path is not proof of exploitability. Record reviewer disposition and prepare a fresh report snapshot after changes.
