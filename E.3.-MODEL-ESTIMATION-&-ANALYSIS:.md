Command:

`informME_run.sh [OPTIONS] -- MAT_FILES PHENO CHR_NUM`

This step is comprised of two phases. During the first phase, informME learns the parameters of the Ising probability distribution by combining the methylation data matrices provided through the argument MAT_FILES (comma-separated list) for chromosome number CHR_NUM. By default, the MAT_FILES are expected to be in a subdirectory named after CHR_NUM in INTERDIR. The output generated during this phase is also stored in a subdirectory in INTERDIR named after chromosome number CHR_NUM. The output file has as prefix PHENO and the suffix '_fit.mat' appended to it (e.g. if 'normal' is the PHENO, and CHR_NUM is 10, then the output is stored as INTERDIR/chr10/normal_fit.mat). The file produced contains the following information:

* CpG distances

* CpG densities

* estimated alpha, beta, and gamma parameters of the Ising model

* initial and transition probabilities of the inhomogeneous Markov chain representation of the Ising model

* marginal probabilities at each CpG site

* the log partition function of the estimated Ising model

The second phase of this step consists in analyzing the model learned by computing a number of statistical summaries of the methylation state, including probability distributions of methylation levels, mean methylation levels, and normalized methylation entropies, as well as mean and entropy based classifications. If desired, this step also computes entropic sensitivity indices, as well information-theoretic quantities associated with methylation channels, such as turnover ratios, channel capacities, and relative dissipated energies. The output generated during this phase is stored in the same directory as the output generated during the first phase, using the same prefix as before. However, the suffix is now '_analysis.mat' (e.g. following the previous example, the output file of this phase is stored as INTERDIR/chr10/normal_analysis.mat). This file contains the following information:

* the locations of the CpG sites within the genomic region

* numbers of CpG sites within the analysis subregions

* which analysis subregions are modeled and which are not

* estimated parameters of Ising model in genomic region

* methylation level probabilities in modeled subregions

* coarse methylation level probabilities

* mean methylation levels

* normalized methylation entropies

* entropic sensitivity indices (if ESIflag = 1)

* turnover ratios (if MCflag = 1)

* channel capacities (if MCflag = 1)

* relative dissipated energies (if MCflag = 1)

NOTE: We recommend taking advantage of the array feature available in SGE and SLURM based clusters to submit an individual job for each chromosome.