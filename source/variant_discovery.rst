Variant Discovery
=================

The DRAGEN DNA Pipeline supports high-confidence detection of germline and
somatic variants, including single-nucleotide variants (SNVs), small insertions
and deletions (INDELs), and copy number variants (CNVs). All variant types are
reported in standard VCF formats with quality annotations.

Small Variants (SNVs and INDELs)
--------------------------------

- **Haplotype-based caller**: Performs local de novo assembly in candidate regions
  to resolve complex variants.
- **Phred-scaled QUAL scores**: Reflect the probability of a true positive call.
- **Depth (DP)** and **Variant Allele Frequency (VAF)** are annotated for each call.
- **Genotype likelihoods (PL)** and read-based support (AD) are included for
  downstream filtering.

Copy Number Variants (CNVs)
---------------------------

- **Normalized read depth analysis**: Identifies gains and losses across genomic
  segments.
- **Genome-wide and targeted panels supported**: Works with WGS, WES, and custom
  BED-based assays.
- **Confidence metrics**: Each CNV is annotated with a quality score and log2
  ratio of observed vs expected coverage.
- **Somatic CNV detection**: Supported in tumor/normal workflows, with improved
  sensitivity using matched controls.

Output Files
------------

DRAGEN produces compressed VCF outputs for each variant type:

- ``<PREFIX>.vcf.gz`` — Small variants (SNVs, INDELs)
- ``<PREFIX>.gvcf.gz`` — Genomic VCF with reference confidence blocks
- ``<PREFIX>.cnv.vcf.gz`` — Copy number variant calls

Variant-Level Metrics
---------------------

Each variant record is annotated with key quality and confidence indicators:

- **QUAL**: Phred-scaled variant confidence score
- **DP**: Read depth at the variant site
- **VAF**: Variant allele frequency
- **AD/PL**: Allelic depth and genotype likelihoods
- **Log2 ratio**: Coverage ratio for CNVs (observed/expected depth)
- **CNV confidence**: Probability score for detected gains and losses

These outputs enable downstream interpretation, filtering, and integration into
clinical or research pipelines.
