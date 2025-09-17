Preparing Your Data & References
================================
The DRAGEN DNA Pipeline supports multiple sequencing data formats and reference
genome configurations, enabling flexibility across WGS, WES, and targeted panel
applications. Proper preparation of input files and references is essential to
achieve accurate mapping, alignment, and variant calling.

Supported Input Types
---------------------

The following input formats are accepted:

- **FASTQ**: Raw sequencing reads (uncompressed, gzip/bgzip, or ORA-compressed).
- **BAM/CRAM**: Aligned or unaligned reads. Existing alignments are ignored;
  DRAGEN realigns input data.
- **VCF/gVCF**: For downstream annotation, filtering, or joint calling.
- **BCL (via cBCL)**: Native Illumina sequencing output converted with cBCL.

.. note::

   When using BAM/CRAM as input:

   - Files must be sorted and include correct pairing information.
   - Sample metadata such as ``RGID`` and ``RGSM`` must be provided at run time.

Paired-End vs Single-End
------------------------

- **Paired-End Reads**

  - Input can be supplied as two FASTQ files (R1/R2) or a single interleaved FASTQ.
  - DRAGEN aligns ends independently, then evaluates insert size and orientation
    to select proper pairs.
  - Automatic insert-size detection is enabled by default; users may override
    with mean/SD parameters.

- **Single-End Reads**

  - Fully supported, though certain workflows (e.g., UMI-based analysis) require paired-end data.
  - For single FASTQ input, DRAGEN requires a single library ID (``--RGID``),
    since library separation cannot be inferred automatically.

Reference Genome Setup
----------------------

DRAGEN uses FPGA-accelerated **hash tables** derived from reference FASTA files.
These must be built in advance with the ``--build-hash-table`` command or
downloaded from Illumina.

Key considerations:

- **ALT contigs**: For GRCh38 and hg19, ALT-aware liftover hash tables are
  required for proper variant calling in complex regions.
- **Decoy sequences**: Optional contigs (e.g., hs37d5) reduce false positives
  in repetitive regions. Enabled with ``--vc-enable-decoy-contigs``.
- **Custom references**: Users can build hash tables from any FASTA, with
  configurable seed length and memory parameters. Once loaded, references
  remain resident in memory until reboot, enabling faster re-runs.

WGS, WES, and Custom Panels
---------------------------

- **Whole Genome Sequencing (WGS)**

  - Requires full genome hash table (GRCh38, hg19, or hs37d5).
  - Coverage supported up to 300x.
  - Prebuilt noise BED files are available for germline WGS.

- **Whole Exome Sequencing (WES)**

  - Requires a BED file specifying capture targets (``--vc-target-bed``).
  - Illumina provides optimized exome BEDs with systematic noise profiles
    (e.g., TruSeq, IDT).

- **Targeted Panels & Amplicons**

  - Custom BED files required (``--amplicon-target-bed`` or ``--vc-target-bed``).
  - Primer sequences are soft-clipped during alignment to avoid false positives.
  - Duplicate marking is disabled by default in amplicon workflows due to
    limited fragment start sites.
