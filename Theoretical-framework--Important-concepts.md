# Theoretical framework/ Important concepts

## Outside Variants
Outside Variants (OV) are  single nucleotide polymorphism (SNPs) in weak LD with GWAS risk SNPs that physically interact in 3D chromatin (identified through tissue-specific HiC data) with risk SNPs as part of the target gene’s regulatory circuitry.

![](https://github.com/corradin-lab/outside-variants/blob/master/images/wiki/wiki_1.png)

These outside variants explain additional target gene expression variation beyond that of GWAS associated SNPs. Additionally, the clinical risk associated with the GWAS SNPs is considerably modified by the genotype of the outside variant. To learn more about Outside Variants, how they can help explain additional heritability for complex traits, and help elucidate cell type(s) in which each GWAS risk locus exerts a pathogenic effect, please refer to the following papers: 

1. [Modeling disease risk through analysis of physical interactions between genetic variants within chromatin regulatory circuitry](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5083135/)
2. **Cell type specificity of intralocus interactions reveals oligodendrocyte intrinsic mechanisms for multiple sclerosis (Corradin et al, 2019)**

TL,DR version: In short, for any disease, there are multiple GWAS SNPs associated with increased risk at genome-wide significance. **Each** of these GWAS SNP interact with a set of Outside Variants in 3D space. 

## High level overview of our approach
![](https://github.com/corradin-lab/outside-variants/blob/master/images/wiki/wiki_2.png)

Our approach can be summarized in three steps:
1. Identify outside variants that significantly alters risk (generate genetic risk barcode seen in the figure above). **The code in this repository performs this step**
2. Integrate information 3D chromatin and enhancer activity (generate molecular activity barcode seen in the figure above)
3. Compare the two “barcodes” to make pathogenic cell type predictions

## Identify outside variants that significantly alters risk for disease

In the figure below is an example locus that demonstrates how OV can alters disease risk beyond the risk conferred by the GWAS SNP. The bar graph shows odds ratio risk for individuals that have the same GWAS genotype but different OV genotype. We observe that those who have the OV genotype `AA` has significantly increased risk compared to other genotypes and the average risk across all genotypes. In this case, we would  predict that OV genotype `AA` significantly alters risk, while the other two genotypes do not. 
![](https://github.com/corradin-lab/outside-variants/blob/master/images/wiki/wiki_3.png)

Note that in this example, risk is modeled using simple odds ratio as proxy. Another way is to perform linear regression_logistic regression with the genotypes and covariates as features_independent variable and the quantitative trait (continuous) or case_control status (binary) as target_dependent variable. We can use the coefficient of the genotype in question  as an approximation for risk.

## Determine whether the change in risk is statistically significant
How to we determine whether the increase in risk of an OV genotype is statistically significant or not? We use permutation test to generate the null distribution from our empirical distribution and compare the risk observed in our unpermuted data to this null distribution to obtain p-value for effect of outside variant genotype.

To learn more about permutation test in general, please check out the following links:
 * [Resampling (statistics) - Wikipedia](https://en.wikipedia.org/wiki/Resampling_(statistics)#Permutation_tests)
 * http://faculty.washington.edu/kenrice/sisg/SISG-08-06.pdf
 * https://thomasleeper.com/Rcourse/Tutorials/permutationtests.html

To learn more about the specifics of our application of permutation test, check out the [Details]() section on our wiki

**Advantage**
 * By using permutation test, we are agnostic to the mode of interaction between the GWAS SNP and the OV SNP. 
 * We don’t assume that the SNPs are acting independently and additively
 * The p-value we obtain will be the best approximation of the real p-value given the current dataset

**Disadvantage**
 * Permutation tests are computationally heavy, and this burden increases with more complex models of risk and including more covariates. 
 * Since our Bonferroni-corrected threshold can be very low, up to 10 million permutations might be needed. This is computationally heavy and might be too stringent.
