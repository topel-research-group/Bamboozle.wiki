# Using Bamboozle to identify regions suitable for barcoding between samples

## Input
Required:
* A reference genome in FASTA format
* A sorted BAM file for each individual
  * In future releases, other inputs will be accepted, in line with the rest of Bamboozle's functions

Optional (will be generated if not supplied):
* A VCF file for each individual
* If the organism is diploid, phased BAM files and their respective VCF files

## Output
* A BED file containing the coordinates of potential barcode regions
* A tab-separated CSV file containing additional information on the potential barcode regions (coordinates, min./max. differences between strains, reference sequences for conserved and variable regions)
* A FASTA file for each potential barcode region, containing the sequence(s) for each individual at the given locus

## Usage

```
bamboozle.py barcode -f <ref> -b <bam1> <bam2> ... <bamN> -o <prefix> --ploidy {haploid | diploid} \
[-q <quality> --window_size <window_size> --primer_size <primer_size> -t <threads> --resume -v]
```
|  Required flags   |                                                                         |
|-------------------|-------------------------------------------------------------------------|
| `-f, --ref`       | Reference genome in FASTA format                                        |
| `-b, --bamfile`   | Alignment file in BAM format (one per individual, space-separated list) |
| `-o, --outprefix` | Prefix for output files                                                 |
| `--ploidy`        | Ploidy of the target organism (either `haploid` or `diploid`)           |

| Optional flags  |                                                                                        | Default |
|-----------------|----------------------------------------------------------------------------------------|---------|
| `-q, --quality` | Quality score filtering threshold for variants                                         |    20   |
| `--window_size` | Size of window to scan for variants (inc. terminal conserved regions ['primer sites']) |   500   |
| `--primer_size` | Size of desired conserved regions at each end of the variable region                   |    21   |
| `-t, --threads` | Number of threads for parallelisation                                                  |     1   |
| `--resume`      | If a run is interrupted, use this flag to resume                                       |     -   |
| `-v, --verbose` | Run in verbose mode                                                                    |     -   |

## Pipeline flowchart

![BamboozleFlowChart](https://user-images.githubusercontent.com/17095894/111293182-48614180-8649-11eb-8a11-8eaff1daedc7.png)