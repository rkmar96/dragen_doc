Appendix & References
=====================

Glossary of Key Terms
---------------------

- **ALT contigs**  
  Alternate sequences in the reference genome representing haplotype diversity
  in highly polymorphic regions.

- **Decoy contigs**  
  Additional reference sequences used to absorb multi-mapping reads and reduce
  false-positive variant calls.

- **Hash table**  
  DRAGEN’s prebuilt reference index, enabling FPGA-accelerated seed lookups for
  rapid alignment.

- **GVCF (Genomic VCF)**  
  A variant file format containing both variant calls and reference confidence
  blocks across the genome.

- **UMI (Unique Molecular Identifier)**  
  Short DNA barcode used to distinguish true duplicates from PCR artifacts.

- **VAF (Variant Allele Frequency)**  
  Proportion of sequencing reads supporting the variant allele at a given
  position.

References & Documentation
--------------------------

- Illumina DRAGEN Bio-IT Platform Support:  
  https://support.illumina.com/sequencing/sequencing_software/dragen-bio-it-platform.html

- Illumina DRAGEN DNA Pipeline User Guide (v3.8):  
  https://support.illumina.com/content/dam/illumina-support/documents/documentation/software_documentation/dragen-bio-it-platform/

- DRAGEN Release Notes:  
  https://support.illumina.com/sequencing/sequencing_software/dragen-bio-it-platform/release-notes.html

Example Command-Line Snippets
-----------------------------

**Basic FASTQ alignment and variant calling:**

.. code-block:: bash

   dragen \
     --ref-dir /data/hg38_alt_hash_table \
     --fastq-list sample_fastq.csv \
     --output-dir ./results \
     --output-file-prefix sample1

**Exome sequencing with BED target regions:**

.. code-block:: bash

   dragen \
     --ref-dir /data/hg38_alt_hash_table \
     --fastq-list exome_fastq.csv \
     --vc-target-bed exome_targets.bed \
     --output-dir ./exome_results \
     --output-file-prefix exome1

**Somatic tumor/normal analysis:**

.. code-block:: bash

   dragen \
     --ref-dir /data/hg38_alt_hash_table \
     --tumor-fastq-list tumor.csv \
     --normal-fastq-list normal.csv \
     --enable-somatic \
     --output-dir ./somatic_results \
     --output-file-prefix sampleTN

**Standalone QC run:**

.. code-block:: bash

   dragen \
     --fastq-list sample_fastq.csv \
     --fastqc-only true \
     --output-dir ./qc_only \
     --output-file-prefix sample_qc
