# Compute the means and variances after isometric log (as well as unlogged) ratio transformation has been applied to the relative expression levels:

`indexFile="tr_indices"`

`mcmcFileName="t1_r1.rpkm_reltr_scaled" # apply the same for all tj_r1.rpkm_reltr_scaled for j=1:10`

`noSkip=0`

`start_line=1`

`end_line=15530`

`getgene_trratios_iso(indexFile,mcmcFileName,noSkip,start_line,end_line,"\t")`

Output: tj_r1.rpkm_reltr_scaled_MeanTecVar_iso_tr and tj_r1.rpkm_reltr_scaled_MeanTecVar_logiso_tr