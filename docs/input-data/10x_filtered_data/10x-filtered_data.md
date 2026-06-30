# 10x Filtered Data

## Scope

This spec defines the input contract for a dataset folder named `10x_filtered_data`.

`10x_filtered_data` is a filtered 10x Genomics RNA expression matrix. The app should treat it as plaintext source data inside the data owner boundary, validate it, summarize it, and then create a smaller documented artifact for downstream HE workflows.

The app must not treat the full raw Gene x Cell matrix as the direct encrypted-computation payload.

## Folder Layout

Use this folder as the canonical home for this input-data spec and its references:

```text
docs/input-data/10x_filtered_data/
  10x-filtered_data.md
  preprocessing.md
  reference/
    pbmc3k_filtered_gene_bc_matrices.tar.gz
```

## Reference Dataset Mapping

The input type is `10x_filtered_data`, not `pbmc_3k`.

`pbmc_3k` is a named reference fixture used to demonstrate how a filtered 10x RNA expression matrix should be mapped and preprocessed. Do not hard-code preprocessing behavior to PBMC-only biology or to this one file name. Apply the same contract to filtered 10x RNA expression matrices with the same Gene x Cell structure.

Reference archive:

```text
docs/input-data/10x_filtered_data/reference/pbmc3k_filtered_gene_bc_matrices.tar.gz
```

The archive expands to the legacy 10x PBMC3k filtered matrix layout:

```text
filtered_gene_bc_matrices/
  hg19/
    matrix.mtx
    genes.tsv
    barcodes.tsv
```

Map the reference archive into the app's `10x_filtered_data` input model as follows:

| Reference path | Input role | Meaning |
| --- | --- | --- |
| `filtered_gene_bc_matrices/hg19/matrix.mtx` | `matrix` | Sparse Gene x Cell expression count matrix |
| `filtered_gene_bc_matrices/hg19/genes.tsv` | `features` | Gene identifiers and gene names aligned to matrix rows |
| `filtered_gene_bc_matrices/hg19/barcodes.tsv` | `barcodes` | Cell barcode IDs aligned to matrix columns |

The reference uses `genes.tsv`, an older 10x convention. Newer Cell Ranger outputs may use `features.tsv` or `features.tsv.gz`. For this spec, `genes.tsv` is accepted only as a gene-expression-only feature table with two columns:

- Column 1: gene ID.
- Column 2: gene name.

When `genes.tsv` is used, set feature type to `Gene Expression` for every row.

Observed reference dimensions:

| Field | Value |
| --- | --- |
| Genome/reference folder | `hg19` |
| Matrix shape | `32738 genes x 2700 cells` |
| Nonzero entries | `2286884` |
| Matrix format | Matrix Market coordinate |
| Matrix value type | Integer UMI counts, despite the Matrix Market header using `real` |

## Accepted Input Shapes

The app should accept either a direct filtered matrix directory:

```text
10x_filtered_data/
  matrix.mtx.gz
  features.tsv.gz
  barcodes.tsv.gz
```

or the uncompressed reference-style fixture:

```text
10x_filtered_data/
  matrix.mtx
  genes.tsv
  barcodes.tsv
```

Do not accept a full Cell Ranger `outs/` directory under this spec. The caller must resolve that directory to the filtered matrix directory first.

## Matrix Meaning

This is a Gene x Cell matrix.

Rows:

- Each row represents one gene or feature.
- Row order is defined by `features.tsv`, `features.tsv.gz`, or `genes.tsv`.
- Stable joins should use gene IDs, not gene names.

Columns:

- Each column represents one filtered cell barcode.
- Column order is defined by `barcodes.tsv` or `barcodes.tsv.gz`.
- Barcode IDs are cell-associated barcodes after upstream filtering.

Values:

- Each matrix value is the UMI count for one gene in one cell.
- A value of `0` means no observed UMI count for that gene-cell pair.
- Nonzero values are stored sparsely in `matrix.mtx` or `matrix.mtx.gz`.
- Values are counts, not normalized expression, not log expression, and not probabilities.

Example interpretation:

```text
matrix row i = gene ENSG... / gene name from genes.tsv
matrix column j = cell barcode from barcodes.tsv
matrix[i, j] = number of UMIs observed for that gene in that cell
```

## Preprocessing Contract

Preprocessing for this input type is defined in `docs/input-data/10x_filtered_data/preprocessing.md`.

That document owns:

- Scanpy reference mapping.
- Quality-control thresholds.
- Normalization and log transform rules.
- Highly variable gene selection.
- Derived artifacts eligible for TenSEAL encryption.

## Validation Rules

The app should validate:

- Exactly one matrix file is present: `matrix.mtx` or `matrix.mtx.gz`.
- Exactly one feature table is present: `features.tsv`, `features.tsv.gz`, `genes.tsv`, or `genes.tsv.gz`.
- Exactly one barcode table is present: `barcodes.tsv` or `barcodes.tsv.gz`.
- Matrix dimensions are positive.
- Matrix row count equals feature table row count.
- Matrix column count equals barcode table row count.
- Matrix nonzero count matches the Matrix Market header.
- Matrix coordinates are 1-based and within bounds.
- Matrix values are non-negative integer counts.
- Gene or feature IDs are present.
- Barcode IDs are present and unique.
- `genes.tsv` inputs are interpreted as `Gene Expression`.
- `features.tsv` inputs preserve their third-column feature type exactly.

