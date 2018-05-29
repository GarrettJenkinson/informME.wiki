Command:

`diffMethAnalysisToBed.sh [OPTIONS] -- PHENO1 PHENO2`

This function makes BED files for the differential methylation analysis results obtained after running informME_run.sh for two given phenotypes PHENO1 and PHENO2. By default, the input files (both analysis files) are expected to be located in INTERDIR/chr#/PHENO1_analysis.mat and INTERDIR/chr#/PHENO2_analysis.mat respectively. In addition, the output files are stored in FINALDIR and have the following names and content:

* dMML-PHENO1-VS-PHENO2.bed: differences in mean methylation levels

* DMU-PHENO1-VS-PHENO2.bed: differential mean-based classification

* dNME-PHENO1-VS-PHENO2.bed: differences in normalized methylation entropies

* DEU-PHENO1-VS-PHENO2.bed: differential entropy-based classification

* JSD-PHENO1-VS-PHENO2.bed: Jensen-Shannon distances

* dESI-PHENO1-VS-PHENO2.bed (if ESIflag = 1): differences in entropic sensitivity indices

* dCAP-PHENO1-VS-PHENO2.bed (if MCflag = 1): differences in channel capacities

* dRDE-PHENO1-VS-PHENO2.bed (if MCflag = 1): differences in relative dissipated energies