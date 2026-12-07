# Non-standardized workflow

The processing modules are the same as in the [Standardized workflow](standardized_pipeline.md). Only the prepare step changes. Use this workflow when:

- **The data include extra QC sample types** beyond those metpipe recognizes by default → see [Extra QC types](#extra-qc-types)
- **The data files don't follow the standardized sample naming** → see [Non-standardized sample names](#non-standardized-sample-names)

In both cases the raw data must still be organized as described in [Setup](setup.md), and the subfolder must be named `Matrix_Assay_Analysis` so that metpipe can link the correct libraries and MZmine parameters.

The examples below use the raw data folder `E:\Projects\MP001\raw\PL_LIPS_PASEF`.

---

## Extra QC types

metpipe recognizes a default list of QC sample types, e.g. `BL`, `PO`, `NIST`, `CP` and the dilution series `PO1205`–`PO200`. If your data contain other QC types, list **all** QC types in the data with `--qc`, separated by commas:

```powershell
docker run -it `
    -v E:/:/mnt/e `
    qiangao/metpipe:1.1 `
    Rscript /wd/prepare_run_workflow.R --run-module prep_yaml `
    --raw "/mnt/e/Projects/MP001/raw/PL_LIPS_PASEF" `
    --qc "BL,PO,NIST,CP,ABC,DEF"
```

`--qc` replaces the default list, so include the standard QC types you use as well.

Then continue with [Step 2 of the standardized workflow](standardized_pipeline.md#step-2-check-configyml).

---

## Non-standardized sample names

If the file names don't follow the standardized naming, give the sample information in a metadata file instead.

### 1. Generate a metadata template

```powershell
docker run -it `
    -v E:/:/mnt/e `
    qiangao/metpipe:1.1 `
    Rscript /wd/prepare_run_workflow.R --run-module prep_meta `
    --raw "/mnt/e/Projects/MP001/raw/PL_LIPS_PASEF"
```

This writes `metadata_raw.xlsx` to the result folder (`E:\Projects\MP001\peaktable\PL_LIPS_PASEF`), with one sheet for positive mode (`pos`) and one for negative mode (`neg`).

### 2. Fill in the metadata

In both sheets, fill in the sample information for each file, e.g. sample name, sample type, run sequence, extraction replicate and technical replicate. Keep the sheet names and column names unchanged, and save the file.

### 3. Prepare the workflow with the metadata

```powershell
docker run -it `
    -v E:/:/mnt/e `
    qiangao/metpipe:1.1 `
    Rscript /wd/prepare_run_workflow.R --run-module prep_yaml `
    --raw "/mnt/e/Projects/MP001/raw/PL_LIPS_PASEF" `
    --meta "/mnt/e/Projects/MP001/peaktable/PL_LIPS_PASEF/metadata_raw.xlsx" `
    --mzmine-user "/mnt/e/path/to/your_name.mzuser"
```

If the data also include extra QC types, add `--qc` as well.

### 4. Continue as in the standardized workflow

Continue with [Step 2 of the standardized workflow](standardized_pipeline.md#step-2-check-configyml): check `config.yml`, run the workflow, and check the results.

Non-standard data often need more changes in `config.yml`. For example, the default filters refer to the sample types `BL`, `PO` and `Sample`. If your QC or blank samples have other names, update `mean.filter`, `rsd.filter`, `norm.po.sample.to.use` and the other sample type settings to match. See [Parameters](parameters.md).