Validation status:

- `valid`: structure is consistent and all features are usable as gene expression.
- `valid_with_warnings`: structure is consistent, but the app detected review conditions such as unusually large size or mixed feature types.
- `invalid`: required files are missing, dimensions mismatch, values are malformed, or barcode uniqueness fails.

Invalid datasets must not be selectable for preprocessing or HE workflows.

## Metadata To Store

Store dataset-level metadata only:

- Dataset ID.
- Display name, defaulting to `10x_filtered_data`.
- Source type: `10x_rna_expression`.
- Source state: `filtered`.
- Reference archive path, if using the bundled PBMC3k fixture.
- Resolved matrix path.
- Resolved feature table path.
- Resolved barcode table path.
- File sizes.
- File checksums.
- Genome/reference label when discoverable, such as `hg19`.
- Gene/feature count.
- Cell/barcode count.
- Nonzero count.
- Feature types and counts.
- Validation status.
- Validation errors or warnings.

Do not store:

- Complete matrix entries.
- Complete gene table contents.
- Complete barcode list contents.
- Cell-level annotations.
- Raw per-cell expression vectors.

## HE Encryption Target

The full Gene x Cell matrix should not be encrypted directly for the first workflow. It is too large, too sparse, and too close to source biological data.

Instead, preprocessing must create an explicit derived artifact, then HE encrypts that artifact.

Required HE input template:

| Field | Required | Meaning |
| --- | --- | --- |
| `artifact_id` | Yes | ID of the derived artifact to encrypt |
| `source_dataset_id` | Yes | ID of the validated `10x_filtered_data` source |
| `feature_space` | Yes | Gene IDs or aggregate feature IDs included in the artifact |
| `sample_axis` | Yes | What each vector position represents, such as cell, cluster, donor, or pseudobulk group |
| `value_type` | Yes | Count, normalized value, log-normalized value, rank, binary marker, or aggregate statistic |
| `transform` | Yes | Preprocessing transform used before encryption |
| `shape` | Yes | Vector or matrix dimensions after preprocessing |
| `encoding` | Yes | Numeric encoding strategy for HE, such as fixed-point CKKS scale |
| `privacy_level` | Yes | Whether values are cell-level, grouped, public fixture, or sensitive |

Allowed first HE targets:

1. Selected-gene pseudobulk vector
   - Aggregate counts for an approved gene set across cells or groups.
   - Encrypt the resulting numeric vector.
   - Preferred for initial HE demos because the artifact is small and auditable.

2. Cell-level selected-gene matrix
   - A narrow matrix with a reviewed gene set and filtered cell axis.
   - Encrypt only when the workflow explicitly needs cell-level computation.
   - Requires stronger privacy review because cell-level expression vectors can be identifying.

3. Summary statistics vector
   - Per-gene totals, means, detection rates, or other documented summaries.
   - Encrypt the summary vector if the compute service should not see those values.

Default first workflow:

```text
10x_filtered_data
  -> validate Gene x Cell matrix
  -> select approved gene set
  -> aggregate to pseudobulk counts or summary statistics
  -> encode numeric vector for CKKS
  -> encrypt derived vector
  -> send ciphertext and non-sensitive metadata to HE compute
```

The HE compute service may receive:

- Ciphertext derived vectors.
- Public/evaluation keys needed for computation.
- Non-sensitive artifact metadata such as shape, transform name, and parameter version.

The HE compute service must not receive:

- `matrix.mtx`
- `genes.tsv` or `features.tsv`
- `barcodes.tsv`
- Full Gene x Cell plaintext matrix.
- Full cell barcode list.
- Raw cell-level metadata.

## UI Contract

Any UI built from this spec should show:

- Dataset name.
- Source type: `10x RNA expression`.
- Source state: `filtered`.
- Reference dataset mapping when the PBMC3k archive is used.
- Matrix shape as `genes x cells`.
- Nonzero count.
- Feature table type: `genes.tsv` or `features.tsv`.
- Validation status.
- Selected HE encryption target.
- Plaintext boundary warning.

Do not show raw matrix entries by default.

## Logging Rules

Logs may include:

- Dataset ID.
- Reference archive name.
- File names.
- File sizes.
- Checksums.
- Matrix dimensions.
- Nonzero count.
- Validation status.
- Validation error codes.
- Derived artifact ID.

Logs must not include:

- Raw matrix entries.
- Full gene table contents.
- Full barcode list contents.
- Cell-level expression vectors.
- Sensitive study metadata.

## Out Of Scope

- Raw `raw_feature_bc_matrix` handling.
- Full Cell Ranger `outs/` ingestion.
- HDF5 matrix ingestion.
- AnnData, Seurat, Loom, CSV, or dense table imports.
- Cell type annotation.
- Differential expression.
- Batch correction.
- Clinical interpretation.

## References

- Local reference fixture: `docs/input-data/10x_filtered_data/reference/pbmc3k_filtered_gene_bc_matrices.tar.gz`
- 10x Genomics, Cell Ranger Feature Barcode Matrices in MEX format: https://www.10xgenomics.com/support/software/cell-ranger/latest/analysis/outputs/cr-outputs-mex-matrices
