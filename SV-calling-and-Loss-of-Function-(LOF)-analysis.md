### SVCaller

 - The  within [`SVCaller` pipeline](https://github.com/topel-research-group/Bamboozle/blob/master/modules/sv_caller.py) in `Bamboozle` (`--lof` flag) provides structural variant (SV) calls of aligned, sorted BAM files, as well as their loss-of-function potential.

 - Optionally, the user can previously call SVs on extra sets of mapped reads (e.g. generated to correct an assembly) and use that data to 'mask' (`-M`) the SV calls for the input BAM file.

#### Pipeline Summary:

| # | Step | Program | Input  | Output | Observations |
|---|------|---------|--------|--------|--------------|
| **1** | GATK Reference dictionary | [GATK](https://gatk.broadinstitute.org/hc/en-us) | FASTA | SAM |   |
| **2** | `AddOrReplaceReadGroups` | [GATK](https://gatk.broadinstitute.org/hc/en-us)  | BAM  | BAM  |   |
| **3** | `MarkDuplicates` | [GATK](https://gatk.broadinstitute.org/hc/en-us)  | BAM  | BAM |   |
| **4** | `FixMateInformation`| [GATK](https://gatk.broadinstitute.org/hc/en-us)  | BAM | BAM |   |
| **5** | `index`| [`samtools`](http://www.htslib.org/doc/samtools.html) | BAM | BAI |   |
| **6** | `ValidateSamFile` | [GATK](https://gatk.broadinstitute.org/hc/en-us) | BAM | BAM |   |
| **7** | `HaplotypeCaller` | [GATK](https://gatk.broadinstitute.org/hc/en-us) | BAM | VCF |'-G', 'StandardAnnotation',	'-G', 'StandardHCAnnotation',		'-ERC', 'GVCF'|
| **8** | `intersect` | [bedtools](https://bedtools.readthedocs.io/en/latest/) | VCF | VCF | '-v','-b', '-sorted', '-header' (Optional) |
| **9** | '-lof` | [SnpEff](https://pcingola.github.io/SnpEff/se_introduction/) | VCF | VCF | SnpEff database in Bamboozle/data/snpeff/Smarinoi.v112 |
