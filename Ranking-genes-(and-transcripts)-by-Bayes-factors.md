In order to rank the genes and transcripts (in absolute and relative expression levels) according to the level of their temporal activity, we fit two GP models - one time-dependent, other time-independent, and compute the Bayes factors:
# Overall gene expression levels: 

## GPs with BitSeq variances :

`dataFileNames=list('t1_r1.rpkm_gene_scaled_MeanTecVar','t1_r2.rpkm_gene_scaled_MeanTecVar','t1_r3.rpkm_gene_scaled_MeanTecVar','t2_r1.rpkm_gene_scaled_MeanTecVar','t2_r2.rpkm_gene_scaled_MeanTecVar','t2_r3.rpkm_gene_scaled_MeanTecVar','t3_r1.rpkm_gene_scaled_MeanTecVar','t3_r2.rpkm_gene_scaled_MeanTecVar','t3_r3.rpkm_gene_scaled_MeanTecVar','t4_r1.rpkm_gene_scaled_MeanTecVar','t4_r2.rpkm_gene_scaled_MeanTecVar','t4_r3.rpkm_gene_scaled_MeanTecVar','t5_r1.rpkm_gene_scaled_MeanTecVar','t5_r2.rpkm_gene_scaled_MeanTecVar','t5_r3.rpkm_gene_scaled_MeanTecVar','t6_r1.rpkm_gene_scaled_MeanTecVar','t6_r2.rpkm_gene_scaled_MeanTecVar','t6_r3.rpkm_gene_scaled_MeanTecVar','t7_r1.rpkm_gene_scaled_MeanTecVar','#t7_r2.rpkm_gene_scaled_MeanTecVar','t7_r3.rpkm_gene_scaled_MeanTecVar','t8_r1.rpkm_gene_scaled_MeanTecVar','t8_r2.rpkm_gene_scaled_MeanTecVar','t8_r3.rpkm_gene_scaled_MeanTecVa#r','t9_r1.rpkm_gene_scaled_MeanTecVar','t9_r2.rpkm_gene_scaled_MeanTecVar','t9_r3.rpkm_gene_scaled_MeanTecVar','t10_r1.rpkm_gene_scaled_MeanTecVar','t10_r2.rpkm_gene_scaled_MeanTecVar','t10_r3.rpkm_gene_scaled_MeanTecVar') # adjust if different number of replicates  used`

`s1=1`

`s2=3811`

`meanInd=list(1)`

`varInd=list(2)`

`resultFileName="res/gene_tec_GPsummary"`

`varType="gene"`

`fixV=1`

`maxtecbiol=0`

`getBF(dataFileNames,s1,s2,meanInd,varInd,resultFileName,varType,fixV,maxtecbiol)`

## GPs with modeled variances:

`dataFileNames=list()`

`s1=1`

`s2=3811`

`meanInd=list(1)`

`varInd=list(2)`

`resultFileName="res/gene_modeled_GPsummary"`

`varType="gene"`

`fixV=1`

`maxtecbiol=1`

`getBF(dataFileNames,s1,s2,meanInd,varInd,resultFileName,varType,fixV,maxtecbiol)`


## GPs without fixed variances (naive):

`dataFileNames=list('t1_r1.rpkm_gene_scaled_MeanTecVar','t1_r2.rpkm_gene_scaled_MeanTecVar','t1_r3.rpkm_gene_scaled_MeanTecVar','t2_r1.rpkm_gene_scaled_MeanTecVar','t2_r2.rpkm_gene_scaled_MeanTecVar','t2_r3.rpkm_gene_scaled_MeanTecVar','t3_r1.rpkm_gene_scaled_MeanTecVar','t3_r2.rpkm_gene_scaled_MeanTecVar','t3_r3.rpkm_gene_scaled_MeanTecVar','t4_r1.rpkm_gene_scaled_MeanTecVar','t4_r2.rpkm_gene_scaled_MeanTecVar','t4_r3.rpkm_gene_scaled_MeanTecVar','t5_r1.rpkm_gene_scaled_MeanTecVar','t5_r2.rpkm_gene_scaled_MeanTecVar','t5_r3.rpkm_gene_scaled_MeanTecVar','t6_r1.rpkm_gene_scaled_MeanTecVar','t6_r2.rpkm_gene_scaled_MeanTecVar','t6_r3.rpkm_gene_scaled_MeanTecVar','t7_r1.rpkm_gene_scaled_MeanTecVar','t7_r2.rpkm_gene_scaled_MeanTecVar','t7_r3.rpkm_gene_scaled_MeanTecVar','t8_r1.rpkm_gene_scaled_MeanTecVar','t8_r2.rpkm_gene_scaled_MeanTecVar','t8_r3.rpkm_gene_scaled_MeanTecVar','t9_r1.rpkm_gene_scaled_MeanTecVar','t9_r2.rpkm_gene_scaled_MeanTecVar','t9_r3.rpkm_gene_scaled_MeanTecVar','t10_r1.rpkm_gene_scaled_MeanTecVar','t10_r2.rpkm_gene_scaled_MeanTecVar','t10_r3.rpkm_gene_scaled_MeanTecVar') # adjust if different number of replicates  used`

