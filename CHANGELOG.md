# Changelog
 
All notable changes to this project will be documented in this file.
 
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
 
---
 
## [Unreleased]

## 2026-12-17: Important safety update to Globus
- Series of update to the requirements.txt file. The most important is the update to globus CLI, based on a security warning issued for Globus CLI v3.30.1 to v3.44.0. New version v3.45.0 fixes this. Note that other tools have been updated as well.

## 2026-10-28: Refactor-GetSamples_altJasmine

- Changed the way Samples objects work. Now, the xml file to use is guessed from the ones found in the pb_format folder. Generally, if the main bam has been processed by jasmine or lima, it will produce a new xml pointing to the new bam files. If such a xml exists, use it and the associated bams. Also brings some changes to jasmine related scripts to keep track of all running samples. 
- `Preanalysis/getSamples.py` now handles multiplexed wells (more than one barcode in a well). Each extra barcode is moved to a new `{well}_{barcode}` folder (ie `1_C01_bc1003`), with copies of `statistics/` and `metadata/`, and its own `fail_reads/`, `hifi_reads/` and `pb_formats/` holding the files of that barcode. The new folder is then treated as a different sample in a different well. Note: this moves files in the run folder.

## 2026-10-02: Feat-Lima_remultiplex

### Added

- Added `Tools/Lima/lima_undo.slurm` and `Tools/Lima/lima_redo.slurm`. `lima_undo.slurm` undoes lima's original barcode assignment for both the hifi_reads and fail_reads BAMs of a well, then chains into `lima_redo.slurm` to remultiplex. Since `lima` only demultiplexes one BAM type per invocation (hifi_reads by default, fail_reads only with `--fail-reads-only`), `lima_redo.slurm` runs it twice, once per read type.
- Added `Preanalysis/run_lima-remultiplex.sh`: submits `lima_undo.slurm` for every well/cell of a given run (same orchestration pattern as `run_jasmine.sh`)

## 2026-10-01: Fix-sbatch_account

- Removed every "--account" from sbatch headers. So far, each slurm job was hardcoded to use the "def-rallard" sbatch account. It is much more portable to let the user set their own SBATCH_ACCOUNT env variable. Also renamed scripts meant to run in slurm jobs as ".slurm" rather than ".sh".

## 2026-09-11: Fix-default-config

- Changed most instances of "dirname $0" in scripts and "here_folder" in arguments. The behavior of "dirname $0" is not consistent across clusters or node type (compute node or interactive node). Instead, added a required `WGS_folder` config argument in the `Paths`category. It must path to the directory of this repo. This makes the config file mandatory for most Postanalysis scripts, so I highly suggest setting a default config file path using the WGS_CONFIG_FILE environment variable. 


## 2026-09-04: Feat-C4R_group

### Added

- Added special case support for Care4Rare (C4R) samples in `Preanalysis/getSamples.py` (samples starting with C4R) and a group code and assignment in `Preanalysis/postprocessPart1.sh`

## 2026-08-18: Fix-Concordance_offline

### Changed

- Split the rclone GVCF download out of `Postanalysis/run_concordance.sh` into a new `Postanalysis/fetch_concordance_gvcf.sh`. Job nodes are slow/blocked for that transfer, which made the `sbatch` step take way too long; `postprocessPart1.sh` now runs the fetch synchronously on the login node for each sample (proband/parents) and only submits the sbatch job if the download succeeds. The remaining GATK genotyping and SR/LR comparison logic now only runs as an sbatch job, and errors out if the GVCF isn't already present; to reflect that, the script was renamed `run_concordance.sh` → `run_concordance.slurm`.

## 2026-08-18: Feat_monitor_benchmark

### Added

- `Analysis/monitor_jobs.sh`: polls `squeue` at a regular interval while WGS pipeline instances run, logging job counts and CPU/RAM allocation (and their running peaks) to `Analysis/wdl_monitor_report.log`.
- `Analysis/seff_report.py`: given a miniwdl run folder, checks it completed successfully (`_LAST/out` present), then runs `seff` on every `slurm-<id>.out` job under it and reports status, cores, CPU time/efficiency, wall-clock time, and memory utilized/requested/efficiency per job. Flags restarted tasks (multiple `slurm-*.out` files in the same directory) and ends with a summary (totals, longest job, and wall-time-weighted efficiency stats).
- `Postanalysis/postprocessPart1.sh` now runs `Analysis/seff_report.py` as an interactive step (before the GeneYX send steps); it is skipped automatically (no prompt) if a `resource_efficiency_report_<familyID>.log` already exists in the run directory.

## 2026-08-18: Feat-Jasmine

### Added

- Added `Preanalysis/jasmine.slurm`: (re)calls 5mC methylation on a well's hifi/fail BAMs using a specified pbjasmine version. This is needed because the jasmine version used has a large influence on methylation calls (different versions use different models), and the on-instrument version does not always match the one recommended by SickKids (v2.0.0). Handles downloading/caching the requested jasmine version and, for v2.0.0, rewrites the BAM header's BINDINGKIT/SEQUENCINGKIT so SPRQ-chemistry BAMs are accepted.
- Added `Preanalysis/run_jasmine.sh`: submits `jasmine.slurm` for every well of a given run, logging submitted job IDs to `jasmine_run_<run_id>.log`.

