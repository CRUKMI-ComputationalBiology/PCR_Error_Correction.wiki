### 1. Run instruction

PEC is run via the perl script: '**PCR_Error_Correction.pl**' found in the main installation directory.

1. Run PEC software as follow (See details of input parameters can be found at the next section):

   * **PCR_Error_Correction.pl --CPU 50 --input_list Input_File_List.txt --ftype fq --PE_Single PE --Ref Homo_sapiens_assembly19.fasta --Target target.bed --output Output_Directory --KMER_SIZE 25 --MAQ 20 --Polising_Mode 2** 

2. The output files can be found in your working directory as:

   1. **PEC_out.bam.sample_ID**
   2. **BaseFreq.txt.sample_ID**
   3. **Stats_BaseCalls.txt.sample_ID** 

   "**sample_ID**" corresponds to the index id assigned for each sample dataset.

***

### 2. Usage information including input parameters

2.1 Two depenedent softwares are needed to run PEC alorithm: bwa (<http://bio-bwa.sourceforge.net/>) and samtools (<http://samtools.sourceforge.net/>). You must make sure these two softwares are installed and available in your system.

2.2 It is assumed that PEC software is run on multiple cores using MPI library on your system. The information for input parameters are listed as follows:

* --CPU    `int`                     : number of processes
* --output `string`                  : output directory where output files are saved
* --Ref    `string`                  : reference sequence in fasta format
* --ftype  `string`                  : read file format (fq or fa)

* --page_size `int`                  : size of memory (in Mbytes, default is 1024) allocation of MapReduce C++ object
* --KMER_SIZE `int`                  : k-mer size for sequence assembly step in PEC algorithm (default is 30)
* --MAQ       `int`                  : cutoff value (default is 10) of mapping quality from BWA aligner
* --SM        `string`               : sample name for the input dataset 



* --input1_L1 `string`               : input filename of read1 from first lane of NGS machine
* --input2_L1 `string`               : input filename of read2 from first lane of NGS machine

* --input1_L2 `string`               : input filename of read1 from second lane of NGS machine
* --input2_L2 `string`               : input filename of read2 from second lane of NGS machine

* --input1_L3 `string`               : input filename of read1 from third lane of NGS machine
* --input2_L3 `string`               : input filename of read2 from third lane of NGS machine

* --input1_L4 `string`               : input filename of read1 from fourth lane of NGS machine
* --input2_L4 `string`               : input filename of read2 from fourth lane of NGS machine

** *Please note input files have to be pair-end reads up to four lanes; at least pair-end read datasets from single lane is required; the software can accept pair-end read datasets up to four lanes**

***

### 3. Running PEC software using test pair-end read datasets

3.1 The input pair-end read datasets for run test can be found in TestData/ directory in the main installation directory.

3.2 PEC software using test datasets (using 32 processors, 500MB for page size, 10 for mapping quality) can be run as follows:

**PCR_Error_Correction.pl --CPU 32 --input1_L1 test_pec_R1.fq --input2_L1 test_pec_R2.fq --output "Your_Output_File_Name" --page_size 500 --KMER_SIZE 30 --MAQ 10 --ftype fq --Ref reference_sequence.fasta**

** Please note this test run requres about 85 GB of memory in each compue node.




