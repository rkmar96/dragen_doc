Input QC and Preprocessing
==========================

The DRAGEN DNA Pipeline integrates input validation, read preprocessing, and
comprehensive quality control (QC) reporting. These steps ensure that sequencing
data meets minimum quality thresholds and is suitable for downstream variant calling.

Raw FASTQ Quality Control
-------------------------

Raw FASTQ files are assessed using the **DRAGEN FastQC module**, automatically
executed during map/align runs. Results are stored in
``<PREFIX>.fastqc_metrics.csv``.

**Reported metrics include:**

- Per-base Phred quality profiles
- Read-level mean quality distributions
- Base composition by cycle (A, C, G, T, N)
- GC content and GC bias
- Overrepresented sequences and adapter content
- Read length histograms

.. note::

   To run QC without alignment, use ``--fastqc-only=true`` for a faster
   standalone check.

Preprocessing and Trimming
--------------------------

DRAGEN supports hardware-accelerated trimming to remove artifacts and low-quality
bases. Both hard trimming (bases physically removed) and soft trimming (bases ignored
for alignment but retained in BAM) are available.

**Trimming options:**

- Fixed-length trimming (5′ end)
- Poly-G trimming (enabled by default for two-channel chemistry)
- Quality-based trimming (``--trim-min-quality``)
- Adapter trimming (with ``--trim-adapter-read1``, ``--trim-adapter-read2``)
- Ambiguous base trimming (terminal Ns)
- Minimum/maximum length filtering

Outputs are summarized in ``<PREFIX>.trimmer_metrics.csv``:

- Total reads and bases before/after trimming
- Average bases trimmed per read
- Reads discarded below minimum length
- Residual Poly-G and adapter rates
- Breakdown by trimming strategy

Recommended QC Thresholds
-------------------------

These thresholds serve as practical gates before proceeding to variant calling:

+----------------------+-------------------+
| Metric               | Recommended Value |
+======================+===================+
| % Bases ≥ Q30        | ≥ 85%             |
+----------------------+-------------------+
| Mean Read Length     | 100–150 bp        |
+----------------------+-------------------+
| Adapter Content      | < 5%              |
+----------------------+-------------------+
| GC Content (human)   | 40–45%            |
+----------------------+-------------------+
| Duplication Rate     | < 20%             |
+----------------------+-------------------+
| Post-trim Min Length | ≥ 35 bp           |
+----------------------+-------------------+

Alignment Quality Control
-------------------------

Once reads are aligned, DRAGEN generates ``mapping_metrics.csv`` to summarize
mapping accuracy and artifact detection.

**Metrics include:**

- Total, mapped, and unmapped reads
- Properly paired read percentage
- PCR duplicate rate
- Q30 base percentages post-alignment
- Indel and soft-clipping frequencies
- MAPQ score distribution
- Contamination estimates (optional via reference VCF)

Coverage Evaluation
-------------------

Coverage and uniformity are key indicators of sequencing completeness and
bias. DRAGEN produces:

- ``wgs_coverage_metrics.csv``
- ``wgs_hist.csv``
- ``wgs_overall_mean_cov.csv``
- ``gc_metrics.csv``

**Coverage metrics include:**

- Average genome-wide coverage
- Coverage uniformity across targets
- % genome covered at ≥ 10x
- Chromosome-specific coverage (autosomes, chrX, chrY, MT)
- GC bias and dropout in extreme GC regions
