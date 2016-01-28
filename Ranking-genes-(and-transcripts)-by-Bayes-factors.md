In order to rank the genes and transcripts (in absolute and relative expression levels) according to the level of their temporal activity, we fit two GP models - one time-dependent, other time-independent, and compute the Bayes factors:
# Overall gene expression levels: 

## GPs with BitSeq variances :

`dataFileNames=paste("t",rep(1:10,3),"_r",rep(1:3,each=10),".rpkm_gene_scaled_MeanTecVar",sep="") # adjust if different number of replicates  used`

`s1=1`

`s2=3811`

`meanInd=list(1)`

`varInd=list(2)`

`resultFileName="gene_tec_GPsummary"`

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

`resultFileName="gene_modeled_GPsummary"`

`varType="gene"`

`fixV=1`

`maxtecbiol=1`

`getBF(dataFileNames,s1,s2,meanInd,varInd,resultFileName,varType,fixV,maxtecbiol)`


## GPs without fixed variances (naive):

`dataFileNames=paste("t",rep(1:10,3),"_r",rep(1:3,each=10),".rpkm_gene_scaled_MeanTecVar",sep="") # adjust if different number of replicates  used`

`s1=1`

`s2=3811`

`meanInd=list(1)`

`varInd=list(2)`

`resultFileName="gene_novar_GPsummary"`

`varType="gene"`

`fixV=0`

`maxtecbiol=0`

`getBF(dataFileNames,s1,s2,meanInd,varInd,resultFileName,varType,fixV,maxtecbiol)`

# Absolute transcript expression levels:

## GPs with BitSeq variances :

`dataFileNames=paste("t",rep(1:10,3),"_r",rep(1:3,each=10),".rpkm_abstr_scaled_MeanTecVar",sep="")  # adjust if different number of replicates  used`

`s1=1`

`s2=15530`

`meanInd=list(1)`

`varInd=list(2)`

`resultFileName="abstr_tec_GPsummary"`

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

`resultFileName="abstr_modeled_GPsummary"`

`varType="abstr"`

`fixV=1`

`maxtecbiol=1`

`getBF(dataFileNames,s1,s2,meanInd,varInd,resultFileName,varType,fixV,maxtecbiol)`

## GPs without fixed variances (naive):

`dataFileNames=paste("t",rep(1:10,3),"_r",rep(1:3,each=10),".rpkm_abstr_scaled_MeanTecVar",sep="") # adjust if different number of replicates  used`

`s1=1`

`s2=15530`

`meanInd=list(1)`

`varInd=list(2)`

`resultFileName="abstr_novar_GPsummary"`

`varType="abstr"`

`fixV=0`

`maxtecbiol=0`

`getBF(dataFileNames,s1,s2,meanInd,varInd,resultFileName,varType,fixV,maxtecbiol)`


# Relative transcript expression levels:

## GPs with BitSeq variances :

`dataFileNames=paste("t",rep(1:10,3),"_r",rep(1:3,each=10),".rpkm_reltr_scaled_MeanTecVar",sep="")  # adjust if different number of replicates  used`

`s1=1`

`s2=15530`

`meanInd=list(1)`

`varInd=list(2)`

`resultFileName="reltr_tec_GPsummary"`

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

`resultFileName="reltr_modeled_GPsummary"`

`varType="reltr"`

`fixV=1`

`maxtecbiol=1`

`getBF(dataFileNames,s1,s2,meanInd,varInd,resultFileName,varType,fixV,maxtecbiol)`


## GPs without fixed variances (naive):

`dataFileNames=paste("t",rep(1:10,3),"_r",rep(1:3,each=10),".rpkm_reltr_scaled_MeanTecVar",sep="") # adjust if different number of replicates  used`

`s1=1`

`s2=15530`

`meanInd=list(1)`

`varInd=list(2)`

`resultFileName="reltr_novar_GPsummary"`

`varType="reltr"`

`fixV=0`

`maxtecbiol=0`

`getBF(dataFileNames,s1,s2,meanInd,varInd,resultFileName,varType,fixV,maxtecbiol)`

## GPs with BitSeq variances for transformed expression levels:

### ILRT transformation:

`dataFileNames=paste("t",rep(1:10),"_r1.rpkm_reltr_scaled_MeanTecVar_logiso_tr",sep="")`

`s1=1`

`s2=15530`

`meanInd=list(1)`

`varInd=list(2)`

`resultFileName="reltr_logisotr_GPsummary"`

`varType="reltr"`

`fixV=1`

`maxtecbiol=0`

`runSample(dataFileNames,s1,s2,meanInd,varInd,resultFileName,varType,fixV,maxtecbiol)`

### IRT transformation:

`dataFileNames=paste("t",rep(1:10),"_r1.rpkm_reltr_scaled_MeanTecVar_iso_tr",sep="")`

`s1=1`

`s2=15530`

`meanInd=list(1)`

`varInd=list(2)`

`resultFileName="reltr_isotr_GPsummary"`

`varType="reltr"`

`fixV=1`

`maxtecbiol=0`

`getBF(dataFileNames,s1,s2,meanInd,varInd,resultFileName,varType,fixV,maxtecbiol)`

