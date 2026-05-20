# Re-evaluating the Clinical Pathogenicity of ClinVar-Annotated TLR Pathway Variants in African Populations Using 1000 Genomes and gnomAD Frequency Data

## Project overview
This project evaluates whether ClinVar pathogenicity classifications for variants in Toll-like receptor (TLR) pathway genes are consistent with observed allele frequencies in African populations.

The analysis focuses on:
- ClinVar pathogenic / likely pathogenic annotations
- 1000 Genomes African sub-populations
- gnomAD population allele frequencies
- representation gaps in clinical genomics databases

## Biological rationale
TLR pathway genes are central to innate immunity and host-pathogen interactions, particularly in infectious diseases relevant to African populations including tuberculosis, malaria, fungal infections, and HIV-associated immune dysregulation.

## Selected genes
- TLR1
- TLR2
- TLR4
- TLR6
- TLR9
- MYD88
- TIRAP
- IRAK4
- TICAM1
- CD14

## Project structure
clinical_variant_project/
├── data/
├── scripts/
├── notebooks/
├── results/
├── figures/
├── docs/
├── README.md
└── environment_setup.md

## Data acquisition

### ClinVar
ClinVar variant summary data was downloaded from NCBI:

```bash
cd data
wget https://ftp.ncbi.nlm.nih.gov/pub/clinvar/tab_delimited/variant_summary.txt.gz
gunzip variant_summary.txt.gz
```

Output:
- variant_summary.txt

### ClinVar preprocessing

Because the full ClinVar variant summary dataset is very large, initial filtering was performed at the Linux command line before importing into Python.

Target genes:
TLR1, TLR2, TLR4, TLR6, TLR9, MYD88, TIRAP, IRAK4, TICAM1, CD14

Filtering command:

```bash
grep -E '^#|TLR1|TLR2|TLR4|TLR6|TLR9|MYD88|TIRAP|IRAK4|TICAM1|CD14' variant_summary.txt > tlr_variants_subset.txt
```

Result:
- 3,749 variant records

### Biological filtering criteria

Variants were restricted to:
- Germline origin only
- GRCh38 assembly only
- Clinical significance categories:
  - Pathogenic
  - Likely pathogenic
  - Pathogenic/Likely pathogenic
  - Conflicting classifications of pathogenicity

Excluded:
- benign / likely benign
- uncertain significance
- somatic / mixed origin
- older GRCh37 coordinates

## Initial ClinVar results

After filtering ClinVar records for biologically relevant inherited pathogenicity candidates:

- Raw TLR subset: 3,749 records
- Filtered germline GRCh38 pathogenic candidate variants: 57 records

Clinical significance distribution:
- Pathogenic: 31
- Conflicting classifications of pathogenicity: 15
- Likely pathogenic: 7
- Pathogenic/Likely pathogenic: 4

Gene distribution:
- IRAK4: 41
- MYD88: 7
- TICAM1: 3
- TLR2: 3
- TLR1: 2
- TLR9: 1

## Population frequency analysis: gnomAD

The Genome Aggregation Database (gnomAD) was selected as the first population frequency source due to its larger and more contemporary representation compared with historical datasets.

Population allele frequencies are retrieved programmatically via the gnomAD GraphQL API using GRCh38 genomic coordinates.

Variant identifier format:

```text
chromosome-position-reference-alternate
```

Example:

```text
12-43771349-G-A
```

For each variant, the following are extracted:

- African allele frequency (AFR)
- Non-Finnish European allele frequency (NFE, proxy for European comparison)
- variant presence/absence in gnomAD

Allele frequency calculation:

AF = AC / AN

where:
- AC = alternate allele count
- AN = total alleles observed

## Initial gnomAD representation analysis

Pathogenic candidate variants extracted from ClinVar were queried against gnomAD to assess population representation and allele frequency patterns.

### Representation summary

Total ClinVar pathogenic candidate variants:
- 57

Successfully found in gnomAD:
- 12

Absent from gnomAD:
- 45

Percent missing:
- 78.95%

### Missingness by gene

| Gene | Missing variants |
|------|----------------:|
| IRAK4 | 32 |
| MYD88 | 7 |
| TICAM1 | 3 |
| TLR2 | 1 |
| TLR9 | 1 |
| TLR1 | 1 |

### Interpretation

A substantial proportion of ClinVar pathogenic candidate variants were absent from gnomAD.

This likely reflects a combination of:
- true biological rarity
- severe Mendelian immunodeficiency alleles
- incomplete population representation
- clinically curated variants not captured in broad sequencing cohorts

The high missingness observed in IRAK4 and MYD88 is biologically consistent with ultra-rare inherited immune deficiency variants.

## Preparing 1000 Genomes targeted querying

Candidate pathogenic variants are distributed across multiple chromosomes:

- chr12
- chr3
- chr4
- chr19

Initial direct remote querying of public 1000 Genomes VCFs via bcftools was attempted.

Because the local bcftools build lacked HTTPS protocol support, the workflow was adapted to targeted chromosome downloads rather than full dataset acquisition.

### Coordinate harmonization

ClinVar candidate variants were retained in GRCh38 coordinates.

Because 1000 Genomes Phase 3 population VCF resources are aligned to GRCh37 (b37), genomic coordinates require liftover prior to direct variant interrogation.