## v1.1.0

## 2026-07-23: Hotfix-HPOs_list_columns

### Fixed:

- Fixed the number of columns in the sample list both in `jointCallSampleSheet.py` and `getSamples.py`. Since columns are delimited by ';', the HPO must be separated by another character, ','.

## 2026-07-20: Feat_rlone_setup

### Added

- Adds the `rclone_send.slurm` script, called from the `outputs_Json.sh` script, which is itself called from `postprocessPart1.sh`. It reads the bucket destination from config in Rclone:s3_bam_storage and sends the methylation/haplotagged bam to the bucket with rclone. This can take a couple of hours.
- Added a "Rclone" section to the Postanalysis Readme, giving instructions in how setting up the config.


## 2026-07-14: hotfix-rsyncErrors

### Fixed

- Corrects the use of robot nodes Needed to change the way "clusters" are defined in config to be more generic (i.e narval.alliancecan.ca instead of Narval)
- Fixed a logic check that falsely made interactive sending always active

## 2026-07-13: Docs-README_Separation

### Changed

- Made a README for every section (Main section, Preanalysis, Analysis, Postanalysis)

## 2026-07-10: Refactor-Preanalysis_Study-Samples

### Changed

- Reviewed the logic and checks for `getSamples.py` as well as the internal methods for `Samples.py`.
- The Sample Class now has a "study" attribute and a "get_study_info" function that is mostly taken from the older script getStudy.py
- Having a duplicate sample name no longer prevents the `getSample.py` script from writing the entire run to the sample list. However, if every field in the sample list is identical to an existing sample, the sample in question will not be appended (the other samples of that run will)

## 2026-07-07: Refactor-MergeRequirements

### Changed
- Combined all "requirements" files together in a single `Tools/requirements.txt`
- Added miniwdl and miniwdl-slurm to `Tools/requirements.txt`, as well as the scipy-stack tools
- Added `Analysis/exec_script.sh`, meant to replace the one automatically installed from miniwdl-slurm (ENV/lib/python3.11/site-packages/miniwdl_slurm/scripts/exec_script.sh)
- added Hifi-WGS-WDL fork to Analysis folder

## 2026-07-03: Feature-ValidationSR_LR

### Added

- Added the `Postanalysis/run_concordance.sh` script. It is called from `Postanalysis/postprocessPart1.sh` for all samples of the family.
Its role is to fetch the short reads GVCF of the input sample and turn it into a VCF to call `Postanalysis/sr-lr_vcf_concordance.py`
- Added the `Postanalysis/sr-lr_vcf_concordance.py` python script. It takes two VCFs and outputs a concordance report and an interpretation of if both VCFs are likely from the same patient. 
- Added a log to most scripts called by `postprocessPart1.sh` to follow up on the progress of each run and FAILED/SUCCESS status.
For now I will try putting them in the same file as the "report_file" but it can be changed to "log_file" variable. 
- Added another log to keep track of which "cleanup_send" step was completed. This is a static log (without time). It allows
skipping previously completed transfers that can take a significant amount of time even for symlinks and prevent re-identification
- Added a check in `globus_cli_send.sh` to make sure all samples passed the `sr-lr_vcf_concordance.py` tests


## 2026-06-18: Refactor-MergeRequirements

### Added

- `Analysis/default_miniwdl.cfg` as an example config to use for miniwdl

### Changed

- `Preanalysis/extractFamilies.py`: replaced positional argument parsing with `argparse` to match the style of other scripts; added `-o/--output` flag for the output directory (replaces hardcoded `/mnt/user-data/outputs/`); core logic extracted into importable `extract_families()` and `load_inputs()` functions
- Consolidated `Tools/requirementsPreanalysis.txt`, `Tools/requirementsGlobus.txt`, `Tools/requirementsGeneYXUpload.txt`, and `Postanalysis/requirementsGeneYXUpload.txt` into a single `Tools/requirements.txt` (duplicates removed, highest version kept for conflicts)
- `postprocessPart1.sh`: removed `loadEnv` function for simplicity, all requirements are loaded immediately for any step. Now always installs from `Tools/requirements.txt`
- `globus_cli_get_run.sh` and `globus_cli_send.sh`: updated all requirements file references to `Tools/requirements.txt`
- README: completed Post-analysis and Quality Control Tools sections; updated Requirements section to reference the single consolidated file

### Removed

- `Tools/requirementsPreanalysis.txt`, `Tools/requirementsGlobus.txt`, `Tools/requirementsGeneYXUpload.txt`
- `Postanalysis/requirementsGeneYXUpload.txt` (duplicate of the Tools/ version)

### Fixed 

Fixed a bug in `Postanalysis/globus_cli_send.sh` not expecting "-m" option in getopts

---

## 2026-06-09

### Added

