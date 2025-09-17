Troubleshooting & Best Practices
================================

This section highlights common issues encountered when running the DRAGEN DNA
Pipeline and provides guidance on interpreting logs, diagnosing errors, and
optimizing pipeline performance.

Common Pitfalls
---------------

- **Poor alignment rates**
  - Reads may not align if the wrong reference genome build is used.
  - Check for adapter contamination or poor-quality base calls in FASTQ.
  - Ensure correct handling of paired-end vs single-end inputs.

- **Mismatched reference**
  - Input BAM/FASTQ must match the reference genome (e.g., GRCh38 vs hg19).
  - ALT-aware and decoy-aware references should be used for complex regions.
  - Verify that hash tables correspond to the intended FASTA reference.

- **Low coverage or uneven depth**
  - May result from poor library prep or under-sequencing.
  - Evaluate coverage metrics in ``wgs_coverage_metrics.csv``.
  - Check for GC dropout or capture inefficiency in WES/panel assays.

Understanding Logs and Exit Codes
---------------------------------

DRAGEN produces detailed logs for each run, with both runtime messages and
summary reports.

- **Run logs** report command-line arguments, resource usage, and module status.
- **Exit codes** indicate run completion:
  - ``0`` — Successful run
  - ``1`` — General error (check logs for details)
  - ``2`` — Input file or reference issue (e.g., missing FASTQ/BAM, invalid hash table)
  - ``3`` — Hardware or license problem

.. note::

   Use ``--enable-logging=true`` for expanded logs including timing breakdowns.

Detecting Decoding Errors & Hash Table Issues
---------------------------------------------

- **Decoding errors**
  - Typically caused by corrupted FASTQ/BAM or incomplete BCL-to-FASTQ conversion.
  - Look for warnings in FastQC reports (unexpected symbols, truncated reads).
  - Verify file integrity with checksums be
