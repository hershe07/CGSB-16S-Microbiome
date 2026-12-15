# 16S Microbiome Analysis: Mouse Gut

## 1. Introduction and Objective

The objective of this analysis was to investigate whether the gut microbial community composition and diversity differed between early and late mouse samples using 16S rRNA V4 sequencing data.

The dataset consisted of 19 mouse faecal samples, with 9 early samples (days 0–9) and 10 late samples (days 141–150). The sequencing data were paired-end Illumina MiSeq reads (2 × 250 bp).

A Snakemake workflow was developed to process the sequencing reads, identify amplicon sequence variants (ASVs), assign taxonomy and calculate microbial diversity. The analysis aimed to identify changes in microbial richness, diversity and community composition between the two age groups.

## 2. Methods

The analysis was performed using Snakemake, DADA2 and the SILVA v138.1 reference database.

The workflow consisted of the following steps:

1. **Quality control:** FastQC was used to assess sequencing read quality.
2. **Filtering and trimming:** DADA2 `filterAndTrim` was used to remove low-quality reads, trim sequences and filter reads based on expected errors.
3. **Denoising:** DADA2 learned the sequencing error profile, identified ASVs, merged paired reads and removed chimeric sequences.
4. **Taxonomic assignment:** ASVs were classified using the SILVA v138.1 training set.
5. **Diversity analysis:** Alpha diversity was calculated using observed ASVs and Shannon diversity. Beta diversity was assessed using Bray–Curtis dissimilarity and Principal Coordinates Analysis (PCoA).
6. **Visualisation and reporting:** Genus-level relative abundance plots and MultiQC reports were generated.

The default DADA2 parameters were forward truncation length 240 bp, reverse truncation length 160 bp, and maximum expected errors of 2 for both reads. The default rarefaction depth was 1,500 reads, with a random seed of 1.

## 3. Default Pipeline Results

### 3.1 Read Processing

The complete default pipeline successfully executed all 62 jobs, including 38 FastQC jobs, 19 filtering and trimming jobs, and the downstream denoising, taxonomy, diversity and MultiQC steps.

The DADA2 read-tracking results showed:

| Processing stage | Total reads |
|---|---:|
| Denoised forward reads | 132,753 |
| Merged reads | 124,577 |
| Non-chimeric reads | 119,941 |

The merging rate was 93.84%, and 90.35% of denoised forward reads were retained as non-chimeric reads.

These results indicate successful paired-read merging and relatively low read loss during chimera removal.

### 3.2 Alpha Diversity

Alpha diversity was evaluated using observed ASVs and Shannon diversity.

The default results showed:

| Measurement | Early | Late |
|---|---:|---:|
| Number of samples | 9 | 10 |
| Mean observed ASVs | 87.11 | 69.70 |
| Mean Shannon diversity | 3.529 | 3.338 |

Early samples generally showed higher observed richness and Shannon diversity compared with late samples.

A Wilcoxon rank-sum test was performed to compare Shannon diversity between the two groups. The resulting p-value was 0.1128, indicating that the difference was not statistically significant at the 0.05 threshold.

Therefore, although early samples showed higher average diversity, the analysis did not provide sufficient statistical evidence for a significant difference in Shannon diversity between the groups.

**Figure 1. Alpha diversity of early and late mouse samples**

![Alpha diversity](figures/alpha-1.png)

### 3.3 Beta Diversity

Beta diversity was assessed using Bray–Curtis dissimilarity and Principal Coordinates Analysis.

The first principal coordinate explained 46.3% of the variation, while the second explained 15.4%. Together, the first two coordinates represented 61.7% of the variation.

The PCoA plot showed a visible separation between early and late samples. Early samples were predominantly positioned towards the right side of the plot, whereas late samples were clustered towards the left.

This suggests differences in microbial community composition between the two age groups.

However, the separation was assessed visually and was not statistically tested using PERMANOVA. Therefore, statistical significance of the beta diversity separation cannot be concluded from the PCoA alone.

**Figure 2. Bray–Curtis PCoA of early and late mouse samples**

![Bray-Curtis PCoA](figures/bray_pcoa-1.png)

### 3.4 Genus-Level Composition

The genus-level relative abundance plot showed variation in microbial composition between individual samples and age groups.

Several identified genera included Alistipes, Bacteroides, Lachnoclostridium, Lactobacillus, Lachnospiraceae NK4A136 group and Oscillibacter.

A substantial proportion of sequences remained unassigned at the genus level. This can occur because the short 16S V4 sequence region does not always provide sufficient information for confident genus-level classification.

The relative abundance profiles suggested differences in the composition of microbial communities between early and late samples.

**Figure 3. Genus-level relative abundance across early and late samples**

![Genus composition](figures/genus_barplot-1.png)

## 4. Parameter Experiments

Two parameter experiments were performed to investigate the effect of changing DADA2 truncation length and rarefaction depth on the pipeline results.

### 4.1 Experiment 1: Effect of Forward Truncation Length