`s1=1`

`s2=3811`

`meanInd=list(1)`

`varInd=list(2)`

`resultFileName="res/gene_novar_GPsummary"`

`varType="gene"`

`fixV=0`

`maxtecbiol=0`

`getBF(dataFileNames,s1,s2,meanInd,varInd,resultFileName,varType,fixV,maxtecbiol)`

# Absolute transcript expression levels:

## GPs with BitSeq variances :

`dataFileNames=list('t1_r1.rpkm_abstr_scaled_MeanTecVar','t1_r2.rpkm_abstr_scaled_MeanTecVar','t1_r3.rpkm_abstr_scaled_MeanTecVar','t2_r1.rpkm_abstr_scaled_MeanTecVar','t2_r2.rp#km_abstr_scaled_MeanTecVar','t2_r3.rpkm_abstr_scaled_MeanTecVar','t3_r1.rpkm_abstr_scaled_MeanTecVar','t3_r2.rpkm_abstr_scaled_MeanTecVar','t3_r3.rpkm_abstr_scaled_MeanTecVar','t4_r1.rpkm_abstr_scaled_MeanTecVar','t4_r2.rpkm_abstr_scaled_MeanTecVar','t4_r3.rpkm_abstr_scaled_MeanTecVar','t5_r1.rpkm_abstr_scaled_MeanTecVar','t5_r2.rpkm_abstr_scaled_Mea#nTecVar','t5_r3.rpkm_abstr_scaled_MeanTecVar','t6_r1.rpkm_abstr_scaled_MeanTecVar','t6_r2.rpkm_abstr_scaled_MeanTecVar','t6_r3.rpkm_abstr_scaled_MeanTecVar','t7_r1.rpkm_abstr_scaled_MeanTecVar','t7_r2.rpkm_abstr_scaled_MeanTecVar','t7_r3.rpkm_abstr_scaled_MeanTecVar','t8_r1.rpkm_abstr_scaled_MeanTecVar','t8_r2.rpkm_abstr_scaled_MeanTecVar','t8_r3.rpk#m_abstr_scaled_MeanTecVar','t9_r1.rpkm_abstr_scaled_MeanTecVar','t9_r2.rpkm_abstr_scaled_MeanTecVar','t9_r3.rpkm_abstr_scaled_MeanTecVar','t10_r1.rpkm_abstr_scaled_MeanTecVar','t10_r2.rpkm_abstr_scaled_MeanTecVar','t10_r3.rpkm_abstr_scaled_MeanTecVar') # adjust if different number of replicates  used`

`s1=1`

`s2=15530`

`meanInd=list(1)`

`varInd=list(2)`

`resultFileName="res/abstr_tec_GPsummary"`

`varType="abstr"`

`fixV=1`

`maxtecbiol=0`

`getBF(dataFileNames,s1,s2,meanInd,varInd,resultFileName,varType,fixV,maxtecbiol)`

## GPs with modeled variances:

`dataFileNames=list()`

`s1=1`

`s2=15530`

`meanInd=list(1)`

`varInd=list(2)`

`resultFileName="res/abstr_modeled_GPsummary"`

`varType="abstr"`

`fixV=1`

`maxtecbiol=1`

`getBF(dataFileNames,s1,s2,meanInd,varInd,resultFileName,varType,fixV,maxtecbiol)`

## GPs without fixed variances (naive):

