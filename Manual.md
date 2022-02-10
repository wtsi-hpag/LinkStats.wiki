# Usage
```
LinkStats [OPTIONS] COMMAND1 [ARGS]... [COMMAND2 [ARGS]...]...

Options:
  -t, --threads INTEGER RANGE    Number of threads to use. Default=4.  [x>=1]
  -m, --min_reads INTEGER RANGE  Minimum reads per molecule for analysis,
                                 multiple values possible. Default=(1, 3, 5,
                                 10).  [x>=1]
  --version                      Show the version and exit.
  --help                         Show help message and exit.

Commands:
  cov-gap-hist-data  Read in coverage gap histogram data from a CSV FILE.
  coverage-data      Read in coverage gap data from a CSV FILE.
  mol-len-hist-data  Read in molecule length histogram data from a CSV FILE.
  molecule-data      Read in molecular data from a CSV FILE.
  sam-data           Read SAM/BAM/CRAM data from PATH.
  save-csvs          Saves summary, molecule, coverage or histogram data to CSV files at PREFIX_.
  save-plots         Generates plots from any histogram data and saves them at PREFIX_.
```
## Main Options
`-t, --threads` Maximum number of computational threads to use (defaults to 4). <br />
`-m, --min_reads` Minimum number of reads for a barcode grouping to be classified as a molecule. Multiple values are allowed, resulting in multiple molecule definitions / classifications, which will be reflected in the downstream statistics (defaults to 1, 3, 5, and 10).
### Example
```bash
> LinkStats -t 16 -m 5 -m 10 COMMAND1 [ARGS]... [COMMAND2 [ARGS]...] ...
```
Uses 16 threads and sets two definitions for the minimum reads per molecule: 5 or 10.