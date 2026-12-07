# Modules

metpipe is made up of modules that are run in a fixed order through one entry script, `prepare_run_workflow.R`, inside the Docker image. This page describes the modules, how to run all or part of the pipeline, the command-line arguments, and the output files. The step-by-step workflows are described in:

- [Standardized workflow](standardized_pipeline.md)
- [Non-standardized workflow](non_standardized_pipeline.md)
- [Batch processing workflow](batch_processing_pipeline.md)

![pipeline](image/pipeline.png){ width="800" }

---

## How the pipeline runs

Processing happens in two steps.

**1. Prepare workflow.** The pipeline reads the raw data subfolder, detects the assay, method, files and sample types, and writes all settings to `config.yml` in the result folder. See [Parameters](parameters.md) for what is in this file.

| Module | Description |
|--------|-------------|
| `prep_yaml` | Generates `config.yml` |
| `prep_meta` | Generates a metadata template (`metadata_raw.xlsx`) for data that doesn't follow the standardized sample naming |

**2. Run workflow.** The pipeline reads `config.yml` and runs these modules in order:

| # | Module | Short name | Description |
|---|--------|------------|-------------|
| 1 | `preprocessing_mzmine` | `preprocessing`, `preprocess` | Peak detection, alignment and annotation in MZmine |
| 2 | `convert_output` | `convert` | Converts the MZmine output to peaktables for downstream processing |
| 3 | `qc_istd` | `qc` | QC report of the internal standards in all samples, based on the preprocessed peaktable |
| 4 | `post_processing` | `post` | Filtering, imputation, normalization and merging of positive and negative mode data |
| 5 | `evaluation` | `eval` | Evaluation of missing value distribution, internal standard QC, normalization comparison, batch effects and annotations |
| 6 | `extra_processing_lip` | `extra` | Lipidomics-specific processing. Runs only for lipidomics assays (`LIPS`, `LIPL`). |

**Stand-alone modules** are run one at a time, only when needed. They are used for large datasets (see [Batch processing workflow](batch_processing_pipeline.md)):

| Module | Description |
|--------|-------------|
| `split_batches` | Splits the dataset into batches for parallel preprocessing |
| `merge_batches` | Merges the preprocessed peaktables of all batches |
| `evaluate_merge` | Evaluates the quality of the merged peaktable |
| `merge_batches_datatable` | Merges the final datatables of batches that were fully processed |
| `evaluate_merge_datatable` | Evaluates the quality of the merged datatable |

---

## Running modules

All modules are run with the same Docker command pattern:

```powershell
docker run -it `
    -v E:/:/mnt/e `
    qiangao/metpipe:1.1 `
    Rscript /wd/prepare_run_workflow.R <arguments>
```

`-v E:/:/mnt/e` makes the E: drive available inside the container as `/mnt/e`. All paths you pass must use this container path, with forward slashes. For example, `E:\Projects\MP001\raw\PL_LIPS_PASEF` becomes `/mnt/e/Projects/MP001/raw/PL_LIPS_PASEF`. If your data are on another drive, change the mount, e.g. `-v D:/:/mnt/d`.

There are two ways to choose which modules run:

- `--start-from <module>` runs the given module **and all modules after it** in the run workflow.
- `--run-module <module>` runs **only** the given module. Stand-alone modules and `prep_yaml` / `prep_meta` must be run this way.

Either the full module name or the short name can be used. Use only one of the two options per command.

### Command-line arguments

| Argument | Description |
|----------|-------------|
| `--raw` | Raw data subfolder, e.g. `/mnt/e/Projects/MP001/raw/PL_LIPS_PASEF`. Required for `prep_yaml` and `prep_meta`. |
| `--config` | Path to `config.yml`. Used for all modules after `prep_yaml`. |
| `--result` | Result folder. Default: the `--raw` path with `raw` replaced by `peaktable`, e.g. `/mnt/e/Projects/MP001/peaktable/PL_LIPS_PASEF` |
| `--start-from` / `--run-module` | Which modules to run (see above) |
| `--qc` | Comma-separated list of all QC sample types in the data (see [Non-standardized workflow](non_standardized_pipeline.md)) |
| `--meta` | Filled-in metadata file for data with non-standardized sample names |
| `--mzmine-user` | Your own MZmine user file (`.mzuser`). See the note in [Parameters](parameters.md#preprocessing-in-mzmine). |
| `--batch-size` | Number of samples per analytical batch (`Sample.batch` in the metadata). Default: `100` |
| `--temp` | Folder for intermediate files |
| `--software` | Preprocessing software: `mzmine` (default) or `msdialui` |

---

## Output files

All outputs are written to the result folder (`path_result` in `config.yml`).

| File | Created by | Description |
|------|------------|-------------|
| `config.yml` | `prep_yaml` | All processing parameters |
| `generate_yml_<date>.html` | `prep_yaml` | Report of the prepare step, including warnings such as a missing MZmine user file |
| `metadata_raw.xlsx` | `prep_meta` | Metadata template, with one sheet each for positive and negative mode |
| `pos/`, `neg/` | `preprocessing_mzmine` | MZmine output and the `mzmine_parameters_pos/neg.mzbatch` files used |
| `peaktable_pos/neg.xlsx` | `convert_output` | Preprocessed peaktable, before post-processing |
| `peaktable_istd_pos/neg.xlsx` | `convert_output` | Preprocessed peaktable with internal standards only |
| `qc_report.html` | `qc_istd` | QC report of the internal standards in all samples, before post-processing |
| `post_processing.html` | `post_processing` | Documentation of the filtering, imputation, normalization and merging steps |
| `datatable.xlsx` | `post_processing` | Final data table: positive and negative mode data merged, with feature annotations and database mappings |
| `evaluation.html` | `evaluation` | Missing value distribution, internal standard QC, normalization comparison, batch evaluation and annotation summary, based on the post-processed data |

Each module also writes an HTML report named after the module.

---

## Re-running the workflow

### Re-run downstream processing with new parameters

To change filtering thresholds, normalization methods or other post-processing settings:

1. Edit `config.yml` (see [Parameters](parameters.md)).
2. Re-run from post-processing:

```powershell
docker run -it `
    -v E:/:/mnt/e `
    qiangao/metpipe:1.1 `
    Rscript /wd/prepare_run_workflow.R --start-from post_processing `
    --config "/mnt/e/Projects/MP001/peaktable/PL_LIPS_PASEF/config.yml"
```

### Re-run MZmine preprocessing with new parameters

The first run saves the MZmine parameters it used as `mzmine_parameters_pos.mzbatch` and `mzmine_parameters_neg.mzbatch` in the `pos/` and `neg/` folders of the result folder. To change them:

1. Edit the `.mzbatch` files. They are easiest to edit in the MZmine GUI: **Project → Batch mode → Load**. Make your changes, then save them back to the same `.mzbatch` file.
2. Delete the previous preprocessing output in `pos/` and `neg/`. Keep only the `.mzbatch` files.
3. Re-run from preprocessing:

```powershell
docker run -it `
    -v E:/:/mnt/e `
    qiangao/metpipe:1.1 `
    Rscript /wd/prepare_run_workflow.R --start-from preprocessing `
    --config "/mnt/e/Projects/MP001/peaktable/PL_LIPS_PASEF/config.yml"
```
