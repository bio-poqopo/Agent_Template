# Core Beliefs

## Privacy Must Be Designed Into The Workflow

Homomorphic encryption is useful only when the surrounding workflow protects data before and after encrypted computation. Encoding, metadata handling, decryption, reporting, and audit logs can all leak sensitive information if they are treated casually.

## Correctness Comes Before Novelty

Encrypted computation can make ordinary numerical mistakes harder to see. Every encrypted path should have a plaintext-equivalent path, deterministic fixtures, and accuracy or precision thresholds.

## Healthcare Claims Need Humility

The system should distinguish between research analytics, operational decision support, and clinical interpretation. Clinical language must be conservative, evidence-linked, and reviewed.

## Genetics Data Is Deeply Identifying

Genomic data should be treated as persistently sensitive even when direct identifiers are removed. De-identification alone is not enough to assume low risk.

## Good Defaults Matter

Agents should bias toward synthetic data, minimal logging, explicit parameters, reviewed dependencies, and simple deployment paths.

