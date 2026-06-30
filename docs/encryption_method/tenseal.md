# TenSEAL Encryption Method

## Scope

TenSEAL is the default homomorphic encryption library for the first project workflows.

Use TenSEAL after input data has already been validated and transformed into a documented derived artifact. For `10x_filtered_data`, this means TenSEAL encrypts a selected, aggregated, or otherwise reduced numeric artifact, not the full Gene x Cell source matrix.

## Library Choice

Default library:

- Library: TenSEAL.
- Backend: Microsoft SEAL.
- Language surface: Python API first.
- Default scheme for RNA expression analytics: CKKS.
- Secondary scheme: BFV only when exact integer arithmetic is required.

TenSEAL is appropriate for early workflows because it provides Python-level encrypted vector APIs over Microsoft SEAL and supports common tensor/vector operations used in privacy-preserving analytics.

## Default Scheme

Use CKKS by default.

CKKS is the default because RNA expression workflows often need approximate real-valued operations after normalization, aggregation, scaling, similarity scoring, or model evaluation.

CKKS expectations:

- Plaintext input is numeric.
- Values are encoded as approximate fixed-point values.
- Decrypted results may contain small approximation error.
- Precision must be measured against a plaintext reference path.
- UI or reports must not present CKKS results as exact counts.

Use BFV only for workflows that require exact integer arithmetic, such as exact encrypted count aggregation, and only after a separate workload spec documents why CKKS is not appropriate.

## Supported Plaintext Artifacts

TenSEAL should receive derived artifacts shaped like:

- One-dimensional numeric vectors.
- Small two-dimensional numeric matrices that can be packed into vectors.
- Summary statistic vectors.
- Selected-gene pseudobulk vectors.
- Narrow selected-gene cell-level matrices, only after privacy review.

TenSEAL should not receive:

- Full source matrices.
- Complete 10x Gene x Cell matrices.
- Raw barcode lists.
- Raw feature tables.
- Clinical identifiers.
- Arbitrary user-uploaded tables without an input-data spec.

## Default Flow

```text
validated input data
  -> trusted preprocessing
  -> derived numeric artifact
  -> encode for TenSEAL
  -> create encryption context
  -> generate keys in data owner boundary
  -> encrypt artifact
  -> send ciphertext plus approved metadata to HE compute
  -> return encrypted result
  -> decrypt inside trusted boundary
  -> compare or report with precision metadata
```

## Context And Parameters

Each encrypted artifact must record:

- `library`: `tenseal`.
- `scheme`: `CKKS` or `BFV`.
- TenSEAL version.
- Microsoft SEAL version if available.
- Polynomial modulus degree.
- Coefficient modulus bit sizes.
- Global scale for CKKS.
- Plain artifact shape.
- Packing strategy.
- Precision target.
- Expected multiplicative depth.
- Operations allowed by the workload.
- Key IDs used for encryption, evaluation, and decryption.

Initial CKKS demo parameters may use the common TenSEAL tutorial-style shape:

```text
scheme: CKKS
poly_modulus_degree: 8192
coeff_mod_bit_sizes: [60, 40, 40, 60]
global_scale: 2^40
```

These parameters are acceptable for local demos and fixtures only. Production or research claims require workload-specific security, precision, and performance review.

## Key Material

Key ownership default:

- The data owner environment generates the TenSEAL context and secret key.
- The secret key stays inside the trusted boundary.
- The HE compute service may receive only the public context and evaluation keys needed for approved operations.
- Decryption happens only inside the trusted boundary.

Key material categories:

- Secret key: required for decryption; never sent to HE compute.
- Public key: may be used for encryption where the workflow permits.
- Galois keys: required for rotations and vector operations that need slot movement.
- Relinearization keys: required for efficient multiplication workflows.

Any serialized context sent outside the trusted boundary must be reviewed to confirm it excludes secret key material.

## Metadata Allowed With Ciphertext

The HE compute service may receive:

- Artifact ID.
- Ciphertext payload.
- Scheme name.
- Shape after preprocessing.
- Packing strategy.
- Transform name and version.
- Non-sensitive operation plan.
- Public or evaluation keys required for that plan.

The HE compute service must not receive:

- Secret key.
- Raw source input files.
- Full plaintext derived vectors.
- Barcode lists.
- Patient, donor, or subject identifiers.
- Sensitive study metadata not required for computation.

## Operations

Allowed first operations:

- Encrypted vector addition.
- Encrypted vector subtraction.
- Encrypted vector multiplication where multiplicative depth is documented.
- Encrypted vector dot product.
- Encrypted vector with plaintext scalar or plaintext vector operations when the plaintext operand is approved as non-sensitive.
- Vector-matrix multiplication when the matrix is approved as non-sensitive model or query data.

Operations requiring explicit review:

- Deep multiplication chains.
- Comparisons, sorting, thresholding, or branching.
- Cell-level encrypted computation over many cells.
- Any workflow that requires bootstrapping.
- Any workflow that combines ciphertexts from different key owners.

## Precision Contract

Every CKKS workflow must define:

- Plaintext reference computation.
- Maximum acceptable absolute error.
- Maximum acceptable relative error where meaningful.
- Rounding or clipping rules after decryption.
- Whether output is exploratory, research, operational, or clinical.

If the precision contract is missing, the workflow must remain a demo and must not present results as scientifically validated.

## 10x Filtered Data Default

For `10x_filtered_data`, the default TenSEAL target is:

```text
selected-gene pseudobulk or summary statistic vector
```

Default handling:

1. Validate the Gene x Cell source matrix.
2. Select an approved gene set.
3. Aggregate counts or compute documented summary statistics inside the trusted boundary.
4. Encode the derived vector for CKKS.
5. Encrypt the derived vector with TenSEAL.
6. Send only ciphertext and approved metadata to HE compute.

Do not encrypt and send the full `32738 genes x 2700 cells` PBMC3k reference matrix as the first workflow.

## Out Of Scope

- Production security claims without parameter review.
- Clinical use.
- Raw source data encryption as a substitute for preprocessing.
- Multi-key HE.
- Bootstrapping-heavy programs.
- Secure multi-party computation.
- Trusted execution environment designs.
- Exact integer workflows unless a BFV workload spec is added.

## References

- TenSEAL GitHub repository: https://github.com/OpenMined/TenSEAL
- TenSEAL paper: https://arxiv.org/abs/2104.03152