`dataFileNames=list('t1_r1.rpkm_abstr_scaled_MeanTecVar','t1_r2.rpkm_abstr_scaled_MeanTecVar','t1_r3.rpkm_abstr_scaled_MeanTecVar','t2_r1.rpkm_abstr_scaled_MeanTecVar','t2_r2.rpkm_abstr_scaled_MeanTecVar','t2_r3.rpkm_abstr_scaled_MeanTecVar','t3_r1.rpkm_abstr_scaled_MeanTecVar','t3_r2.rpkm_abstr_scaled_MeanTecVar','t3_r3.rpkm_abstr_scaled_MeanTecVar','t4_r1.rpkm_abstr_scaled_MeanTecVar','t4_r2.rpkm_abstr_scaled_MeanTecVar','t4_r3.rpkm_abstr_scaled_MeanTecVar','t5_r1.rpkm_abstr_scaled_MeanTecVar','t5_r2.rpkm_abstr_scaled_MeanTecVar','t5_r3.rpkm_abstr_scaled_MeanTecVar','t6_r1.rpkm_abstr_scaled_MeanTecVar','t6_r2.rpkm_abstr_scaled_MeanTecVar','t6_r3.rpkm_abstr_scaled_MeanTecVar','t7_r1.rpkm_abstr_scaled_MeanTecVar','t7_r2.rpkm_abstr_scaled_MeanTecVar','t7_r3.rpkm_abstr_scaled_MeanTecVar','t8_r1.rpkm_abstr_scaled_MeanTecVar','t8_r2.rpkm_abstr_scaled_MeanTecVar','t8_r3.rpkm_abstr_scaled_MeanTecVar','t9_r1.rpkm_abstr_scaled_MeanTecVar','t9_r2.rpkm_abstr_scaled_MeanTecVar','t9_r3.rpkm_abstr_scaled_MeanTecVar','t10_r1.rpkm_abstr_scaled_MeanTecVar','t10_r2.rpkm_abstr_scaled_MeanTecVar','t10_r3.rpkm_abstr_scaled_MeanTecVar') # adjust if different number of replicates  used`

`s1=1`

`s2=15530`

`meanInd=list(1)`

`varInd=list(2)`

`resultFileName="res/abstr_novar_GPsummary"`

`varType="abstr"`

`fixV=0`

`maxtecbiol=0`

`getBF(dataFileNames,s1,s2,meanInd,varInd,resultFileName,varType,fixV,maxtecbiol)`


# Relative transcript expression levels:

## GPs with BitSeq variances :

`dataFileNames=list('t1_r1.rpkm_reltr_scaled_MeanTecVar','t1_r2.rpkm_reltr_scaled_MeanTecVar','t1_r3.rpkm_reltr_scaled_MeanTecVar','t2_r1.rpkm_reltr_scaled_MeanTecVar','t2_r2.rp#km_reltr_scaled_MeanTecVar','t2_r3.rpkm_reltr_scaled_MeanTecVar','t3_r1.rpkm_reltr_scaled_MeanTecVar','t3_r2.rpkm_reltr_scaled_MeanTecVar','t3_r3.rpkm_reltr_scaled_MeanTecVar','t4_r1.rpkm_reltr_scaled_MeanTecVar','t4_r2.rpkm_reltr_scaled_MeanTecVar','t4_r3.rpkm_reltr_scaled_MeanTecVar','t5_r1.rpkm_reltr_scaled_MeanTecVar','t5_r2.rpkm_reltr_scaled_Mea#nTecVar','t5_r3.rpkm_reltr_scaled_MeanTecVar','t6_r1.rpkm_reltr_scaled_MeanTecVar','t6_r2.rpkm_reltr_scaled_MeanTecVar','t6_r3.rpkm_reltr_scaled_MeanTecVar','t7_r1.rpkm_reltr_scaled_MeanTecVar','t7_r2.rpkm_reltr_scaled_MeanTecVar','t7_r3.rpkm_reltr_scaled_MeanTecVar','t8_r1.rpkm_reltr_scaled_MeanTecVar','t8_r2.rpkm_reltr_scaled_MeanTecVar','t8_r3.rpk#m_reltr_scaled_MeanTecVar','t9_r1.rpkm_reltr_scaled_MeanTecVar','t9_r2.rpkm_reltr_scaled_MeanTecVar','t9_r3.rpkm_reltr_scaled_MeanTecVar','t10_r1.rpkm_reltr_scaled_MeanTecVar','t10_r2.rpkm_reltr_scaled_MeanTecVar','t10_r3.rpkm_reltr_scaled_MeanTecVar')  # adjust if different number of replicates  used`

`s1=1`

`s2=15530`

`meanInd=list(1)`

`varInd=list(2)`

`resultFileName="res/reltr_tec_GPsummary"`

`varType="reltr"`

`fixV=1`

`maxtecbiol=0`

`getBF(dataFileNames,s1,s2,meanInd,varInd,resultFileName,varType,fixV,maxtecbiol)`


## GPs with modeled variances:

`dataFileNames=list()`

`s1=1`

`s2=15530`

`meanInd=list(1)`

`varInd=list(2)`

`resultFileName="res/reltr_modeled_GPsummary"`

`varType="reltr"`

`fixV=1`

`maxtecbiol=1`

`getBF(dataFileNames,s1,s2,meanInd,varInd,resultFileName,varType,fixV,maxtecbiol)`


## GPs without fixed variances (naive):


