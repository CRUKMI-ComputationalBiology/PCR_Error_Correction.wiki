## 1. Installation of dependent libraries and application softwares
### 1.1 Open MPI Library
_PEC_ algorithm require open-mpi version 1.6.5 to compile and run the code. You must install the the library from [download page](https://www.open-mpi.org/software/ompi/v1.6/) in your system.

__Please note PEC software and MapReduce-MPI C++ Library were successfully compiled using intel MPI compiler as well.__

### 1.2 MapReduce-MPI C++ Library

_PEC_ algorithm is implemented within [MapReduce-MPI C++ Library] (http://mapreduce.sandia.gov/) to parallelise the computation using High Performance Computing system. You must download and install the library on your system from [download page](http://www.sandia.gov/~sjplimp/download.html). Note that the instruction on the installation of MapReduce-MPI C++ Library can be found on its website.

### 1.3 zlib

_PEC_ algorithm is dependent on **zlib** library (http://www.zlib.net/). You must download and install the library on your system [download page](http://www.zlib.net/). Note that the installation on the installation of zlib library can be found on its website.

### 1.4 Burrows-Wheeler Aligner (BWA)

_PEC_ algorithm utilizes BWA (http://bio-bwa.sourceforge.net/) to identify the PCR duplicates. You must download and install the software on your system.

 __Please note the reference genome should be in Fasta format and all the chromosome index should be "1, 2, 3, 4, ...., 21, X, Y, MT" in the header line with ">"__.

### 1.5 samtools

_PEC_ algorithm utilizes SAMtools (http://samtools.sourceforge.net/) at the last step for the output in bam format. You must download and install the software on your system.

***

## 2 Getting the code

The recommended installation process for _PEC_ algorithm is [git] (http://www.git.org). After installing _git_, go into the directory of your choice and simply type on your command line environment as follow:

**_git clone https://github.com/CRUKMI-ComputationalBiology/PCR_Error_Correction.git_**

This will create the following directory on your working directory, _PCR_Error_Correction/_

***

## 3 Compiling the code

Before compiling the MapReduce-Inchworm code, you have to modify one of Makefiles to locate the include directory and library file for MapReduce-MPI C++ library. The location of the Makefile is located at **PEC_MapReduce/Makefile.mpicc**.

You must put your include directory and library file into the first four lines of the file as follows,

**INC_DIR = YOUR_MapReduceLIB_DIR/src/**

**MR_LIB = YOUR_MapReduceLIB_DIR/src/libmrmpi_xxxxx.a**

**Zlib_INC = /YOUR_ZLIB_DIR/include/**

**Zlib_LIB = /YOUR_ZLIB_DIR/lib/libz.a**

After the modification of **PEC_MapReduce/Makefile.mpicc**, enter the main PCR_Error_Correction directory and simply type and run the following command:

**make**

This will do the installation, provided that you have successfully installed zlib and MapReduce-MPI C++ libraries.

To remove the installed execute file and compiled object files, simple type and run the following command:

**make clean**

## 4 Setup the mpi command in main script

If you are using any mpirun commands other than `mpirun`, change the mpirun command in the 45-46th lines within the main run script (PCR_Error_Correction.pl). In 45th line of main script, assign the mpirun command of your system. The default setup is as follows,

`my $MPI_Command_main = "mpirun";`

In 46th line of main script, assign any partamters for the mpirun command. The default is empty as follows,

`my $MPI_Command_misc = "";`
