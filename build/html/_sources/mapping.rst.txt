Read Alignment & Mapping Metrics
================================

DRAGEN’s hardware-accelerated mapper delivers high-throughput, accurate alignment
by leveraging FPGA-based seed-and-extend algorithms. This enables rapid processing
of short reads while preserving high sensitivity in complex genomic regions.

Mapping Engine
--------------

- **FPGA-accelerated seed search**: Extracts short subsequences (“seeds”) from
  reads and rapidly locates exact or near-exact matches in the reference genome.
- **ALT-aware mapping**: Ensures correct handling of alternate loci and decoy
  contigs, reducing false positives in highly polymorphic or repetitive regions.
- **Soft/hard clipping support**: Accurately maps reads with adapters, primer
  sequences, or indels at the ends.

BAM Generation and Duplicate Handling
-------------------------------------

- **Sorted BAM output**: Alignments are sorted by reference position during
  runtime; no external post-processing is required.
- **Duplicate marking**: PCR/optical duplicates are identified and flagged
  automatically. For amplicon workflows, duplicate marking is disabled by default
  due to limited unique fragment start sites.
- **Soft trimming**: If trimming is enabled, bases remain in BAM but are ignored
  for alignment, ensuring no data loss.
- **UMI support**: Reads tagged with unique molecular identifiers (UMIs) are
  collapsed during duplicate detection when applicable.

Alignment Statistics
--------------------

Comprehensive alignment QC metrics are output to ``mapping_metrics.csv`` and
related files. Key statistics include:

- **Total input reads** and bases
- **% aligned reads** and properly paired reads
- **Insert size distribution** (mean, standard deviation, histograms)
- **Read depth** across genome or targeted regions
- **PCR duplicate rate** and duplication metrics
- **Coverage statistics** for WGS, WES, or custom panels, including
  - Average depth
  - % targets covered at ≥10x, ≥20x
  - Chromosome-level breakdown
- **Indel counts** and soft-clipping frequency
- **Mapping quality (MAPQ) distribution**

These metrics provide a detailed view of mapping performance, library complexity,
and sequencing efficiency, serving as a foundation for downstream variant calling
and regulatory validation workflows.
