### 1. Run instruction

PEC is run via the perl script: '**PCR_Error_Correction.pl**' found in the main installation directory.

1.1 Run PEC software as follow (The details of input parameters can be found at the next section.):

**PCR_Error_Correction.pl --CPU --input1_L1 read_1.fq --input2_L1 read_2.fq --ftype fq --Ref Homo_sapiens_assembly19.fasta --output output_filename --KMER_SIZE 30 __MAQ 15** 

1.2 The output file can be found in your working directory as:

**output_filename.bam** 

***

### 2. Usage information including input parameters

2.1 Two depenedent softwares are needed to run PEC alorithm: bwa (<http://bio-bwa.sourceforge.net/>) and samtools (<http://samtools.sourceforge.net/>). You must make sure these two softwares are installed and available in your system.

2.2 It is assumed that PEC software is run on multiple cores using MPI library on your system. The information for input parameters are listed as follows:

* --CPU `int`                     : number of processes
* --output `string`               : output bam filename without ".bam"

