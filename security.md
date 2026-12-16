# Security and limitations

- Use only authorized evidence; review organizational data handling requirements before transmitting documents to an external AI service.
- Local evidence, history and exported reports may contain sensitive information. Protect the workspace and backups; local storage does not imply encryption at rest.
- API keys are not stored in the project database according to the application design.
- Uploaded content and AI output are untrusted; prompt injection and inaccurate interpretation remain risks.
- Large evidence sets may require splitting; unreadable or unsupported evidence is reported. Coverage is not a guarantee of completeness.
- NIST and ATT&CK mappings are not catalog-validated; PASTA and DREAD are AI-assisted rather than independent formal engines.
- No claim of penetration testing, compliance certification, or verified exploitability is made.
- The public showcase contains no application source, private prompts, actual client evidence, credentials or real assessment data.

## Publication checklist

Create a new empty public repository. Upload only the showcase files. Never copy the private repository history, application archive, database, environment files or real reports. Inspect the public repository and its commit history before sharing. Public GitHub repositories can be copied or forked; documentation-only publication protects the private implementation by never publishing it.
