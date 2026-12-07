# Standardized workflow

Use this workflow when the data files follow the standardized sample naming. metpipe then extracts all sample metadata (sample type, run sequence, replicates) from the file names, so the only input you give is the raw data subfolder.

**Before you start:**

- Organize the raw data as described in [Setup](setup.md): `Project/raw/Matrix_Assay_Analysis/pos` and `/neg`.
- Name the data files as `ProjectID_AssayMethodPolarity_Date_RunSeq_SampleName_ExtractionReplicate_TechnicalReplicate`, e.g. `MP000_LIPSPASEFp_09092025_004_BL_1_1`.
- Start Docker (see [Introduction](introduction.md#using-docker-on-ku-workstations)).

The examples below use the raw data folder `E:\Projects\MP001\raw\PL_LIPS_PASEF`.

---

## Step 1: Prepare the workflow

```powershell
docker run -it `
    -v E:/:/mnt/e `
    qiangao/metpipe:1.1 `
    Rscript /wd/prepare_run_workflow.R --run-module prep_yaml `
    --raw "/mnt/e/Projects/MP001/raw/PL_LIPS_PASEF" `
    --mzmine-user "/mnt/e/path/to/your_name.mzuser"
```

This step:

- detects all data files in `pos/` and `neg/`
- links the in-house and spectral libraries and the MZmine parameters for the assay and method (see [Setup](setup.md#default-library-setting))
- extracts the sample types (e.g. BL, PO, NIST) and run sequence from the file names
- writes `config.yml` to the result folder, here `E:\Projects\MP001\peaktable\PL_LIPS_PASEF`

!!! warning "Important"

    Use your own MZmine user file with `--mzmine-user`. See [Parameters](parameters.md#preprocessing-in-mzmine).

## Step 2: Check `config.yml`

Open `config.yml` in the result folder and check:

- `path_raw` and `path_result`: the input and output paths
- `path_lib_istd_pos/neg` and `path_spectral_lib`: the libraries linked for your assay
- `mzmine_user`: your own MZmine user file
- **Post-processing parameters** (filtering, imputation, normalization, sample types to keep): always check these so they fit your study design

Also open `generate_yml_<date>.html` in the result folder and check it for warnings.

See [Parameters](parameters.md) for a description of every parameter.

## Step 3: Run the workflow

```powershell
docker run -it `
    -v E:/:/mnt/e `
    qiangao/metpipe:1.1 `
    Rscript /wd/prepare_run_workflow.R --start-from preprocessing `
    --config "/mnt/e/Projects/MP001/peaktable/PL_LIPS_PASEF/config.yml"
```

This runs all modules in order: MZmine preprocessing → output conversion → internal standard QC → post-processing → evaluation (→ lipidomics extra processing for lipidomics assays). See [Modules](modules.md#how-the-pipeline-runs).

## Step 4: Check the results

All outputs are in the result folder. Start with:

1. `qc_report.html`: internal standards in all samples, before post-processing
2. `evaluation.html`: missing values, normalization comparison, batch effects and annotations after post-processing
3. `datatable.xlsx`: the final data table

See [Modules](modules.md#output-files) for the full list of output files.

---

## Re-running

- **To change post-processing settings:** edit `config.yml` and re-run with `--start-from post_processing`.
- **To change MZmine settings:** edit the `.mzbatch` files and re-run with `--start-from preprocessing`.

See [Modules](modules.md#re-running-the-workflow) for details.
