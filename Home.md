Welcome to the diffsplicing wiki!

Here you can find a brief manual for using our R and Matlab codes in order to reproduce the results in our paper titled "Analysis of differential splicing suggests different modes of short-term splicing regulation".

# Creating bowtie reference index files:

`bowtie-build -f --ntoa ref_transcriptome.fa ref_transcriptome`

# Aligning the reads in fastq files against index:

`bowtie -q -v 3 --trim3 0 --trim5 0 --all -m 100 --threads 4 --sam ref_transcriptome *.fastq *.sam`

# Expression level estimation by BitSeq:

`parseAlignment *.bam --format=BAM -o *.prob --trSeqFile ref_transcriptome.fa --trInfoFile *.tr --verbose`

`estimateExpression *.prob -o * -t *.tr --outType RPKM -p parameters1.txt -P 2`

The above process produces the *.rpkm file which contains 500 MCMC samples of the expression level estimates for each transcript included in the reference transcriptome file.




