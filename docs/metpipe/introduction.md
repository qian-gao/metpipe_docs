# Introduction

**metpipe** is an R package that provides a comprehensive, standardized pipeline for processing metabolomics and lipidomics data. It runs in Docker.

**Current version:** 1.1

## How it works

Raw data files are organized in a fixed folder structure. Each subfolder name says which assay was run. metpipe reads the subfolder name to detect the assay and then links the matching in-house and public spectral libraries automatically.

See [Setup](setup.md) for the folder structure and the default library settings.

## Getting started

1. Read [Setup](setup.md) to organize your data and learn the library defaults.
2. Read [Modules](modules.md) for an overview of the modules in the pipeline.
3. Choose the pipeline that fits your data (see below).

## Choosing a pipeline

| Pipeline | Use when |
|----------|----------|
| [Standardized pipeline](standardized_pipeline.md) | Samples follow the standardized naming convention, so metadata is extracted from the sample names. |
| [Non-standardized pipeline](non_standardized_pipeline.md) | Sample names do not follow the standardized convention, so metadata is supplied separately. |
| [Batch processing pipeline](batch_processing_pipeline.md) | The dataset is large: preprocessing is split into batches that run in parallel and are then merged. |

## System requirements

- **Docker** version 4.47 or higher

Docker is currently set up on these workstations:

- Olaf
- Archibald
- Simba
- Boots

## Using Docker on KU workstations

1. **Request admin privileges** in Heimdal Agent.
2. Right-click **Docker Desktop** and choose **Run as administrator**.
3. Before the first run, check where Docker stores its disk image. Go to **Settings → Resources → Advanced** and look at **Disk image location**. It must **not** be on the C drive. Use, for example, `E:\DockerData\DockerDesktopWSL`.
4. When you are done, quit Docker before logging out.

## Spectral libraries

The libraries currently used in the workflow are stored in:

`N:\SUN-CBMR-Metabolomics\Workflow\metpipe_library`
