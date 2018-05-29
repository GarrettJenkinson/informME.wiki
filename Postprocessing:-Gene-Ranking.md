The user can use a provided utility to rank all Human genes in the Bioconductor library TxDb.Hsapiens.UCSC.hg19.knownGene using the Jensen-Shannon distance (JSD) based on the method described in [2]. This utility must be run within an R session.

usage (when replicate reference data is available):

    setwd("path/to/informME/src/R_src/")
    source("jsGrank.R")
    rankGenes(refVrefFiles,testVrefFiles,inFolder,outFolder,tName,rName)

where 

* refVrefFiles is a vector of BIGWIG files that contain the JSD values of a test/reference comparison

* testVrefFiles is a vector of BIGWIG files that contain the JSD values of available test/reference comparisons

* inFolder is the directory that contains the JSD files

* outFolder is the directory used to write the result in an .xlsx file

* tName is a string providing a name for the test phenotype

* rName is a string providing a name for the reference phenotype

In this case, the function generates the file gRank-JSD-tName-VS-rName.xlsx.

usage (when no replicate reference data is available):  

    setwd("path/to/informME/src/R_src/")
    source("jsGrank.R")
    rankGenes(c(),testVrefFiles,inFolder,outFolder,tName,rName)

where 

* testVrefFiles is a vector of BIGWIG files that contain the JSD values of available test/reference comparisons

* inFolder is the directory that contains the JSD files
outFolder is the directory used to write the result in an .xlsx file

* tName is a string providing a name for the test phenotype

* rName is a string providing a name for the reference phenotype

In this case, the function generates the file gRankRRD-JSD-tName-VS-rName.xlsx.

NOTE 1: More information about this utility can be found in informME/src/R\_src/postprocess/README.txt

NOTE 2: For this utility, the following tools must be installed in R: GenomicFeatures, GenomicRanges, Homo.sapiens, rtracklayer, TxDb.Hsapiens.UCSC.hg19.knownGene, XLConnect
