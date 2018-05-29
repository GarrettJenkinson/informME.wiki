Run install.sh in the informME directory. During the interactive installation process the user will be asked different questions regarding the locations of default directories. Dependencies, such as GMP, MPFR, MPREAL, and Eigen, will be automatically installed during this process if these are not already available, and the C++ MEX code of informME will be compiled.

Note 1: the following environment variables will optionally be defined in a configuration file stored in ~/.informME/informME.config and then will be accessed throughout multiple points in the informME pipeline:

* REFGENEDIR: directory where the CpGlocationChr#.mat files will be stored

* BAMDIR: directory where the BAM files are stored

* SCRATCHDIR: directory where all temporary files will be stored

* INTERDIR: directory where all intermediate files will be stored

* FINALDIR: directory where the output BED files will be stored
 
* MATLICENSE: path to MATLAB license

Note 2: The previous environment variables can be overwritten through optional arguments when running any part of informME. If these variables are not defined, then the user must pass the corresponding paths as optional arguments.
