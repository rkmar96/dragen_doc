========================
Getting Started with DRAGEN
========================

The **DRAGEN DNA Pipeline** is a hardware-accelerated framework for analyzing 
next-generation sequencing (NGS) data. It integrates optimized algorithms for 
mapping, alignment, duplicate marking, and variant calling, reducing runtime 
for large datasets. For example, a 30× whole genome can be processed in 
~20 minutes.

This documentation focuses on the **practical use of DRAGEN v3.8** for DNA 
analysis. It is written for users who work with FASTQ, BAM, or gVCF data and 
need clear procedures for:

- Preparing references and input files
- Checking sequencing read quality
- Running alignment and post-alignment QC
- Calling SNVs, indels, CNVs, and structural variants
- Reviewing output files and variant quality metrics

Supported applications include:

- **Germline analysis**: small variants, CNVs, SVs, mitochondrial calls, 
  joint family/population calling
- **Somatic analysis**: tumor/normal and tumor-only workflows, UMI-based 
  variant detection, TMB, MSI
- **Targeted panels and exome sequencing**: amplicon, WES, high-depth 
  targeted assays

The guide emphasizes **QC checkpoints, interpretation of results, and common 
troubleshooting notes**, making it a reference for both **research and 
clinical pipelines**.
