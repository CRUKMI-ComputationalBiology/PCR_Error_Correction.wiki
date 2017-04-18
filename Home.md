
## Introduction

_PEC_ algorithm is a novel algorithm for reducing both sequencing and PCR errors by exploiting the redundancy in sequencing data that arises when multiple PCR amplicons derived from the same initial DNA fragment. 

Since these duplicate reads can confound statistical analyses, they are typically discarded following alignment, leaving only a single read presumed to represent the original cfDNA fragment. Based on the assumption that the likelihood of two read fragments incorporating exactly the same genomic region is small, _PEC_ identifies all reads with the same 5' end (taking into account strandedness) and constructs the consensus sequence for each set of PCR duplicates by performing partial _de novo_ sequence assembly [1], while simultaneously identifying and correcting errors. 

The algorithm is parallelised within MapReduce programming frame using MapReduce-MPI C++ Library [2].

### Reference

1. Grabherr MG, Haas BJ, Yassour M, Levin JZ, Thompson DA, Amit I, Adiconis X, Fan L, Raychowdhury R, Zeng Q, Chen Z, Mauceli E, Hacohen N, Gnirke A, Rhind N, di Palma F, Birren BW, Nusbaum C, Lindblad-Toh K, Friedman N, Regev A. Full-length transcriptome assembly from RNA-seq data without a reference genome. Nat Biotechnol. 2011 May 15;29(7):644-52. doi: 10.1038/nbt.1883. PubMed PMID: 21572440.

1. Plimpton SJ and Devine KD. MapReduce in MPI for Large-Scale Graph Algorithms.  Parallel Computing, 37, 610-632 (2011)