## Coordinate harmonization results

Candidate variant coordinates were converted from GRCh38 to GRCh37 using UCSC liftOver.

Results:
- Successfully mapped: 57/57
- Unmapped: 0

This established full compatibility with 1000 Genomes Phase 3 genotype resources.

## 1000 Genomes pipeline validation

Initial zero-match results were traced to chromosome naming incompatibilities (`chr4` vs `4`) between lifted BED coordinates and 1000 Genomes VCF resources.

After correction, targeted chromosome querying successfully recovered candidate variants, validating the pipeline.

## Coordinate harmonization and variant QC

### Why harmonization was necessary
ClinVar candidate variants were initially retained in GRCh38 coordinates, whereas 1000 Genomes Phase 3 VCF resources are aligned to GRCh37 (b37).

Direct comparison therefore required coordinate harmonization.

### Liftover approach
Coordinate conversion was performed using the UCSC command-line `liftOver` utility with the `hg38ToHg19` chain file.

Results:
- Candidate variants before liftover: 57
- Successfully mapped: 57
- Unmapped: 0

This established full coordinate compatibility with 1000 Genomes Phase 3 resources.

### Reference allele validation
Because coordinate conversion alone does not guarantee exact variant identity, lifted variants were validated against the GRCh37 reference genome (`hs37d5`) using `samtools faidx`.

Validation compared the full expected reference allele sequence for each variant (including multi-base indels), not just a single reference base.

Results:
- Exact GRCh37 REF matches: 57/57
- REF mismatches: 0

This confirmed that all candidate variants preserved exact reference identity after liftover.

### 1000 Genomes comparison strategy
Following methodological review, 1000 Genomes interrogation will use strict exact matching based on:

- chromosome
- genomic position
- REF allele
- ALT allele

rather than positional overlap alone.

Population-specific metrics to be extracted:

African populations:
- YRI
- LWK
- GWD
- ESN
- MSL

European comparison populations:
- CEU
- GBR

For each variant × population combination:

- AC (alternate allele count)
- AN (total allele count)
- AF (allele frequency)

Any coordinate matches with allele discordance will be explicitly flagged for manual review.

### Exact 1000 Genomes variant matching

Recovered 1000 Genomes candidate loci were filtered using strict exact variant identity matching.

Matching criteria:
- chromosome
- genomic position
- REF allele
- ALT allele

Results:
- Candidate variants queried: 57
- Positional overlaps recovered: 8
- Exact REF/ALT matches: 7
- Positional but allele-discordant variants: 1

Allele-discordant variants were excluded from downstream frequency analysis and flagged for manual review.

## 1000 Genomes population frequency analysis

### Exact variant matching strategy
To ensure strict variant identity, 1000 Genomes comparison used exact matching rather than positional overlap alone.

Matching criteria:

- chromosome
- genomic position
- REF allele
- ALT allele

This approach prevents false matches caused by representation differences or multiallelic loci.

Results:

- Candidate variants after biological filtering: 57
- Successfully lifted from GRCh38 to GRCh37: 57/57
- Exact GRCh37 reference allele validation: 57/57
- Positional overlaps recovered in 1000 Genomes: 8
- Exact REF/ALT matches: 7
- Positional but allele-discordant variants excluded: 1

### Target populations
Population-specific analysis focused on selected African and European 1000 Genomes populations.

African:
- YRI (Yoruba in Ibadan, Nigeria)
- LWK (Luhya in Webuye, Kenya)
- GWD (Gambian in Western Divisions)
- ESN (Esan in Nigeria)
- MSL (Mende in Sierra Leone)

European:
- CEU (Utah residents with Northern/Western European ancestry)
- GBR (British in England and Scotland)

Effective genotype-bearing sample sizes:

- YRI: 108
- LWK: 99
- GWD: 113
- ESN: 99
- MSL: 85
- CEU: 99
- GBR: 91

### Metrics extracted
For each exact matched variant × population:

- AC (alternate allele count)
- AN (total callable alleles)
- AF (allele frequency)

### Key findings
Most candidate variants were absent or extremely rare across both African and European comparison populations.

Rare / near-absent variants included:

- IRAK4
- TLR1
- TICAM1

These are more consistent with rare immunodeficiency-associated variants.

However, several TLR2 variants demonstrated substantially higher frequencies:

#### TLR2 chr4:154624656 (T>C)
Approximate allele frequencies:

African populations:
- 0.61–0.70

European populations:
- 0.41–0.46

Interpretation:
This is a common polymorphism rather than a rare highly penetrant pathogenic allele.

#### TLR2 chr4:154625409 (T>C)
Approximate allele frequencies:

African populations:
- 0.04–0.07

European populations:
- 0.04–0.09

Interpretation:
Moderately common variant, inconsistent with rare monogenic pathogenicity.

#### TICAM1 chr19:4816688 (C>T)
Observed:

- rare low-frequency signal in GBR
- absent in selected African populations

### Biological interpretation
These findings suggest that ClinVar pathogenic/conflicting classifications may include a mixture of:

- rare high-impact immunodeficiency variants
- common population polymorphisms
- potential ancestry-associated immune variants

This highlights the importance of contextual population frequency analysis before interpreting pathogenicity assertions.