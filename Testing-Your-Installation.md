`informME` is distributed with a comprehensive but small "toy model" intended for testing and debugging your local installation, and for familiarizing yourself with the tool. The reference genome consists of five chromosomes of length 10 kb each. The WGBS reads were simulated so that the resulting mean methylation level is known in advance and the cancer sample suffers from genome-wide hypo-methylation. Roughly, processing the entire toy example takes about 15 minutes. Once `informME` has been installed through `install.sh`, follow the steps described here to test our comprehensive toy example:

0. If on a server, load MATLAB and SAMtools:
```bash
module load matlab
module load samtools
```

1. Reference Genome. Run the following:
```bash
cd informME/src/bash_src/parseBamFile/fastaToCpg/main
./main.sh
ls -lthr
```
and check that a file `CpGlocationChrX.mat` with a size of approximately 3.2K has been created for each of the five chromosomes:
```
total 76K
-rw-rw-r-- 1 usr usr  49K Apr 20 17:23 toy_genome.fa
-rwxrwxr-x 1 usr usr 1.1K Jun  5 15:43 main.sh
-rw-rw-r-- 1 usr usr 3.2K Jun  5 15:50 CpGlocationChr1.mat
-rw-rw-r-- 1 usr usr 3.2K Jun  5 15:50 CpGlocationChr2.mat
-rw-rw-r-- 1 usr usr 3.1K Jun  5 15:50 CpGlocationChr3.mat
-rw-rw-r-- 1 usr usr 3.1K Jun  5 15:50 CpGlocationChr4.mat
-rw-rw-r-- 1 usr usr 3.1K Jun  5 15:50 CpGlocationChr5.mat

```

2. Generate input matrices: check that files `toy_normal_pe_matrices.mat` and `toy_cancer_pe_matrices.mat` with 
a size of approximately 70K have been created for each of the five chromosomes:
```bash
cd informME/src/bash_src/parseBamFile/getMatrices/main
./main.sh
ls -lthrR out/
```

3. Run informME: check that analysis files for the normal, cancer, and pooled model with a size of approximately 66K have been created for each of the five chromosomes:
```bash
cd informME/src/bash_src/informME_run/main
./main.sh
ls -lthrR out/
```

4. Obtain bedGraph output for single analysis: check mean methylation level is approximately 0.8 for normal and 0.5 for cancer by looking at files `MML-toy_normal.bed` and `MML-toy_cancer.bed` respectively:
```bash
cd informME/src/bash_src/analysis/singleAnalysis/singleMethAnalysisToBed/main
./main.sh
ls -lthr out/
cat out/MML-toy_normal.bed | awk '{if(NR>1){total+=$4}}END{print total/NR}'
cat out/MML-toy_cancer.bed | awk '{if(NR>1){total+=$4}}END{print total/NR}'
```

5. Obtain bedGraph output for differential analysis: check mean JSD is approximately 0.68 by looking at file 
`JSD-toy_normal-VS-toy_cancer.bed`:
```bash
cd informME/src/bash_src/analysis/diffAnalysis/diffMethAnalysisToBed/main
./main.sh
ls -lthr out/
cat out/JSD-toy_normal-VS-toy_cancer.bed | awk '{if(NR>1){total+=$4}}END{print total/NR}'
```

This concludes the toy model included as part of the repository.