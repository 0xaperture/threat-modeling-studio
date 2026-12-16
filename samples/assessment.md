# Sample assessment — fictional document portal

**Illustrative, manually authored sample — not a live application export.** All system details and timestamps are synthetic.

Assessment completed: 2026-12-15 18:00:00 UTC  
Report generated: 2026-12-15 18:15:00 UTC

## Executive summary

A fictional document portal uses an application identity to access a storage service. The fictional design notes do not establish the identity's permission scope, storage encryption configuration or audit coverage. The highest individual risk is **8/10 (High)**; the highest hypothetical path risk is **8/10 (High)**. These provisional scores assume sensitive documents are present.

## Evidence register

| ID | Synthetic evidence |
|---|---|
| E-01 | Fictional architecture note: portal uses a service identity to access document storage |
| E-02 | Fictional design note: permission scope and encryption settings are unspecified |
| E-03 | Fictional operations note: storage audit coverage is unspecified |

## Individual findings

| ID | Scenario | L | I | Risk | Candidate NIST SP 800-53 mapping | Evidence |
|---|---|---:|---:|---:|---|---|
| T-01 | Excessive service identity permissions | 4 | 5 | 8/10 | AC-6 Least Privilege | E-01, E-02 |
| T-02 | Inadequate protection of stored information | 3 | 5 | 6/10 | SC-28 Protection of Information at Rest | E-02 |
| T-03 | Insufficient audit coverage | 3 | 3 | 4/10 | AU-2 Event Logging; SI-4 System Monitoring | E-03 |

All findings are pending review. The notes do not prove that controls are missing.

![Individual threat heat map](../assets/threat-heatmap.png)

## Adversary attack path analysis

**AP-001 — Hypothetical unauthorized document access**  
Objective: access sensitive documents beyond authorized scope. Associated findings: T-01 and T-03. Prerequisite: compromised application identity and excessive effective permissions. Neither is verified. Candidate ATT&CK: T1078 Valid Accounts (identity misuse); T1530 Data from Cloud Storage (potential unauthorized collection). Candidate NIST controls: AC-6 to constrain privileges; SI-4 and AU-2 to support detection. Blast radius: documents accessible to the identity. Confidence: low, pending permission and audit evidence. Likelihood 4, impact 5, risk 8/10. Residual risk: unknown until controls are verified.

![Attack path heat map](../assets/path-heatmap.png)

## Prioritized defensive recommendations

1. Verify and restrict effective application identity permissions (AC-6).
2. Verify protection of stored information and applicable cryptographic requirements (SC-28).
3. Confirm audit event coverage and monitoring (AU-2, SI-4).

Framework mappings are illustrative candidates, not compliance conclusions. The assessment contains no actual organization or production data.
