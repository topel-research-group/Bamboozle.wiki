# Using Bamboozle to identify regions suitable for barcoding between samples

## Input
A reference genome and 2+ sorted BAM files
* In future releases, other inputs will be accepted, in line with the rest of Bamboozle's functions

## Output
A BED file containing the coordinates of potential barcode regions, i.e. a SNP-containing region flanked by non-SNP-containing regions

## Usage

`bamboozle.py --barcode -f <REFERENCE> --sortbam <BAMFILE1> <BAMFILE2> <...> -o <OUTFILE> [-q <QUALITY>] [--window_size <X>] [--primer_size <Y>]`

Optional flags:
* `--window_size` - Size of window to scan for SNPs (inc. both forward and reverse primers)
* `--primer_size` - Desired size of primer sites
* `-q` - Desired quality filtering threshold for SNPs

## Pipeline flowchart

![BamboozleFlowChart](https://user-images.githubusercontent.com/17095894/111293182-48614180-8649-11eb-8a11-8eaff1daedc7.png)