- `globus_cli_get_run.sh` script in Preanalysis: allows the selection of a family ID, or a single name or an entire run from the 'Feuil1' of the excel containing basic sample description. The script will download the selection from the newly added "source" collection and folder (usually Rorqual since it contains ou raw reads). It will download them in the "working" collection and path. Then, the script will automatically run the following steps `getSample.py` and `singletonSampleSheet.py` or `jointCallSampleSheet.py`. 

### Changed

- Added the "mode -m" argument to `globus_cli_send.sh`, used to tell if Triomix should be expected or not
- Changed the "origin_<...>" options in "Transfer" to "working_<...>". The wording is more appropriate given we now have a preanalysis transfer where the "origin" cluster is now the "working" cluster for the purpose of the Analysis step. 
- `getStudy.py`: Bugfix for duplicate samples and adds support for Decodeur names (start with "HSJ...")

### Removed

- Removed use of the "Phenotips" cluster in `Samples.py` and `Emedgene.py` 

---

## [1.0.0] - 2026-06-04

### Added

- License and changelog to the project. Tag v1.0.0

## 2026-06-04
 
### Added

- `extractFamilies.py` script in Preanalysis: reads the Bioinfo Excel list and infers new families, outputting `Familles_updated.tsv`
- Requirements file to accompany `extractFamilies.py`

### Changed

- Minor comment updates across scripts
---
 
## 2026-06-01
 
### Changed

- Postprocessing pipeline: integrated Copilot's review comments
- Added support for proband-father duos in the postprocessing pipeline
---
 
## 2026-03-04
 
### Changed

- Final changes to make postanalysis scripts fully functional
- Added tools and images for postanalysis
---
 
## 2026-01-09
 
### Changed

- Further integration changes for Rorqual HPC environment
---
 
## 2025-12-29
 
### Changed
- Separated the Globus send step into its own script, independent from the symlink script
- Refactored Globus transfers to use automatic flows
---
 
## 2025-12-17
 
### Fixed

- Hotfix for Globus requirements

### Changed

- Completed the cleanup-and-send file step
- Applied fixes to MultiQC integration
---
 
## 2025-12-11
 
### Added

- MultiQC integration and associated dependencies
---
 
## 2025-12-09
 
### Fixed

- Corrected config line

### Added

- Analysis folder with tmux launch script (PR #9)
---
 
## 2025-12-04
 
### Added

- First version of the bash post-processing pipeline (Part 1):
  - VCF normalization
  - GeneYX samplesheet generation and API submission
  - SVTopo for structural variant visualization
  - TrioMix for UPD and chimerism detection
  - PEDDY for familial relation and gender validation
  - Somalier for same-purpose validation
---
 
## 2025-10-27
 
### Added

- Analysis folder with tmux launch script for running the pipeline
- `miniwdl_cfg` config parameter (miniwdl installation instructions pending)
---
 
## 2025-10-23
 
### Added

- `getStudy.py` script: takes a line-separated list of sample identifiers and a Pragmatiq list CSV from SharePoint, and prints the cohort for each sample ID (PR #7)

### Fixed

- Bug fix for Decodeur sample handling in `getSamples.py`

### Changed

- Samplesheet updated for PacBio WGS v3.1: added fail BAM support for the tandem repeat calling step (PR #8)
---
 
## 2025-09-16
 
### Removed

- Removed pre-aligned BAMs from the repository (Rorqual refactor, PR #6)
---
 
## 2025-07-10
 
### Fixed

- Gender field now recognized case-insensitively (uppercase/mixed-case support)
- Removed stale samplesheet list file
---
 
## 2025-06-12
 
### Added

- Postprocessing Nextflow submodule added to the project (PR #4) (work in progress)

### Changed

- Cleaned up unused imports
---

## 2025-05-29
 
### Added

- Postanalysis structure and initial scripts (PR #3):
  - `GeneYX` object class (work in progress)
  - `sendSamplesToGeneYX.py` (partial): unifies SV, CNV, and TR VCFs for a given run list (work in progress)
- Updated README with finalized Preanalysis description

### Fixed

- `getSamples.py` updated to handle Decodeur samples not retrievable from Emedgene/Phenotips
- Adjusted header names in Preanalysis samplesheet scripts
---
 
## 2025-04-22
 
### Changed

- Refactored sample retrieval and samplesheet generation into separate steps (PR #2):
  - New `getSamples.py` writes samples to `mySampleList.csv`
  - `singletonSampleSheet` and `jointCallSampleSheet` now read from that list
  - All functions migrated to `argparse` for cleaner CLI usage
---
 
## 2025-03-31
 
### Added

- Initial commit of Postanalysis steps: list assignment and `sendSamples` script (work in progress)
---
 
## 2025-03-06
 
### Added

- Initial Preanalysis scripts (PR #1):
  - `Sample` and `Emedgene` classes
  - Samplesheet generation scripts for singleton and joint-call workflows
  - Example config file (`.myconf.json`)
---
 
## 2025-03-04
 
### Added

- Initial repository commit
