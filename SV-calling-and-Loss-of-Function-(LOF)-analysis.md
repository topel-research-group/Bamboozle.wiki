### SVCaller

 - The  within [`SVCaller` pipeline](https://github.com/topel-research-group/Bamboozle/blob/master/modules/sv_caller.py) in `Bamboozle` (`--lof` flag) provides structural variant (SV) calls of aligned, sorted BAM files, as well as their loss-of-function potential.

 - Optionally, the user can previously call SVs on extra sets of mapped reads (e.g. generated to correct an assembly) and use that data to 'mask' (`-M`) the SV calls for the input BAM file.

#### Pipeline Summary:

| # | Step | Program | Input  | Output | Observations |
|---|------|---------|--------|--------|--------------|
| **1** | `CreateSequenceDictionary` | [`GATK`](https://gatk.broadinstitute.org/hc/en-us) | **FASTA** | **SAM** |   |
| **2** | `AddOrReplaceReadGroups` | [`GATK`](https://gatk.broadinstitute.org/hc/en-us)  | **BAM**  | **BAM**  |   |
| **3** | `MarkDuplicates` | [`GATK`](https://gatk.broadinstitute.org/hc/en-us)  | **BAM** | **BAM** |   |
| **4** | `FixMateInformation`| [`GATK`](https://gatk.broadinstitute.org/hc/en-us)  | **BAM** | **BAM** |   |
| **5** | `index`| [`samtools`](http://www.htslib.org/doc/samtools.html) | **BAM** | **BAI** |   |
| **6** | `ValidateSamFile` | [`GATK`](https://gatk.broadinstitute.org/hc/en-us) | **BAM** | **BAM** |   |
| **7** | `HaplotypeCaller` | [`GATK`](https://gatk.broadinstitute.org/hc/en-us) | **BAM** | **VCF** | `-G StandardAnnotation`, `-G StandardHCAnnotation`, `-ERC GVCF`|
| **8** | `intersect` | [`bedtools`](https://bedtools.readthedocs.io/en/latest/) | **VCF** | **VCF** | (Optional) `-v`, `-b`, `-sorted`, `-header` |
| **9** | `-lof` | [`SnpEff`](https://pcingola.github.io/SnpEff/se_introduction/) | **VCF** | **VCF** | SnpEff database in Bamboozle/data/snpeff/Smarinoi.v112 |

#### Processing output:

 - Users are free to filter their outputs with available tools ([`SnpSift`](https://pcingola.github.io/SnpEff/ss_introduction/), [`VCFtools`](http://vcftools.sourceforge.net/man_latest.html). However, a [script](https://github.com/topel-research-group/Bamboozle/blob/master/scripts/std_q_g_filter.py) is made available in the `Bamboozle` repository to filter output **VCFs** with `SnpSift` according to zygosity, quality and read depth.

 - An utility [script](https://github.com/topel-research-group/Bamboozle/blob/master/scripts/lof_utility.py) is also provided to parse filtered outputs from the previous script into a **TSV** with the numbers of LOF mutations per gene per sample, given a **GFF** (reference gene models) and a **VCF**.
