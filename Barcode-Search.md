# Using Bamboozle to identify regions suitable for barcoding between samples

## Input

|              Required              |           File format            |                       Notes                        |
|------------------------------------|----------------------------------|----------------------------------------------------|
| Reference genome                   |          FASTA format            |                         -                          |
| Alignment file for each individual | Sorted BAM format - `infile.bam` | Other formats will be supported in future releases |
  
  
  
|        Optional (will be generated if not supplied)         |  File format/naming convention  |                        Notes                       |
|-------------------------------------------------------------|---------------------------------|----------------------------------------------------|
| Variant-calling file for each individual                    |          `infile.vcf`           |                          -                         |
| **If diploid** - phased alignment files for each individual | `infile.0.bam` + `infile.1.bam` | Naming convention based on `samtools phase` output |
| **If diploid** - variant-calling files for each phased BAM  | `infile.0.vcf` + `infile.1.vcf` |                          -                         |

Note - optional files should be in the same directory as the alignment file upon which they're based.  
i.e. If the input file `infile.bam` is in the directory `sample1/`, Bamboozle will also look in `sample1/` for `infile.vcf`, `infile.0.bam`, `infile.1.bam`, `infile.0.vcf`, and `infile.1.vcf`

## Output

|        File             |                                          Description                                                     |
|-------------------------|----------------------------------------------------------------------------------------------------------|
| `<outprefix>.bed`       | A BED file containing the coordinates of potential barcode regions                                       |
| `<outprefix>.txt`       | A tab-separated CSV file containing additional information on the potential barcode regions (coordinates, min./max. differences between strains, reference sequences for conserved and variable regions) |
| `<outprefix>_alleles/`  | A directory containing a FASTA file for each potential barcode region                                    |
| `<locus>_alleles.fasta` | A FASTA file in `<outprefix>_alleles/` containing the sequence(s) for each individual at the given locus |
| `barcoding.<date>.log`  | A log file giving details about loci identified at each step in the analysis                             |
| `time.log`              | A log file showing the time taken for each step in the analysis                                          |

## Usage

```
bamboozle.py barcode -f <ref> -b <bam1> <bam2> ... <bamN> -o <prefix> --ploidy {haploid | diploid} \
[-q <quality> --window_size <window_size> --primer_size <primer_size> --badcov <badcov> -t <threads> --resume -v]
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
| `--badcov`      | Number of high/low coverage bases allowed per window                                   |    10   |
| `-t, --threads` | Number of threads for parallelisation                                                  |     1   |
| `--resume`      | If a run is interrupted, use this flag to resume                                       |     -   |
| `-v, --verbose` | Run in verbose mode                                                                    |     -   |

## Pipeline flowchart

![BamboozleFlowChart](https://user-images.githubusercontent.com/17095894/111293182-48614180-8649-11eb-8a11-8eaff1daedc7.png)