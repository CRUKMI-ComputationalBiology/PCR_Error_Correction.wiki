### 1. Run instruction

PEC is run via the perl script: '**PCR_Error_Correction.pl**' found in the main installation directory.

1. Run PEC software as follow (See details of input parameters can be found at the next section):

   * **PCR_Error_Correction.pl --CPU `50` --input_list `Input_File_List.txt` --PE_Single `PE` --Ref `Homo_sapiens_assembly19.fasta` --Target `target.bed` --output `Output_Directory` --KMER_SIZE `25` --MAQ `10` --Polising_Mode `2`** 

2. The output files can be found in your working directory as:

   1. **PEC_out.bam.sample_ID**
   2. **BaseFreq.txt.sample_ID**
   3. **Stats_BaseCalls.txt.sample_ID** 

   "**sample_ID**" corresponds to the ID assigned for each sample dataset.

***

### 2. Usage information including input parameters

2.1 Two dependent software are needed to run PEC alorithm: bwa (<http://bio-bwa.sourceforge.net/>) and samtools (<http://samtools.sourceforge.net/>). You must make sure these two softwares are installed and available in your system.

2.2 It is assumed that PEC software is run on multiple cores using MPI library on your system. The information for input parameters are listed as follows:

* --CPU    `int`                     : number of processes
* --output `string`                  : output directory where output files are saved
* --Ref    `string`                  : reference sequence in fasta format
* --Target `string`                  : target region of sequencing in bed file format
* --Polising_Mode `int`              : Error Polishing mode (1 for "OFF", 2 for "ON"; default is 1)
* --page_size `int`                  : size of memory allocation of MapReduce C++ object (in Mbytes, default is 1024)
* --KMER_SIZE `int`                  : k-mer size for sequence assembly step in PEC algorithm (default is 30)
* --MAQ       `int`                  : cutoff value (default is 10) of mapping quality from BWA aligner
* --SM        `string`               : Study name for the input dataset 
* --PE_Single `string`               : Pair-End reads `PE` or Single-end reads `Single` (default is PE)


* --input_list  `string`             : file name including the list of input files (in ascii text file format)

***

### 3. List of input files

**Please note input files have to be pair-end reads up to four lanes; at least pair-end read datasets from the single lane is required; the software can accept pair-end read datasets up to four lanes, provided that all fours from same sample**

**Lane** is defined as the basic machine unit for sequencing; The lane reflects the basic independent run of a high-throughput sequencing machine; For Illumina machines, this is the physical sequencing lane. 

The file should have 5 columns, of which descriptions are as follows,

   1. 1st column: `Sample_ID`
   2. 2nd column: `Lane_ID`
   3. 3rd column: `Directory of each corresponding file location within your file system`
   4. 4th column: `Filename of Read1`
   5. 5th column: `Filename of Read2`

***

### 4. Running PEC software using the provided test datasets

4.1 The input pair-end read datasets for run test can be found in 'Your_PEC_Installation_Directory'/TestData as within the main installation directory. Please note that you must change the third column of `input_list.txt` to locate the input fastq files.

4.2 PEC software using test datasets (using 4 processors, 1024MB for page size, 10 for the cutoff value of mapping quality) can be run as follows:

  * **PCR_Error_Correction.pl --CPU `4` --input `'Your_PEC_Installation_Directory'/TestData/input_list.txt` --output `Your_Output_Directory` --page_size `1024` --KMER_SIZE `30` --MAQ `10` --Ref `Full_file_path_directory/reference_sequence.fasta` --Target `'Your_PEC_Installation_Directory'/TestData/target.bed`**

** Please note this test run requires about 16 GB of memory in each compute node.