`dataFileNames=list('t1_r1.rpkm_reltr_scaled_MeanTecVar','t1_r2.rpkm_reltr_scaled_MeanTecVar','t1_r3.rpkm_reltr_scaled_MeanTecVar','t2_r1.rpkm_reltr_scaled_MeanTecVar','t2_r2.rpkm_reltr_scaled_MeanTecVar','t2_r3.rpkm_reltr_scaled_MeanTecVar','t3_r1.rpkm_reltr_scaled_MeanTecVar','t3_r2.rpkm_reltr_scaled_MeanTecVar','t3_r3.rpkm_reltr_scaled_MeanTecVar','t4_r1.rpkm_reltr_scaled_MeanTecVar','t4_r2.rpkm_reltr_scaled_MeanTecVar','t4_r3.rpkm_reltr_scaled_MeanTecVar','t5_r1.rpkm_reltr_scaled_MeanTecVar','t5_r2.rpkm_reltr_scaled_MeanTecVar','t5_r3.rpkm_reltr_scaled_MeanTecVar','t6_r1.rpkm_reltr_scaled_MeanTecVar','t6_r2.rpkm_reltr_scaled_MeanTecVar','t6_r3.rpkm_reltr_scaled_MeanTecVar','t7_r1.rpkm_reltr_scaled_MeanTecVar','t7_r2.rpkm_reltr_scaled_MeanTecVar','t7_r3.rpkm_reltr_scaled_MeanTecVar','t8_r1.rpkm_reltr_scaled_MeanTecVar','t8_r2.rpkm_reltr_scaled_MeanTecVar','t8_r3.rpkm_reltr_scaled_MeanTecVar','t9_r1.rpkm_reltr_scaled_MeanTecVar','t9_r2.rpkm_reltr_scaled_MeanTecVar','t9_r3.rpkm_reltr_scaled_MeanTecVar','t10_r1.rpkm_reltr_scaled_MeanTecVar','t10_r2.rpkm_reltr_scaled_MeanTecVar','t10_r3.rpkm_reltr_scaled_MeanTecVar') # adjust if different number of replicates  used`

`s1=1`

`s2=15530`

`meanInd=list(1)`

`varInd=list(2)`

`resultFileName="res/reltr_novar_GPsummary"`

`varType="reltr"`

`fixV=0`

`maxtecbiol=0`

`getBF(dataFileNames,s1,s2,meanInd,varInd,resultFileName,varType,fixV,maxtecbiol)`

## GPs with BitSeq variances for transformed expression levels:

### ILRT transformation:

`dataFileNames=list('t1_r1.rpkm_reltr_scaled_MeanTecVar_logiso_tr','t2_r1.rpkm_reltr_scaled_MeanTecVar_logiso_tr','t3_r1.rpkm_reltr_scaled_MeanTecVar_logiso_tr','t4_r1.rpkm_reltr_scaled_MeanTecVar_logiso_tr','t5_r1.rpkm_reltr_scaled_MeanTecVar_logiso_tr','t6_r1.rpkm_reltr_scaled_MeanTecVar_logiso_tr','t7_r1.rpkm_reltr_scaled_MeanTecVar_logiso_tr','t8_r1.rpkm_reltr_scaled_MeanTecVar_logiso_tr','t9_r1.rpkm_reltr_scaled_MeanTecVar_logiso_tr','t10_r1.rpkm_reltr_scaled_MeanTecVar_logiso_tr')`

`s1=1`

`s2=15530`

`meanInd=list(1)`

`varInd=list(2)`

`resultFileName="res/reltr_logisotr_GPsummary"`

`varType="reltr"`

`fixV=1`

`maxtecbiol=0`

`runSample(dataFileNames,s1,s2,meanInd,varInd,resultFileName,varType,fixV,maxtecbiol)`

### IRT transformation:

`dataFileNames=list('t1_r1.rpkm_reltr_scaled_MeanTecVar_iso_tr','t2_r1.rpkm_reltr_scaled_MeanTecVar_iso_tr','t3_r1.rpkm_reltr_scaled_MeanTecVar_iso_tr','t4_r1.rpkm_reltr_scaled_MeanTecVar_iso_tr','t5_r1.rpkm_reltr_scaled_MeanTecVar_iso_tr','t6_r1.rpkm_reltr_scaled_MeanTecVar_iso_tr','t7_r1.rpkm_reltr_scaled_MeanTecVar_iso_tr','t8_r1.rpkm_reltr_scaled_MeanTecVar_iso_tr','t9_r1.rpkm_reltr_scaled_MeanTecVar_iso_tr','t10_r1.rpkm_reltr_scaled_MeanTecVar_iso_tr')`

`s1=1`

`s2=15530`

`meanInd=list(1)`

`varInd=list(2)`

`resultFileName="res/reltr_isotr_GPsummary"`

`varType="reltr"`

`fixV=1`

`maxtecbiol=0`

`getBF(dataFileNames,s1,s2,meanInd,varInd,resultFileName,varType,fixV,maxtecbiol)`

