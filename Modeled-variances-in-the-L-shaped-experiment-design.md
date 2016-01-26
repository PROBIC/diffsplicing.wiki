Codes for the Metropolis Hastings algorithm for estimating the variances from the replicated data available at the first time point and propagating the variances to the rest of the time series. 

# Run Metropolis Hastings algorithm to estimate the hyper-parameters alpha and beta:

## Overall gene level:

`mcmc_filenames_in=list("t1_r1.rpkm_gene_scaled","t1_r2.rpkm_gene_scaled","t1_r3.rpkm_gene_scaled")`

`noLines=3811`

`noSkip=0`

`G=6`

`no_iter=1000`

`s1=1 # change for all groups for s1=1,...,G`

`MH(mcmc_filenames_in,noLines,noSkip,G,no_iter,s1)`

Output: t1_r1.rpkm_gene_scaled_params

## Absolute transcript level:

`mcmc_filenames_in=list("t1_r1.rpkm_abstr_scaled","t1_r2.rpkm_abstr_scaled","t1_r3.rpkm_abstr_scaled")`

`noLines=15530`

`noSkip=0`

`G=30`

`no_iter=1000`

`s1=1 # change for all groups for s1=1,...,G`

`MH(mcmc_filenames_in,noLines,noSkip,G,no_iter,s1)`

Output: t1_r1.rpkm_abstr_scaled_params

# Write the means and modelled variances to separate files:
## Overall gene expression level:

`mcmc_filenames_in=list("t2_r1.rpkm_gene_scaled") # apply the same for all "tj_r1.pkm_gene_scaled" for j=2:10`

`noLines=3811`

`noSkip=0`

`G=6`

`param_filename="t1_r1.rpkm_gene_scaled_params"`

`getMeanBiolVar(param_filename,G,mcmc_filenames_in,noLines,noSkip)`

Output: tj_r1.rpkm_gene_scaled_MeanBiolVar

##  Absolute transcript expression level: 

`mcmc_filenames_in=list("t2_r1.rpkm_abstr_scaled") # apply the same for all "tj_r1.pkm_abstr_scaled" for j=2:10`

`noLines=15530`

`noSkip=0`

`G=30`

`param_filename="t1_r1.rpkm_abstr_scaled_params"`

`getMeanBiolVar(param_filename,G,mcmc_filenames_in,noLines,noSkip)`

Output: tj_r1.rpkm_abstr_scaled_MeanBiolVar

##  Relative transcript expression level: 

`mcmc_filenames_in=list("t2_r1.rpkm") # apply the same for all "tj_r1.pkm" for j=2:10`

`noLines=15530`

`noSkip=0`

`T=30`

`param_filename="t1_r1.rpkm_abstr_scaled_params"`

`getMeanBiolVar_tr(param_filename,T,mcmc_filenames_in,noLines,noSkip)`

Output: tj_r1.rpkm_MeanBiolVar_tr