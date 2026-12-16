[← Back to main README](../README.md)

<img width="810" height="583" alt="image" src="https://github.com/user-attachments/assets/593bb9f8-68c5-42b2-b096-ab50f0808048" />


# Preanalysis

This directory contains the scripts used to prepare samples for the WGS Analysis pipeline. The pre-analysis phase covers two main tasks: (1) retrieving sample metadata from Emedgene and organising samples into families, and (2) downloading run files from the source cluster and generating the WDL-compatible samplesheets required by the Analysis pipeline.

Preanalysis is required both on Rorqual and Fir.
Usually, the following is used on Rorqual: "getSamples.py", "getStudy.py" and "extractFamilies.py".
These are the "metadata gathering scripts" that allow us to update the sample lists, such as the Bioinfo excel file. I usually manually copy the outputs of "getSamples.py" to the Bioinfo excel file, then I download the file from Sharepoint and upload it from local to Rorqual using:
```bash
scp Téléchargements/Bioinfo-LR_SampleData.xlsx felixant@rorqual.alliancecan.ca:/home/felixant/links/scratch/Ste-JustinePacbioWGS/
```

Then we can perform the extract_families.py on the updated excel sheet with:
```bash
python3 Preanalysis/extractFamilies.py -x Bioinfo-LR_SampleData.xlsx
```
This will give us a new list of potential families that are ready for analysis.
This brings us to FIR, where the actual analysis is performed.

The following scripts are used on Fir, typically:
"globus_cli_get_run.slurm" with the family ID, sample ID or runID, which will download the corresponding run data from Rorqual using Globus, then will run automatically "getSample.py" then either "jointCallSampleSheet.py" or "singletonSampleSheet.py". 
Example:
```bash
sbatch Preanalysis/globus_cli_get_run.slurm -s Bioinfo-LR_SampleData.xlsx -f p155
```
The getSamples.py and samplesheet scripts can also be called manually on Fir if the file transfer was done manually. 

