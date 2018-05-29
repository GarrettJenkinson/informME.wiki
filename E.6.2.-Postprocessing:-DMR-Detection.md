The user can use a provided utility to perform DMR detection using the Jensen-Shannon distance (JSD) based on the method described in [2]. This utility must be run within an R session.

usage (when replicate reference data is available): 

    setwd("/path/to/informME/src/R_src/")
    source("jsDMR.R") 
    runReplicateDMR(refVrefFiles,testVrefFiles,inFolder,outFolder)

where 

* refVrefFiles is a vector of BIGWIG file names that contain the JSD values of all pairwise reference comparisons 

* testVrefFiles is a vector of BIGWIG file names that contain the JSD values of test/reference comparisons

* inFolder is the directory that contains all JSD files

* outFolder is the directory used to write the results

usage (when no replicate reference data is available) 

    setwd("/path/to/informME/src/R_src/")
    source("jsDMR.R") 
    runNoReplicateDMR(JSDfile,inFolder,outFolder)

where

* JSDfile is the name of a BIGWIG file that contains the JSD values of a test/reference comparison

* inFolder is the directory that contains the JSD file

* outFolder is the directory used to write the result

NOTE 1: More information about these utilities can be found in informME/src/R\_src/postprocess/README.txt

NOTE 2: For this utilities, the following tools must be installed in R: rtracklayer, logitnorm, mixtools, annotatr, and Homo.sapiens
