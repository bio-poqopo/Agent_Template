# Security

## Security Posture

This project handles concepts related to health and genetics data. Treat it as sensitive even during early prototyping.

## Data Rules

- Do not commit real PHI, real patient records, or real genomic data.
- Use synthetic fixtures by default.
- Keep secrets out of source control.
- Avoid storing raw source data in application databases unless a reviewed design explicitly requires it.
- Minimize retention of ciphertexts and derived artifacts where possible.

## Key Management

Before production use, define:

- Key owner.
- Key generation environment.
- Rotation policy.
- Revocation process.
- Backup and recovery process.
- Access approval process.
- Separation between encryption, evaluation, and decryption capabilities.

## Threat Model Checklist

Consider whether an attacker can observe:

- Ciphertext size.
- Job timing.
- Access patterns.
- Metadata fields.
- Logs.
- Error messages.
- Model or program selection.
- Decrypted result exports.

## Compliance Notes

Do not claim compliance without formal review. HIPAA, GDPR, CLIA, CAP, FDA, and institutional review requirements depend on deployment, data custody, intended use, validation, and organizational process.

## Secure Development Rules

- Keep dependencies reviewed and pinned once executable code exists.
- Prefer explicit allowlists for file types and workflow actions.
- Add tests for permission checks and sensitive-state transitions.
- Make audit events tamper-evident where practical.
- Review any feature that exports, decrypts, links, or re-identifies data.

