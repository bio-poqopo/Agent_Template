# 10x Filtered Data Preprocessing

## Scope

This spec defines preprocessing for filtered 10x RNA expression matrices that match the `10x_filtered_data` input contract.

The default reference fixture is `pbmc_3k`, but this spec is for RNA expression matrices with the same Gene x Cell structure. Do not interpret `pbmc_3k` as the only supported dataset.

Reference input contract:

```text
docs/input-data/10x_filtered_data/10x-filtered_data.md
```

Reference method:

```text
docs/reference-specs/scanpy.md
```

## Goal

Convert a validated Gene x Cell UMI count matrix into auditable derived artifacts that can be inspected, compared against a plaintext reference path, and optionally encrypted with TenSEAL.

Preprocessing must preserve the distinction between:

- Raw UMI counts.
- QC-filtered counts.
- Normalized/log-transformed values.
- Scaled or regressed analysis representations.
- Derived artifacts selected for HE encryption.

## Input

Required source:

- A validated `10x_filtered_data` dataset.

Expected matrix meaning:

- Rows before Scanpy loading: genes.
- Columns before Scanpy loading: cells.
- Values: UMI counts.

After loading with Scanpy, the AnnData convention is:

- `adata.obs`: cells.
- `adata.var`: genes.
- `adata.X`: Cell x Gene matrix representation.

## Scanpy Reference Steps

The default preprocessing sequence follows the Scanpy PBMC3k tutorial pattern:

1. Read the 10x matrix.
   - Use `scanpy.read_10x_mtx`.
   - For legacy `genes.tsv`, map gene IDs and gene symbols correctly.
   - Make gene symbols unique if they are used as variable names.

2. Basic filtering.
   - Filter cells with fewer than `200` detected genes.
   - Filter genes detected in fewer than `3` cells.

3. Mitochondrial QC.
   - For human gene symbols, mark mitochondrial genes with prefix `MT-`.
   - Compute QC metrics including total counts, genes by counts, mitochondrial counts, and mitochondrial percentage.

4. Cell QC filtering.
   - Default `pbmc_3k` reference thresholds:
     - `n_genes_by_counts > 200`
     - `n_genes_by_counts < 2500`
     - `pct_counts_mt < 5`
   - Store thresholds as preprocessing parameters.

5. Preserve count layer.
   - Copy filtered raw counts into a counts layer before normalization.

6. Normalize and transform.
   - Normalize total counts per cell to `10000`.
   - Apply `log1p`.

7. Highly variable gene selection.
   - Use counts layer for HVG selection.
   - Default reference settings:
     - `n_top_genes = 2000`
     - `min_mean = 0.0125`
     - `max_mean = 3`
     - `min_disp = 0.5`
     - `flavor = seurat_v3`

8. Optional analysis representation.
   - Regress out `total_counts` and `pct_counts_mt` only when needed for downstream analysis.
   - Scale with `max_value = 10` only as an analysis representation.

PCA, neighbors, UMAP, Leiden clustering, and marker-gene ranking are reference analysis steps, not required preprocessing outputs for HE.

## Outputs

Preprocessing should produce a manifest with:

- Source dataset ID.
- Preprocessing run ID.
- Reference method: `scanpy`.
- Scanpy version.
- Input matrix dimensions before filtering.
- Matrix dimensions after filtering.
- QC thresholds.
- Normalization target.
- Log transform flag.
- HVG method and parameters.
- Number of selected HVGs.
- Derived artifact IDs.

Allowed derived artifacts:

- `qc_metrics`: per-cell and per-gene QC summaries.
- `filtered_counts_layer`: QC-filtered raw count matrix retained inside trusted boundary.
- `normalized_log1p_matrix`: normalized/log-transformed representation retained inside trusted boundary.
- `hvg_gene_set`: selected gene IDs and selection metadata.
- `selected_gene_summary_vector`: summary statistics over approved genes.
- `selected_gene_pseudobulk_vector`: aggregate expression vector for approved genes.
- `selected_gene_cell_matrix`: narrow Cell x Gene matrix, only after privacy review.

## HE Encryption Handoff

Default HE target:

```text
selected_gene_pseudobulk_vector
```

Alternative HE targets:

- `selected_gene_summary_vector`
- `selected_gene_cell_matrix`, only with explicit privacy review

Do not encrypt or send these as the default first workflow:

- Full raw Gene x Cell matrix.
- Full normalized Cell x Gene matrix.
- Full barcode list.
- Full AnnData object.
- Clustering labels tied to full barcode identity unless reviewed.

Every HE handoff must include:

- `source_dataset_id`.
- `preprocessing_run_id`.
- `artifact_id`.
- `feature_space`.
- `sample_axis`.
- `value_type`.
- `transform`.
- `shape`.
- `encoding`.
- `privacy_level`.

## Naming

Use `pbmc_3k` only as a reference fixture name.

Use `10x_filtered_data` for the input type.

Use `rna_expression_matrix` when describing the general data class.

This prevents the preprocessing contract from sounding like it only applies to one PBMC3k archive.

## Out Of Scope

- Treating Scanpy plots as required app outputs.
- Cell type annotation.
- Marker-gene claims.
- Differential expression claims.
- Clinical interpretation.
- HE encryption of the full source matrix.

## References

- Scanpy PBMC3k preprocessing tutorial: https://scanpy-tutorials.readthedocs.io/en/latest/pbmc3k.html
