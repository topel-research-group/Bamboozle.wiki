# Functions for obtaining statistics from BAM files
**While a sorted BAM file (**`--sortbam <SORTED BAM>`**) is the preferred input for these functions, they will also accept:**
* **An unsorted BAM file (**`-b <UNSORTED BAM>`**)**
* **A combination of a reference and forward/reverse reads  
(**`-f <REFERENCE> -F <FORWARD READS> -R <REVERSE READS>`**)**

**In the scripts below, all three of the above options will be collectively referred to as** `<INPUT>`

## `--coverage`
**Print a statistic for what percentage of bases in an assembly have ≥Nx coverage**  

`bamboozle.py --coverage <INPUT> [-c <CONTIG>] [-d <THRESHOLD>] [-o <OUTFILE>] [--gff <GFF>] [-v]`

Optional flags:
* `-c` - will report the statistic for the specified contig only
* `-d` - defines the threshold above which to report bases (by default, this function reports the percentage of bases with ≥20x coverage)
* `-o` - if an output file is specified, a BED file of all windows above the coverage threshold will be generated
* `--gff` - if a GFF file is specified in addition to the output file, labels will be added to the BED file identifying any gene models overlapping the high-coverage windows (this flag will cause an error without `-o`)
* `-v` - verbose output

Notes:
* Requires a version of [samtools](http://www.htslib.org/) which supports `samtools depth -aa`
* Percentage values are rounded to 3 decimal places

## `--consensus`
**Extract the consensus sequence of aligned reads from a specific region of the reference sequence (work in progress)**

`bamboozle.py --consensus -f <REFERENCE> <INPUT> -c <CONTIG> -a <RANGE>`

Notes:
* This function needs fixing...

## `--zero`
**Find areas of zero coverage and print the reference sequence, along with a GC percentage**

`bamboozle.py --zero -f <REFERENCE> <INPUT> -c <CONTIG> [-v]`

Optional flags:
* `-v` - verbose output

Notes:
* Percentage values are rounded to 3 decimal places

## `--deletion1`
**Identify deletions and print each individual position**

`bamboozle.py --deletion1 <INPUT> [-c <CONTIG>] [-v]`

Optional flags:
* `-c` - will report deletions for the specified contig only
* `-v` - verbose output
* `-t` - set the base threshold used to assess deletions (default: 20x)
  * **Note - this has not been extensively tested, so use with caution**

Notes:
* Requires a version of [samtools](http://www.htslib.org/) which supports `samtools depth -aa`

## `--deletion2`
**Identify deletions and combine adjacent positions into discrete events**

`bamboozle.py --deletion2 <INPUT> [-c <CONTIG>] [-v]`

Optional flags:
* `-c` - will report deletions for the specified contig only
* `-v` - verbose output
* `-t` - set the base threshold used to assess deletions (default: 20x)
  * **Note - this has not been extensively tested, so use with caution**

Notes:
* Requires a version of [samtools](http://www.htslib.org/) which supports `samtools depth -aa`

## `--deletion3`
**Identify deletions and only report events resulting in a frameshift**

`bamboozle.py --deletion3 <INPUT> [-c <CONTIG>] [-v]`

Optional flags:
* `-c` - will report deletions for the specified contig only
* `-v` - verbose output
* `-t` - set the base threshold used to assess deletions (default: 20x)
  * **Note - this has not been extensively tested, so use with caution**

Notes:
* Requires a version of [samtools](http://www.htslib.org/) which supports `samtools depth -aa`

## `--deletionx`
**Identify deletions occurring within exons, when provided with a .bed file of exons**

`bamboozle.py --deletionx <INPUT> -x <EXONS> [-c <CONTIG>] [-v]`

Optional flags:
* `-c` - will report deletions for the specified contig only
* `-v` - verbose output
* `-t` - set the base threshold used to assess deletions (default: 20x)
  * **Note - this has not been extensively tested, so use with caution**

Notes:
* Requires a version of [samtools](http://www.htslib.org/) which supports `samtools depth -aa`

## `--homohetero`
**Compare coverage between a deletion and the previous position, to try and determine whether the deletion is homozygous or heterozygous**

`bamboozle.py --homohetero <INPUT> [-c <CONTIG>] [-v]`

Optional flags:
* `-c` - will report deletions for the specified contig only
* `-v` - verbose output
* `-t` - set the base threshold used to assess deletions (default: 20x)
  * **Note - this has not been extensively tested, so use with caution**

Notes:
* Requires a version of [samtools](http://www.htslib.org/) which supports `samtools depth -aa`
* This currently generates an (automatically-deleted) intermediate file

## `--median`
`--complex` - **Find regions which differ from the contig median by +/- 50%, and output them in .bed format**  
`--simple` - **Report the median of one or all contigs, and output it/them in .txt format**

`bamboozle.py --median --complex <INPUT> [-c <CONTIG>] > <output.bed>`  
`bamboozle.py --median --simple <INPUT> [-c <CONTIG>] > <output.txt>`

Optional flags:
* `-c` - will report statistics for the specified contig only

Notes:
* Requires a version of [samtools](http://www.htslib.org/) which supports `samtools depth -aa`

## `--long_coverage`
**Identify the longest stretch in a given contig which has coverage between two specified limits**

`bamboozle.py --long_coverage <INPUT> -c <CONTIG> -l <LOWER LIMIT> <UPPER LIMIT>`

Notes:
* Requires a version of [samtools](http://www.htslib.org/) which supports `samtools depth -aa`