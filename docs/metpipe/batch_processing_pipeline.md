# Batch processing workflow

For large datasets, MZmine preprocessing of all samples at once can be slow or run out of memory. In this workflow the dataset is split into batches that are preprocessed separately, in parallel if you like. The batch peaktables are then merged back into one peaktable, and the downstream processing runs once on the merged data.

![pipeline_long](image/pipeline_long.png){ width="800" }

**How batches are merged:** a set of *overlapping samples* (typically QC samples such as PO, NIST and BL) is included in **every** batch. The pipeline matches the same feature across batches by m/z and retention time, and confirms the match with the intensities of these overlapping samples.

The examples below use the raw data folder `E:\Projects\MP001\raw\PL_LIPS_PASEF`, with the result folder `E:\Projects\MP001\peaktable\PL_LIPS_PASEF`.

---

## Step 1: Prepare the workflow

Run `prep_yaml` as in [Step 1 of the standardized workflow](standardized_pipeline.md#step-1-prepare-the-workflow). If the sample names are non-standardized, follow the [Non-standardized workflow](non_standardized_pipeline.md) instead. This creates `config.yml` for the whole dataset.

## Step 2: Define the batches in `config.yml`

Check `config.yml` as in [Step 2 of the standardized workflow](standardized_pipeline.md#step-2-check-configyml). Then set the batch parameters:

```yaml
overlap_by_name: ''
overlap_sample_types: 'NIST,PO,PO1205,PO25,PO50,PO100,PO200,BL,CP'
n_batches: 4
batch_assignments: 'list(c(1:320), c(321:655), c(656:991), c(992:1308))'
```

- **`overlap_sample_types`** and **`overlap_by_name`**: the sample types and/or individual sample names to include in every batch. The overlapping samples are the union of both.
- **`batch_assignments`**: an R list with one entry per batch. The numbers are positions in the list of all **non-overlapping samples measured in both modes**, in metadata order. They are *not* run sequence numbers. In the example, the first 320 of these samples go to batch 1, the next 335 to batch 2, and so on.
- **`n_batches`**: the number of batch folders to merge in Step 5. It is not used by the split itself, but must be set before merging (see Step 3).

See [Parameters](parameters.md#batch-processing) for all batch parameters, including the merge thresholds.

## Step 3: Split into batches

```powershell
docker run -it `
    -v E:/:/mnt/e `
    qiangao/metpipe:1.1 `
    Rscript /wd/prepare_run_workflow.R --run-module split_batches `
    --config "/mnt/e/Projects/MP001/peaktable/PL_LIPS_PASEF/config.yml"
```

This creates one subfolder per batch inside the result folder, each with its own config file:

```
PL_LIPS_PASEF/
├── config.yml
├── PL_LIPS_PASEF_b1/config_b1.yml
├── PL_LIPS_PASEF_b2/config_b2.yml
└── ...
```

Check `split_batches.html` in the result folder. It shows the number of overlapping and batch-specific samples in each batch, and warns if an index in `batch_assignments` is out of range.

Each `config_b<i>.yml` is a copy of the main `config.yml` that contains only that batch's samples. Check it, and edit it if needed, before preprocessing that batch.

!!! note "Samples measured in only one mode"

    If some samples exist only in positive mode or only in negative mode, `split_batches` puts them in an **extra batch** (e.g. `_b5` when there are 4 assigned batches). In that case, set `n_batches` in `config.yml` to include the extra batch before merging.

## Step 4: Process each batch

Run each batch from preprocessing, using that batch's config file:

```powershell
docker run -it `
    -v E:/:/mnt/e `
    qiangao/metpipe:1.1 `
    Rscript /wd/prepare_run_workflow.R --start-from preprocessing `
    --config "/mnt/e/Projects/MP001/peaktable/PL_LIPS_PASEF/PL_LIPS_PASEF_b1/config_b1.yml"
```

Repeat for `config_b2.yml`, `config_b3.yml` and so on. The batches are independent, so they can run at the same time in separate terminals if the workstation has enough memory.

The merge in Step 5 needs only the `peaktable_*.xlsx` files that each batch produces in the `convert_output` step. The later modules give a QC report per batch, which is useful for checking each batch.

## Step 5: Merge the batches

Run these from the **main** `config.yml`.

Merge the batch peaktables:

```powershell
docker run -it `
    -v E:/:/mnt/e `
    qiangao/metpipe:1.1 `
    Rscript /wd/prepare_run_workflow.R --run-module merge_batches `
    --config "/mnt/e/Projects/MP001/peaktable/PL_LIPS_PASEF/config.yml"
```

The merged `peaktable_pos/neg.xlsx` and `peaktable_istd_pos/neg.xlsx` are written to the main result folder.

Then evaluate the merge:

```powershell
docker run -it `
    -v E:/:/mnt/e `
    qiangao/metpipe:1.1 `
    Rscript /wd/prepare_run_workflow.R --run-module evaluate_merge `
    --config "/mnt/e/Projects/MP001/peaktable/PL_LIPS_PASEF/config.yml"
```

Check `evaluate_merge.html`. Features whose overlap correlation is below `flag_cor` or whose log2 ratio is above `flag_log2ratio` are flagged. If many features are flagged, adjust the merge thresholds in `config.yml` and run `merge_batches` again.

## Step 6: Run downstream processing on the merged data

Start from the internal standard QC step, which skips preprocessing and output conversion:

```powershell
docker run -it `
    -v E:/:/mnt/e `
    qiangao/metpipe:1.1 `
    Rscript /wd/prepare_run_workflow.R --start-from qc `
    --config "/mnt/e/Projects/MP001/peaktable/PL_LIPS_PASEF/config.yml"
```

This runs internal standard QC → post-processing → evaluation (→ lipidomics extra processing) on the merged peaktable. Check the results as in [Step 4 of the standardized workflow](standardized_pipeline.md#step-4-check-the-results).
