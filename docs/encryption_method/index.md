# Encryption Method Specs

This directory defines encryption methods used by the project.

Encryption method specs are the source of truth for how plaintext derived artifacts become ciphertext inputs, which HE scheme is used, what key material exists, what metadata may leave the trusted boundary, and what limitations must be surfaced before computation.

Each spec should define:

- Library and HE scheme.
- Supported plaintext artifact types.
- Encoding strategy.
- Key material and ownership.
- Encryption and decryption boundary.
- Computation operations allowed on ciphertext.
- Precision and parameter expectations.
- Metadata that may accompany ciphertext.
- Data that must not leave the trusted boundary.
- Out-of-scope workloads.

## Current Specs

- `tenseal.md`: default TenSEAL-based encryption method for derived numeric vectors from validated input data.
