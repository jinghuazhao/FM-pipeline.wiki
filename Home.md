While the pipeline was designed for regional association, this section describes whole-genome association using GCTA which might well be the vehicle to set up those regions.

* [Whole-genome conditional/joint analysis](https://github.com/jinghuazhao/FM-pipeline/wiki/Whole-genome-conditional-joint-analysis)
* [Whole genome analysis using approxmiately independent LD blocks](https://github.com/jinghuazhao/FM-pipeline/wiki/Whole-genome-analysis-using-approximate-LD-blocks).

The use of gene list from the analysis can compare to feeding SNPs and their p values from a GWAS into VEGAS2v2 as illustrated with [vegas2v2.sh](https://github.com/jinghuazhao/FM-pipeline/blob/master/vegas2v2.sh) where `interceptBed` utility from the [bedtools](http://bedtools.readthedocs.io/en/latest/) package is used. Note that instead of the 1000Genomes reference provided, we use our own.

Some changes are required for the command-line version of VEGAS2v2 and noted at the of the script. We don't have
experiences with the pathway analysis option from command-line or [https://vegas2.qimrberghofer.edu.au/](https://vegas2.qimrberghofer.edu.au/). Nevertheless, as indicated in the original VEGAS paper, Liu et al. (2010),

> If a gene contains only one causal variant, then the inclusion of a large number of nonsignificant markers into the gene-based > test will dilute this gene’s significance.

and we perhaps would see an analogy here. However, more broadly software in [PW-pipeline](https://github.com/jinghuazhao/PW-pipeline) can be used and in terms of LD information PASCAL will be useful.

**Suggested Reading**

Deng Y, Pan W. (2018). Improved Use of Small Reference Panels for Conditional and Joint Analysis with GWAS Summary Statistics. Genetics 2018, 209(2):401-408; https://doi.org/10.1534/genetics.118.300813

Schaid DJ, et al. (2018). From genome-wide associations to candidate causal variants by statistical fine-mapping. *Nat Rev Genet*.