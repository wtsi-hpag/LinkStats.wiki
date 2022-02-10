# About
LinkStats collects, compiles and processes QC statistics on algined barcoded genomic reads. It produces CSV reports and graphical plots.

## Overview
![Overview](https://raw.githubusercontent.com/wiki/wtsi-hpag/LinkStats/Linked-Read%20QC.svg)

LinkStats consists of a three-stage pipeline:
1. Read any input SAM/BAM/CRAM data sources and compile linked-read data.
   * Optionally output summary and/or molecule and/or coverage data as CSV files.
2. Process data into histograms.
   * Optionally read in additional molecule and/or coverage data from CSV files.
   * Optionally ouput histogram data as CSV files.
3. Create plots from histogram data.
   * Optionally input additional histogram data from CSV files.

# Usage Example
```bash
> LinkStats sam-data sample_reads.cram save-csvs results/csvs/sample save-plots results/plots/sample
```
This reads alignment data from the file `sample_reads.cram`, saves summary data to the directory `results/csvs` with the prefix **sample_** and saves histogram plots to the directory `results/plots` with the prefix **sample_**. See [manual](https://github.com/wtsi-hpag/LinkStats/wiki/Manual) for detailed usage instructions.

# Alignment Data Requirments
Alignment data must be coordinate-sorted SAM data with barcodes as `BX:Z:` tags. Optional, additional barcode grouping can be made by `MI:i` tags. Sample names are taken from `SM:Z:` (preferably) or `RG:Z:` tags if present, or can be set with a command-line option. 