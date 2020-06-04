### SVCaller

 - The `SVCaller` pipeline within `Bamboozle` (`--lof` flag) provides structural variant (SV) calls of aligned, sorted BAM files, as well as their loss-of-function potential.
 - Optionally, the user can import a VCF (or .bam that can be called, annotated?) of extra reads used to correct an assembly that can be used to 'mask'
 the SV calls for the input BAM file.

#### Pipeline Summary:

| # | Step | Program | Input  | Output | Observations |
|---|------|---------|--------|--------|--------------|
| **1** | BAM file sorting | [samtools](http://samtools.github.io/)  | BAM  | sorted BAM  | only if unsorted BAM input  |
| **2** | SV calling | [GRIDSS](https://github.com/PapenfussLab/gridss)  | sorted BAM  | VCF |   |
| **3** | Masking | [bedtools](https://bedtools.readthedocs.io/en/latest/#)  | VCF | VCF | Optional  |
| **4** | Annotation | [R](https://cran.r-project.org/) | VCF | VCF | (script taken from [here](https://github.com/PapenfussLab/gridss/blob/master/example/simple-event-annotation.R))
| **5** | Loss-of-function prediction | [SnpEff](http://snpeff.sourceforge.net/) | VCF | VCF, TSV | |
