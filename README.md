# 16S Microbiome Analysis: Mouse Gut

## Project Overview

This project investigates whether gut microbial community composition and diversity change as mice grow older.

The analysis uses 16S rRNA V4 amplicon sequencing data from mouse faecal samples. Early samples (days 0–9) are compared with late samples (days 141–150).

A reproducible bioinformatics workflow was implemented using Snakemake, DADA2 and the SILVA v138.1 reference database.

## Dataset

| Feature | Description |
|---|---|
| Biological material | Mouse faecal samples |
| Sequencing platform | Illumina MiSeq |
| Sequencing type | Paired-end |
| Read length | 2 × 250 bp |
| Target region | 16S rRNA V4 |
| Total mouse samples | 19 |
| Early group | 9 samples (days 0–9) |
| Late group | 10 samples (days 141–150) |
| Reference database | SILVA v138.1 |

The dataset also contains a Mock control sample, which is excluded from the mouse microbiome analysis.

## Workflow

The Snakemake pipeline consists of the following steps:

1. **FastQC:** Evaluates the quality of forward and reverse sequencing reads.
2. **Filter and Trim:** Uses DADA2 `filterAndTrim` to remove low-quality reads, trim sequences and filter reads based on expected errors.
3. **Denoising:** Learns sequencing error profiles, identifies amplicon sequence variants (ASVs), merges paired reads and removes chimeric sequences.
4. **Taxonomy Assignment:** Assigns taxonomic classifications to ASVs using the SILVA v138.1 training set.
5. **Diversity Analysis:** Calculates alpha diversity, Bray–Curtis beta diversity and genus-level relative abundance.
6. **MultiQC:** Combines FastQC reports into a single quality-control report.

## Software and Dependencies

The project uses:

- Snakemake (version 8 or later)
- Conda
- DADA2
- Phyloseq
- ggplot2
- FastQC
- MultiQC
- Graphviz
- R and Python

Software environments for individual rules are defined in the `envs/` directory and are created automatically by Snakemake when `--use-conda` is enabled.

## Repository Structure

```text
CGSB_16S/
│
├── Snakefile
├── config.yaml
├── my_params.yaml
├── my_params_trunc220.yaml
├── my_params_rarefy3000.yaml
├── run_snakemake.sbatch
│
├── scripts/
│   ├── filter_trim.R
│   ├── denoise.R
│   ├── taxonomy.R
│   └── diversity.R
│
├── envs/
│   ├── dada2.yaml
│   └── qc.yaml
│
├── data/
│   └── raw/
│
├── reference/
│   └── silva_nr99_v138.1_train_set.fa.gz
│
├── submission_results/
│   ├── default/
│   ├── trunc220/
│   └── rarefy3000/
│
├── figures/
│
├── dag.pdf
├── rulegraph.pdf
├── REPORT.md
├── AI_USE.md
└── README.md
```

Raw sequencing data and reference database files are excluded from GitHub because of their size.

## Setting Up the Analysis

The analysis was performed locally using Ubuntu under WSL2.

First, activate the Conda environment:

```bash
conda activate cgsb
```

Ensure that the raw FASTQ files are placed in `data/raw/` and the SILVA reference database is placed in `reference/`.

The local paths are configured using `my_params.yaml`. The original `config.yaml` is retained without modification.

The local configuration should contain:

```yaml
reads_dir: "/home/hershe/CGSB_16S/data/raw"

silva_train_set: "/home/hershe/CGSB_16S/reference/silva_nr99_v138.1_train_set.fa.gz"
```

The remaining parameters should be specified in the same YAML file.

## Running the Pipeline

To perform a dry run:

```bash
snakemake -n --cores 2 --use-conda \
  --configfile config.yaml my_params.yaml
```

To execute the complete pipeline locally:

```bash
snakemake --cores 2 --use-conda \
  --configfile config.yaml my_params.yaml
```

Snakemake automatically creates the required software environments and executes the workflow according to file dependencies.

## Parameter Experiments

Two parameter experiments were performed to investigate the effect of changing analysis settings.

### Experiment 1: Forward Truncation Length

The default forward truncation length of 240 bp was reduced to 220 bp.

Parameter file: `my_params_trunc220.yaml`

The effects on read retention, merging efficiency and diversity measurements were evaluated.

### Experiment 2: Rarefaction Depth

The default rarefaction depth of 1,500 reads was increased to 3,000 reads.

Parameter file: `my_params_rarefy3000.yaml`

The effects on sample retention, observed richness and Shannon diversity were examined.

The results from all three runs are preserved separately in `submission_results/`.

## Important Output Files

| Output | Description |
|---|---|
| `read_tracking.tsv` | Read counts after DADA2 processing |
| `alpha.tsv` | Observed ASVs and Shannon diversity |
| `alpha.pdf` | Alpha diversity plot |
| `bray_pcoa.pdf` | Bray–Curtis PCoA |
| `genus_barplot.pdf` | Genus-level relative abundance |
| `multiqc_report.html` | Combined sequencing quality report |
| `dag.pdf` | Snakemake directed acyclic graph |
| `rulegraph.pdf` | Snakemake rule dependency graph |

## Main Findings

- Early samples showed higher mean observed richness and Shannon diversity than late samples in the default analysis.
- The Wilcoxon test did not identify a statistically significant Shannon diversity difference (p = 0.1128).
- The Bray–Curtis PCoA showed visible separation between early and late microbial communities.
- Reducing forward truncation length slightly affected read merging but did not substantially change overall non-chimeric read retention.
- Increasing rarefaction depth to 3,000 reads resulted in two late samples being excluded.

Detailed results and interpretation are provided in `REPORT.md`.

## Workflow Diagrams

The repository includes:

- `dag.pdf`: Job-level workflow dependencies.
- `rulegraph.pdf`: Rule-level workflow structure.

These diagrams illustrate the processing stages and dependencies of the Snakemake pipeline.

## Execution Note

The pipeline was executed locally using WSL2 with Snakemake and Conda-managed environments. The provided SLURM submission script is retained in the repository, but a SLURM batch execution was not performed for this local analysis.

## Reproducibility

The workflow uses separate YAML parameter files to preserve the original settings and document experimental changes.

Selected outputs, plots, parameter configurations and workflow diagrams are included in the repository. Raw FASTQ data, the SILVA reference database and large intermediate files are excluded from GitHub.
