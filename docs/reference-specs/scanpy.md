# Scanpy Reference Spec

## Scope

Scanpy is the reference preprocessing framework for filtered 10x RNA expression matrices.

Use the Scanpy PBMC3k tutorial as a reference pattern for reading, quality control, normalization, log transformation, highly variable gene selection, scaling, PCA, neighbor graph construction, clustering, and marker-gene exploration.

This reference does not mean the app is only for PBMC3k. The local input type remains `10x_filtered_data`, and `pbmc_3k` is only an example fixture for a filtered 10x Gene x Cell RNA expression matrix.

## Reference Source

- Scanpy tutorial: https://scanpy-tutorials.readthedocs.io/en/latest/pbmc3k.html
- Canonical Scanpy docs page linked by the tutorial: https://scanpy.readthedocs.io/

## Adopted Parts

Adopt these parts as preprocessing reference behavior:

- Read a 10x matrix directory into an AnnData object with `scanpy.read_10x_mtx`.
- Treat cells as observations and genes as variables after loading.
- Make variable names unique when gene symbols are used.
- Filter cells with too few detected genes.
- Filter genes detected in too few cells.
- Mark mitochondrial genes by `MT-` prefix for human data.
- Compute QC metrics including genes detected, total counts, and mitochondrial count percentage.
- Filter low-quality cells using gene-count and mitochondrial-percentage thresholds.
- Preserve raw count values in a counts layer before normalization.
- Normalize total counts per cell to a target library size.
- Apply `log1p`.
- Select highly variable genes from the counts layer when needed.
- Scale/regress values only as a downstream analysis representation, not as the sole preserved source.

## Not Adopted By Default

Do not treat these Scanpy tutorial steps as mandatory preprocessing outputs for encrypted workflows:

- UMAP embedding.
- Leiden clustering.
- Marker-gene ranking.
- Cell type annotation.
- Plot generation.
- Writing a final `.h5ad` result as the only canonical output.

Those steps may be useful exploratory analysis references, but they are not the default input-to-HE preprocessing contract.

## Local Mapping

For `docs/input-data/10x_filtered_data/10x-filtered_data.md`:

- `matrix.mtx` maps to the raw count matrix loaded into AnnData.
- `genes.tsv` or `features.tsv` maps to `adata.var`.
- `barcodes.tsv` maps to `adata.obs`.
- Gene x Cell source matrix becomes AnnData's Cell x Gene representation after loading.

The local preprocessing contract is owned by:

```text
docs/input-data/10x_filtered_data/preprocessing.md
```

## Reference Thresholds

The PBMC3k tutorial uses these example thresholds:

- Minimum genes per cell: `200`.
- Minimum cells per gene: `3`.
- Keep cells with `n_genes_by_counts > 200`.
- Keep cells with `n_genes_by_counts < 2500`.
- Keep cells with `pct_counts_mt < 5`.
- Normalize total counts per cell to `10000`.
- Select `2000` highly variable genes with Seurat v3-style settings.
- Scale values with clipping at `max_value = 10`.

These are defaults for the `pbmc_3k` reference fixture, not universal biological truth. Any production dataset should record thresholds as explicit preprocessing parameters.

## HE Relevance

Scanpy preprocessing can produce derived artifacts that are suitable candidates for TenSEAL encryption:

- Selected-gene pseudobulk vectors.
- Summary statistic vectors.
- Narrow selected-gene cell-level matrices after privacy review.
- Highly variable gene feature sets used to define a reduced feature space.

The full source Gene x Cell matrix should still remain inside the trusted boundary.
