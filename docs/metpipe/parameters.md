# Parameters

All processing settings are stored in `config.yml`. The `prep_yaml` module generates this file in the result folder. It derives the settings from the raw data subfolder name (`MATRIX_ASSAY_ANALYSIS`, e.g. `PL_LIPS_PASEF`), the method configuration for that assay, and the sample names it detects. All workflows (standardized, non-standardized and batch processing) read the same file.

**When to edit `config.yml`:**

- **All workflows:** always check the [post-processing parameters](#post-processing) before running. Make sure the filters, imputation, normalization and the sample types to keep fit your study design.
- **Non-standardized workflow:** you may also need to adjust settings such as QC sample types or library paths.
- **Re-running downstream processing:** edit the post-processing parameters, then run the workflow again.

Parameters marked *auto* are filled in by `prep_yaml` from your data or the method configuration. They normally don't need editing. The sections below follow the order of `config.yml`.

---

## Input and output paths

| Parameter | Description | Default |
|-----------|-------------|---------|
| `path_raw` | Raw data subfolder containing `pos/` and `neg/` (and `pan/` for OPSFDDA methods) with `.d`, `.mzML` or `.raw` files | from `--raw` |
| `path_result` | Result folder. All outputs and `config.yml` are written here. | *auto* |

## Preprocessing in MZmine

| Parameter | Description | Default |
|-----------|-------------|---------|
| `mzmine_params` | MZmine batch parameter template (`.mzbatch`) for the assay and method | *auto*, from the method configuration |
| `mzmine_threads` | Number of threads MZmine uses | `-threads 10` |
| `mzmine_memory` | MZmine memory setting | `-memory none` |
| `mzmine_user` | MZmine user credential file (`.mzuser`) | *auto*, from `parameters/` in the workflow folder |

!!! warning "Important: use your own MZmine user file"

    The default `mzmine_user` points to a shared credential file in the workflow folder. Change it to your own `.mzuser` file. You can either:

    - pass it when preparing the workflow with `--mzmine-user "/mnt/e/path/to/your_name.mzuser"`, or
    - edit `mzmine_user` in the generated `config.yml` before running the workflow.

    As with other paths, the path inside the Docker container must start with `/mnt/` and use forward slashes.

The detailed MZmine settings are stored in the `mzmine_parameters_pos/neg.mzbatch` files in the result folder, not in `config.yml`. To change them, see *Re-run workflow* in [Modules](modules.md).

## Libraries used for preprocessing

| Parameter | Description | Default |
|-----------|-------------|---------|
| `path_lib_istd_pos` / `path_lib_istd_neg` | In-house library including internal standards (positive / negative mode) | *auto*, from the method configuration |
| `path_spectral_lib` | Spectral libraries. Can be a list of several libraries. | *auto*, from the method configuration |

---

## Post-processing

### Filtering

**`mean.filter`**: mean intensity filters. Each rule reads *factor × mean(sample type A) operator mean(sample type B or value)*. A feature is kept only if it passes all rules. The default rules keep features where 2 × mean intensity in BL < mean intensity in PO, **and** the mean intensity in study samples is > 500.

```yaml
mean.filter:
- - '2'
  - BL
  - <
  - PO
- - '1'
  - Sample
  - '>'
  - '500'
```

**`rsd.filter`**: RSD filter. By default, a feature is kept when its RSD in PO samples is below 30%.

```yaml
rsd.filter:
- - '1'
  - PO
  - <
  - '0.3'
```

**`dilution.filter`**: dilution series filter. It takes the sample types in the dilution series, their concentration levels, the minimum correlation and the correlation method. A feature is kept when its correlation across the dilution series is greater than `min.cor`. This filter is set only when a dilution series is detected (sample type `PO25` is present). Otherwise it is left empty and no dilution filtering is done.

```yaml
dilution.filter:
  dilution.types:
  - PO1205
  - PO25
  - PO50
  - PO100
  - PO200
  levels:
  - 12.5
  - 25.0
  - 50.0
  - 100.0
  - 200.0
  min.cor: 0.7
  method: spearman
```

**`rt.range`**: retention time range to keep, in minutes.

```yaml
rt.range:
- 0
- 30
```

**Missing values, outliers and duplicates:**

| Parameter | Description | Default |
|-----------|-------------|---------|
| `filter_by_missing_feature_pct` | Maximum percentage of missing values allowed in a feature, counted across the sample types in `filter_by_missing_sample_type` | `50` |
| `filter_by_missing_sample_type` | Sample types used for missing value filtering | `Sample` |
| `outliers.sample` | Names of samples to treat as outliers and remove, e.g. `BL_1_3`, `PO_1_1` | empty |
| `outliers.is.pos` / `outliers.is.neg` | Names of internal standards to exclude (positive / negative mode) | empty |
| `clean.po.sample.to.use` | Sample types used to clean duplicate features | `PO` |

```yaml
outliers.sample:
- BL_1_3
- PO_1_1
```

### Imputation

| Parameter | Description | Default |
|-----------|-------------|---------|
| `impute.method.sample` | Imputation method for missing values in samples. Options: `HF`, `LoD`, `median`, `min`, `mean`, `knn` | `HF` |
| `impute.method.is` | Imputation method for missing values in internal standards | `HF` |

### Normalization

| Parameter | Description | Default |
|-----------|-------------|---------|
| `norm.po.sample.to.use` | Sample types used for normalization | `PO` |
| `norm.method` | Normalization methods to apply and compare. Options: `bestis`, `low_cv`, `median`, `sum`, `pqn`, `loess`, `combat`, `limma` | `bestis`, `low_cv`, `sum`, `median` |
| `sample.type.keep` | Sample types kept for further analysis after normalization | `Sample`, `PO`, `NIST` |

### Merge positive and negative mode data

| Parameter | Description | Default |
|-----------|-------------|---------|
| `final.norm` | Normalization method used for the final data | `bestis` |
| `final.eval.sample.to.use` | Sample types used to clean duplicate features in the final merged data | `PO` |
| `final.sample.type.keep` | Sample types kept in the final merged data | `PO`, `NIST` |

### Lipidomics

| Parameter | Description | Default |
|-----------|-------------|---------|
| `extra_processing_lip` | Run the lipidomics-specific `extra_processing_lip` module (`Y`/`N`) | *auto*: `Y` for assays `LIPS` and `LIPL`, otherwise `N` |

---

## Metadata

`prep_yaml` fills these in from the sample names, or from the metadata file passed with `--meta`.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `raw_files_pos` / `raw_files_neg` | List of raw/mzML files in positive / negative mode | *auto* |
| `meta_pos` / `meta_neg` | Metadata for positive / negative mode data, e.g. `Sample.type`, `Run.seq` | *auto* |

---

## Runtime settings

These are set by `prepare_run_workflow.R` and `prep_yaml`. They normally don't need editing.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `path_workflow` | Workflow folder containing method configurations, parameter templates and libraries | *auto* |
| `path_mzmine` | Path to the MZmine executable | *auto* |
| `path_temp` | Folder for intermediate files | *auto*: system temp folder if not given |
| `software` | Preprocessing software | `mzmine` |
| `method_name` | Name of the raw data subfolder, e.g. `PL_LIPS_PASEF` | *auto* |
| `run.pos` / `run.neg` | Whether positive / negative mode data are processed. Set to true when raw files are found in `pos/` / `neg/`. | *auto* |

## Output file paths

All are placed in `path_result` and generated automatically.

| Parameter | File |
|-----------|------|
| `mzmine_peaktable_pos` / `mzmine_peaktable_neg` | `pos/pos_full_feature_table.csv`, `neg/neg_full_feature_table.csv`: raw MZmine output |
| `path_peaktable_pos` / `path_peaktable_neg` | `peaktable_pos.xlsx`, `peaktable_neg.xlsx`: preprocessed peaktable |
| `path_peaktable_istd_pos` / `path_peaktable_istd_neg` | `peaktable_istd_pos.xlsx`, `peaktable_istd_neg.xlsx`: internal standards only |
| `rds_qc_is_pos` / `rds_qc_is_neg` | `data/QC_IS_pos.rds`, `data/QC_IS_neg.rds`: internal standard QC data |
| `rds_datalist` | `datalist.rds`: post-processed data |
| `path_datatable` | `datatable.xlsx`: final data table |

## Report figures

| Parameter | Description | Default |
|-----------|-------------|---------|
| `figure_height` | Figure height in reports (pixels) | `500` |
| `figure_width` | Figure width in reports (pixels) | `1000` |

---

## Batch processing

These parameters are used only when a large dataset is split into batches. See [Batch processing workflow](batch_processing_pipeline.md) for the full procedure.

### Split batches (`split_batches`)

| Parameter | Description | Default |
|-----------|-------------|---------|
| `overlap_by_name` | Sample names to include in every batch (overlapping samples), comma-separated | empty |
| `overlap_sample_types` | Sample types to include in every batch (overlapping samples), comma-separated | `NIST,PO,PO1205,PO25,PO50,PO100,PO200,BL,CP,PO` |
| `n_batches` | Number of batch folders (`<result>_b1` … `<result>_bN`) to merge in the merge modules. Must include the extra batch that `split_batches` creates for samples measured in only one mode, if there is one. | empty |
| `batch_assignments` | Samples assigned to each batch, written as an R list, e.g. `list(c(1:320), c(321:655))`. The numbers are positions in the list of non-overlapping samples measured in both modes (not run sequence numbers). | empty |

The final set of overlapping samples is the union of `overlap_by_name` and `overlap_sample_types`.

```yaml
overlap_by_name: ''
overlap_sample_types: 'NIST,PO,PO1205,PO25,PO50,PO100,PO200,BL,CP'
n_batches: 4
batch_assignments: 'list(c(1:320), c(321:655), c(656:991), c(992:1308))'
```

### Merge batches (`merge_batches`)

Features are matched between batches by m/z and retention time. Candidate matches are then filtered by how well they agree in the overlapping samples.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `thres_mz_ppm` | Maximum m/z difference (ppm) for matching features between batches | `3` |
| `thres_rt_min` | Maximum retention time difference (min) for matching features between batches | `0.1` |
| `thres_dup_mz_ppm` | Maximum m/z difference (ppm) for removing duplicate features within a batch | `3` |
| `thres_dup_rt_min` | Maximum retention time difference (min) for removing duplicate features within a batch | `0.1` |
| `thres_cor` | Minimum Spearman correlation of matched features across the overlapping samples | `0.7` |
| `thres_log2ratio` | Maximum absolute median log2 intensity ratio of matched features in the overlapping samples | `0.3` |
| `thres_batch_median` | Maximum absolute log2 difference between the batch-wide median intensities of matched features | `3` |
| `thres_batch_median_tie` | When several candidates match, those whose batch-median gaps are within this value (log2) of the best are treated as tied. Ties are broken by the lower overlap log2 ratio. | `0.2` |

Set `thres_cor`, `thres_log2ratio` or `thres_batch_median` to `none` to disable that filter.

### Evaluate merge (`evaluate_merge`)

| Parameter | Description | Default |
|-----------|-------------|---------|
| `flag_cor` | Flag merged features whose correlation across the overlapping samples is below this value | `0.8` |
| `flag_log2ratio` | Flag merged features whose absolute median log2 ratio between batches is above this value | `0.1` |
