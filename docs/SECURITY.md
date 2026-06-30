# Security

## Security Posture

This project handles paper metadata, local documents, generated notes, and repository configuration. Treat local source files and credentials carefully even during early prototyping.

## Data Rules

- Do not commit raw PDFs by default.
- Do not commit private notes, credentials, API keys, or paid-access paper text.
- Keep secrets out of source control.
- Prefer links, DOIs, abstracts, and metadata before storing large local files.
- Keep generated analysis under `analysis/` and raw source files under `papers/`.

## Threat Model Checklist

Consider whether an attacker can observe:

- Private repository contents.
- Local paper filenames.
- Retrieval history.
- Access patterns.
- Metadata fields.
- Logs.
- Error messages.
- Generated topic candidates before review.

## Compliance Notes

Do not assume that public links grant redistribution rights. Many papers are copyrighted or license-restricted, so raw PDFs should stay local unless redistribution rights are clear.

## Secure Development Rules

- Keep dependencies reviewed and pinned once executable code exists.
- Prefer explicit allowlists for file types and workflow actions.
- Avoid automatic download behavior that stores full text without user intent.
- Record source URLs and retrieval status without copying unnecessary paper content.
- Review any feature that uploads local PDFs or exports large derived corpora.