The default forward truncation length of 240 bp was reduced to 220 bp while keeping all other parameters unchanged.

The resulting read counts were:

| Measurement | Default (240 bp) | Experiment (220 bp) |
|---|---:|---:|
| Denoised forward reads | 132,753 | 135,388 |
| Merged reads | 124,577 | 125,899 |
| Non-chimeric reads | 119,941 | 122,285 |
| Merging rate | 93.84% | 92.99% |
| Non-chimeric retention | 90.35% | 90.32% |

Reducing the forward truncation length increased the number of denoised forward and merged reads. However, the merging rate decreased slightly from 93.84% to 92.99%.

This may be because shorter forward reads provide less sequence overlap for paired-read merging. Despite this small reduction in merging efficiency, the overall non-chimeric read retention remained almost unchanged.

The alpha diversity measurements also showed only modest changes, and the general pattern of higher diversity in early samples was maintained.

Overall, reducing the forward truncation length to 220 bp did not substantially alter the main biological interpretation.

**Figure 4. Alpha diversity after reducing forward truncation length to 220 bp.**

![Alpha diversity - truncation 220](figures/trunc220/alpha.png)

### 4.2 Experiment 2: Effect of Rarefaction Depth

The rarefaction depth was increased from 1,500 to 3,000 reads while keeping the default DADA2 parameters unchanged.

The number of retained samples changed as follows:

| Measurement | Default (1,500) | Experiment (3,000) |
|---|---:|---:|
| Early samples retained | 9 | 9 |
| Late samples retained | 10 | 8 |
| Total samples retained | 19 | 17 |

Two late samples, F3D142_S208 and F3D143_S209, were removed because their non-chimeric read counts (2,521 and 2,518, respectively) were below the new rarefaction threshold.

The mean diversity measurements were:

| Measurement | Default | Rarefaction 3,000 |
|---|---:|---:|
| Mean observed ASVs – Early | 87.11 | 92.44 |
| Mean observed ASVs – Late | 69.70 | 80.00 |
| Mean Shannon – Early | 3.529 | 3.561 |
| Mean Shannon – Late | 3.338 | 3.381 |

Mean observed richness increased in both groups, while Shannon diversity changed only slightly.

The increase in observed richness is consistent with the greater sampling depth used for each retained sample. However, the removal of two late samples also changed the composition of the group being analysed.

This experiment demonstrates the trade-off associated with rarefaction depth. A higher threshold increases the sequencing depth required for each retained sample but may result in sample loss and reduced statistical power.

**Figure 5. Alpha diversity after increasing rarefaction depth to 3000 reads.**

![Alpha diversity - rarefaction 3000](figures/rarefy3000/alpha.png)

## 5. Overall Discussion and Conclusion

The default analysis suggested differences in gut microbial community composition between early and late mouse samples.

Early samples showed higher mean observed richness and Shannon diversity compared with late samples. However, the difference in Shannon diversity was not statistically significant based on the Wilcoxon rank-sum test (p = 0.1128).

The Bray–Curtis PCoA showed a visible separation between the two age groups, suggesting that microbial community composition may differ even when differences in within-sample diversity are not statistically significant.

The parameter experiments demonstrated that reducing forward truncation length slightly affected read merging but did not substantially change overall non-chimeric retention. Increasing rarefaction depth resulted in the removal of two late samples and modest changes in the calculated diversity measurements.

Overall, the results suggest possible age-associated changes in mouse gut microbial community composition, while evidence for a difference in Shannon diversity remains statistically inconclusive.

## 6. Limitations

- The analysis involved a relatively small number of biological samples (19 mice).
- 16S sequencing targets a specific marker region rather than the complete genomes of microorganisms.
- Some ASVs could not be assigned at genus level using the reference database.
- Relative abundance represents proportions of amplified 16S sequences and not absolute bacterial abundance.
- Rarefaction resulted in the removal of two samples at the higher sequencing-depth threshold.
- Beta diversity separation was visually assessed, and PERMANOVA was not performed.
- The higher rarefaction experiment had an unequal number of samples between early and late groups.
- The pipeline was executed locally using WSL2 rather than through the specified SLURM batch submission. Therefore, the local execution does not fulfil the cluster batch-run requirement unless an alternative is accepted by the instructor.

## 7. Reproducibility and Workflow Documentation

The analysis was implemented using Snakemake with Conda-managed software environments.

The original default results were preserved separately from the two parameter experiments. Parameter changes were specified using separate YAML configuration files, allowing the original default settings to remain unchanged.

A Snakemake dry run was performed to examine which jobs would be triggered when parameters changed. For the forward truncation experiment, 19 filtering and trimming jobs and the downstream denoising, taxonomy and diversity jobs were identified for rerunning.

The workflow diagrams, including the directed acyclic graph (DAG) and rulegraph, were generated and included in the repository to document the pipeline structure.

Selected plots, tables, parameter files and execution records were retained to support reproducibility.
