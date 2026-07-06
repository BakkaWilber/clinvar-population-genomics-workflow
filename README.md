# ClinVar Population Genomics Workflow

A reproducible computational genomics workflow for evaluating the population frequencies of clinically relevant immune-related variants using ClinVar, gnomAD, and the 1000 Genomes Project.

This project integrates variant curation, genome coordinate harmonization, population frequency annotation, and comparative population analysis to investigate whether ClinVar pathogenic variants remain rare across diverse ancestries.

## Objectives

- Curate clinically relevant variants from six innate immune genes.
- Harmonize genomic coordinates from GRCh38 to GRCh37.
- Validate reference alleles before population interrogation.
- Compare allele frequencies between African and European populations.
- Evaluate whether ClinVar pathogenic classifications are consistent with observed population frequencies.

## Computational Workflow

![Workflow](figures/methods_workflow.png)

## ClinVar Variant Filtering

![Filtering](figures/clinvar_filtering_flowchart.png)

## Key Findings

- 57 clinically relevant candidate variants were identified across six immune-related genes.
- All 57 variants were successfully converted from GRCh38 to GRCh37 coordinates.
- Seven variants were recovered as exact matches within the queried 1000 Genomes dataset.
- Six variants had population frequency information available in gnomAD.
- Most variants were absent or extremely rare across both African and European populations.
- Several TLR2 variants exhibited comparatively higher allele frequencies, suggesting that some clinically annotated variants may represent common immune-related polymorphisms rather than highly penetrant Mendelian disease variants.

## Project Visualizations

### Gene Distribution

![Gene Distribution](figures/gene_distribution_barplot.png)

### Variant Recovery

![Variant Recovery](figures/variant_recovery_barplot.png)

### African vs European Allele Frequencies

![AFR vs EUR](figures/afr_vs_eur_barplot.png)

## Biological Interpretation

Most clinically relevant variants remained extremely rare across both African and European populations, supporting their relevance to rare immune disorders. However, several TLR2 variants occurred at comparatively higher frequencies, suggesting that ancestry-specific variation and population context should be considered when interpreting ClinVar pathogenicity classifications.

These findings demonstrate the importance of integrating public population databases into clinical variant interpretation workflows.

## Recommendations

- Updating population annotation using gnomAD v4, which includes expanded representation of African genomes.
- Incorporating additional African population resources.
- Extending the workflow to additional innate immune genes.
- Automating the complete pipeline using Snakemake or Nextflow.

## Tools & Technologies

- Python
- Pandas
- Matplotlib
- Graphviz
- Jupyter Notebook
- UCSC LiftOver
- ClinVar
- gnomAD
- 1000 Genomes Project

## Reproducibility

All analyses, figures, and summary tables are generated directly from the notebook, ensuring the workflow is fully reproducible.