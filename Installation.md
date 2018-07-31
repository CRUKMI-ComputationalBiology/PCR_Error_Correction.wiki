## 1. Installation of dependent libraries and application softwares
### 1.1 Open MPI Library
* _PEC_ algorithm require open-mpi version 1.6.5 to compile and run the code. You must install the the library from [download page](https://www.open-mpi.org/software/ompi/v1.6/) in your system.

* For macOS user, open-mpi can be installed using Homebrew:

  * `brew install open-mpi`

  * `sudo chown -R 'your_ID':admin /usr/local/bin`

  * `sudo chown -R 'your_ID':admin /usr/local/share`

  *  `brew link open-mpi`

__Please note PEC software and MapReduce-MPI C++ Library were successfully compiled using intel MPI compiler as well.__

### 1.2 Burrows-Wheeler Aligner (BWA)

* _PEC_ algorithm utilizes BWA (http://bio-bwa.sourceforge.net/) to identify the PCR duplicates. You must download and install the software on your system.

* For macOS user, bwa can be installed using Homebrew:

  * `brew install bwa`

 __Please note the reference genome should be in Fasta format and all the chromosome index should be "1, 2, 3, 4, ...., 21, X, Y, MT" in the header line with ">"__.

### 1.3 samtools

* _PEC_ algorithm utilizes SAMtools (http://samtools.sourceforge.net/) at the last step for the output in bam format. You must download and install the software on your system.

* For macOS user, samtools can be installed using Homebrew:

   * `brew install samtools`

***

## 2 Getting the code

The recommended installation process for _PEC_ algorithm is [git] (http://www.git.org). After installing _git_, go into the directory of your choice and simply type on your command line environment as follow:

**_git clone https://github.com/CRUKMI-ComputationalBiology/PCR_Error_Correction.git_**

This will create the following directory on your working directory, _PCR_Error_Correction/_

***

## 3 Compiling the code

Simply type and run the following command on the software installation directory:

**make**

This will do the installation, provided that you have successfully installed Open-MPI library.

To remove the installed execute file and compiled object files, simple type and run the following command:

**make clean-all**

## 4 Setup the mpi command in main script

If you are using any mpirun commands other than `mpirun`, change the mpirun command in the 45-46th lines within the main run script (PCR_Error_Correction.pl), such as `mpiexec.hydra`. In 45th line of main script, assign the mpirun command of your system. The default setup is as follows,

`my $MPI_Command_main = "mpirun";`

In 46th line of main script, assign any partamters for the mpirun command. The default is empty as follows,

`my $MPI_Command_misc = "";`