> [!NOTE]
> For most scripts you can supply an alternate config file with `-c`. The default config name is `.myconf.json`. Most scripts also default to `mySampleList.txt` for the sample list path. See the [Config](../README.md#config) section of the main README for more details




---

- **getSamples.py**
  - *Usage*:
    ```bash
    python3 Preanalysis/getSamples.py -r <run_id> [-l sample_list] [-c config]
    ```
  - *Goal*: Retrieves sample metadata from Emedgene for all wells of a given run and appends them to the sample list. This is the precursor to all samplesheet-writing scripts — samples must appear in the list before a samplesheet can be generated for them.
  - *XML selection*: For each well, the hifi_reads `consensusreadset.xml` to use is picked from `pb_formats/` (or from lima's `pb_formats/bc*/` subfolders when the well was re-demultiplexed). By priority: re-demultiplexed + jasmine, jasmine, re-demultiplexed, the sequencer's barcoded XML, then the barcode-less XML. BAM paths, barcode and sample name are then read from that XML.
  - *Multiplexed wells*: If a well holds more than one barcode (ie `bc1001` and `bc1003`), it is split before XML selection. The first barcode (sorted) stays in the original well folder. Each extra barcode gets its own `{well}_{barcode}` folder (ie `1_C01_bc1003`) next to it:
    - `statistics/` and `metadata/` are copied from the original well;
    - `fail_reads/`, `hifi_reads/` and `pb_formats/` are created, and every file or lima subfolder of the original ones whose name holds the barcode (XMLs, BAMs, `.pbi`, `bc1003--bc1003/`...) is **moved** there.

    The new folder is then treated as a separate sample in its own well (its `Well` column in the sample list is `1_C01_bc1003`). Unassigned and barcode-less files stay in the original well. Re-running the script on an already-split run changes nothing; if a file to move already exists in the destination, the script exits instead of overwriting it.
  - *Outputs*: Prints sample information (name, gender, family status, HPO terms) to stdout and appends one row per sample to the sample list file (default: `mySampleList.txt`).

---

- **extractFamilies.py**
  - *Usage*:
    ```bash
    python3 Preanalysis/extractFamilies.py (-x bioinfo.xlsx | --feuil1 Feuil1.csv --familles Familles.csv) [-o output_dir]
    ```
  - *Goal*: Reads unclassified samples (`sing_trio_duo == "ToConfirm"`, no family assigned yet) from the Bioinfo Excel sheet and groups them into families based on role (proband / mother of / father of) and étude metadata. Assigns new family names (`p001`, `p002`, …) continuing from the highest existing number in the Familles sheet.
  - *Inputs*: Either the full Bioinfo Excel file via `-x` (extracts the **Feuil1** and **Familles** sheets automatically) or two pre-exported semicolon-separated CSVs via `--feuil1` / `--familles`.
  - *Outputs*: Three files written to the output directory (default: current directory):
    1. `Feuil1_updated.csv` — original Feuil1 with the `Trio` column filled in for newly assigned samples
    2. `Familles_updated.csv` — original Familles with new family rows appended
    3. `skipped_report.csv` — samples excluded due to missing étude, unrecognised role, or absent proband, with a reason column

---

- **getStudy.py (deprecated)**
  - *Usage*:
    ```bash
    python3 Preanalysis/getStudy.py -s <id_list> -p <pragmatiq_csv>
    ```
  - *Goal*: Cross-references a line-separated list of specimen IDs against a Pragmatiq CSV downloaded from SharePoint to extract study group (cohort) information. Useful for filling in étude columns in the Bioinfo Excel sheet.
  - *Outputs*: Writes a filtered table (specimen ID, proband ID, father ID, mother ID, comments, cohort) to stdout, followed by a cohort-only summary.

---

- **getHPOtermsFromList.py**
  - *Usage*:
    ```bash
    python3 Preanalysis/getHPOtermsFromList.py <sample_name_list>
    ```
  - *Goal*: Retrieves HPO terms from Phenotips for each sample in a line-separated name list, using the Emedgene API as an intermediary to resolve the Phenotips patient ID.
  - *Outputs*: Prints progress to stdout and writes one HPO term string per sample (semicolon-separated) to `returnHPO.txt`.

---

- **singletonSampleSheet.py**
  - *Usage*:
    ```bash
    python3 Preanalysis/singletonSampleSheet.py -p <proband_name> [-l sample_list] [-c config]
    ```
  - *Goal*: Generates a WDL-compatible JSON samplesheet for a single sample. Reads the sample's metadata from the sample list. This script must be run before launching the Analysis pipeline on a singleton.
  - *Outputs*: Two files written to `sample_sheet_path` from the config:
    1. `{run_id}_{well}_{sample_name}.json` — WDL pipeline samplesheet
    2. `{run_id}_samples` — text file listing all samples from this run for which a singleton samplesheet has been generated (used to batch-launch the pipeline)

---

- **jointCallSampleSheet.py**
  - *Usage*:
    ```bash
    python3 Preanalysis/jointCallSampleSheet.py -p <proband_name> -n <family_name> [-f <father_name>] [-m <mother_name>] [-l sample_list] [-c config]
    ```
  - *Goal*: Generates the joint-call WDL samplesheet for a family (duo or trio). Reads metadata for each member from the sample list. This script must be run before launching the Analysis pipeline on a family.
  - *Outputs*: Two files written to `sample_sheet_path` from the config:
    1. `{family_name}.json` — WDL joint-call samplesheet
    2. `{run_id}_samples` — batch list of samples from this run

---

- **globus_cli_get_run.slurm**
  - *Usage*:
    ```bash
    sbatch Preanalysis/globus_cli_get_run.slurm -s <sample_list> [-f <trio_id>] [-r <run_name>] [-n <sample_name>] [-c config]
    ```
  - *Goal*: Downloads one or more runs from the source cluster (Rorqual) to the working cluster (Fir) via Globus, then automatically calls `getSamples.py` and the appropriate samplesheet script (`jointCallSampleSheet.py` for families, `singletonSampleSheet.py` for individuals). Reads cluster endpoints and paths from the `Transfers` section of the config. Exactly one of `-f`, `-r`, or `-n` must be specified.
  - *Arguments*:
    - `-s` — Sample list file **[required]** (`.tsv`, `.csv`, or `.xlsx` first sheet)
    - `-f` — Trio/family ID to transfer (matches the `Trio` column)
    - `-r` — Run name to transfer (matches the `Run` column)
    - `-n` — Single sample name to transfer (matches the `PatientID` column)
    - `-c` — Config file (default: `WGS_CONFIG_FILE` env variable )
  - *Outputs*: Downloaded run files on the working cluster; updated sample list; generated samplesheet(s) written to `sample_sheet_path`.

---

- **run_jasmine.sh**
  - *Usage*:
    ```bash
    bash Preanalysis/run_jasmine.sh -r <run_id> [-t <jasmine_version>] [-c <config_file>]
    ```
  - *Goal*: Submits one `jasmine.slurm` job per well/cell of a given run, to (re)call 5mC methylation with a specific pbjasmine version. On-instrument methylation calls depend on the jasmine version used at sequencing time, which can differ from the version recommended for analysis, so this lets us recall methylation uniformly across a run. For each well, it locates the hifi consensusreadset XML under `pb_formats/` and passes it to `jasmine.slurm`, which does the actual model download/execution and BAM/XML rewriting (see `jasmine.slurm` header for available version tags).
  - *Outputs*: One Slurm job submitted per well (wells without a `pb_formats` folder are skipped), and a `jasmine_run_<run_id>.log` file (written next to the script) recording `<cell_folder> job id: <job_id>` for each submission.

---

- **run_lima-remultiplex.sh**
  - *Usage*:
    ```bash
    bash Preanalysis/run_lima-remultiplex.sh -r <run_id> [-c <config_file>]
    ```
  - *Goal*: Submits one `Tools/Lima/lima_undo.slurm` job per well/cell of a given run, to undo lima's original on-instrument barcode assignment and remultiplex with the current adapter set. For each well, it locates the hifi_reads consensusreadset XML under `pb_formats/` and submits it; `lima_undo.slurm` handles both the hifi_reads and fail_reads BAMs of the well and, once it succeeds, automatically chains into `Tools/Lima/lima_redo.slurm` to actually re-run `lima` (see [Remultiplexing Tools](#remultiplexing-tools) below). Wells whose `pb_formats` folder is missing, or that have already been fully re-demuxed (both a `hifi_reads` and a `fail_reads` `*.re-demuxed.consensusreadset.xml`), are skipped. Each submission's `--tmp` (node-local scratch) reservation is sized from the actual size of that well's pooled "unassigned" BAMs, since these can be 100GB+ and node-local disk on this cluster is a shared, unreserved pool.
  - *Outputs*: One Slurm job submitted per well, and a `lima-remultiplex_run_<run_id>.log` file (written next to the script) recording `<cell_folder> job id: <job_id>` for each submission, plus SUCCESS/FAILED lines appended by the chained `lima_undo.slurm`/`lima_redo.slurm` jobs themselves.

---

## Remultiplexing Tools

`Tools/Lima/` contains an Apptainer-based re-implementation of PacBio's `lima-undo` + `lima` remultiplexing workflow (using the `quay.io/pacbio/lima:26.2.1_build3` image), in the same style as the QC tool wrappers documented in the [Postanalysis README](../Postanalysis/README.md#quality-control-tools). Both scripts accept `-l <log_file>` to write SUCCESS/FAILED status to a shared log, and are normally launched by `run_lima-remultiplex.sh` above rather than called directly.

- **lima_undo** (`Tools/Lima/lima_undo.slurm`)
  - *Usage*: `sbatch Tools/Lima/lima_undo.slurm -x <MOVIE.bcXXXX.consensusreadset.xml> [-c <config_file>] [-l <log_file>]`
  - *Goal*: Undoes lima's original barcode assignment for a well's hifi_reads and fail_reads BAMs (derives the fail_reads BAM path from the hifi_reads XML), then submits `lima_redo.slurm` on success. Skips straight to submitting `lima_redo.slurm` if a prior run already produced a valid, complete `lima-undo` XML for this well, instead of re-copying and re-processing BAMs that can be 100GB+.
  - *Outputs*: `<prefix>.lima-undo.consensusreadset.xml` and the corrected `*.lima-undo.bam` BAMs, written next to the input XML.

- **lima_redo** (`Tools/Lima/lima_redo.slurm`)
  - *Usage*: `sbatch Tools/Lima/lima_redo.slurm -x <MOVIE.bcXXXX.lima-undo.consensusreadset.xml> [-c <config_file>] [-l <log_file>]`
  - *Goal*: Re-runs `lima` to remultiplex the corrected BAMs produced by `lima_undo.slurm`. Since `lima` only demultiplexes one BAM type per invocation (hifi_reads by default, fail_reads with `--fail-reads-only`), this runs it twice - once per read type - skipping whichever read type a prior run already completed.
  - *Outputs*: `*.hifi_reads.bc####.re-demuxed.consensusreadset.xml` and `*.fail_reads.bc####.re-demuxed.consensusreadset.xml`, plus per-barcode split BAMs under `bc<N>--bc<M>/` directories, all written next to the input XML.

---

## Helper modules

These files are imported by the scripts above and are not meant to be called directly.

| Module | Purpose |
|--------|---------|
| `Preanalysis/Sample.py` | Data class representing a single sequenced sample, including BAM path, metadata and samplesheet-writing methods. |
| `Preanalysis/Family.py` | Data class representing a family grouping, wrapping multiple Sample objects and providing joint-call samplesheet-writing logic. |
| `Preanalysis/Emedgene.py` | API client for the Emedgene platform: resolves sample names to EMG IDs and retrieves Phenotips patient IDs and HPO terms. |
| `Preanalysis/Qlin.py` | API client for the Qlin LIMS platform: authenticates and returns a bearer token. Requires a `Qlin` section in the config (`email`, `password`, `url`). **Not yet implemented: Qlin API is only usable with a VPN, not from the Alliance clusters.** |
