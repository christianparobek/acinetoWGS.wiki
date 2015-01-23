Want to use `kraken` to confirm the species of our sequencing data. 

Downloaded software from [here](http://ccb.jhu.edu/software/kraken/) and downloaded a pre-assembled `minikraken.tgz` database from [here](http://ccb.jhu.edu/software/kraken/), which I put in `/proj/julianog/src/kraken-0.10.4-beta`. Apparently, compiling the full database can take hours and hours... This "mini" database comprises just 5% of the full thing, and it was assembled sometime in late 2014.

To use `kraken` on Kure, add `/proj/julianog/bin/kraken-0.10.4-beta` to your path, as this is where the `kraken` executables are. I would recommend making a folder named `kraken` in your Acineto analyses directory, then do all your analysis from that folder. 

Once you've done this, to get help with the `kraken` commandline interface, type:

    kraken --help

Get an interactive node (`bsub -q int -Ip /bin/bash`) or submit the following job to the `bsub` system:

    kraken --preload --db /proj/julianog/src/kraken-0.10.4-beta/minikraken_20141208/ --fastq-input --gzip-compressed /path/to/file.fastq.gz > filename.results
    ### And this is identical to above but the path name for the fastq files is more explicit
    kraken --preload --db /proj/julianog/src/kraken-0.10.4-beta/minikraken_20141208/ --fastq-input --gzip-compressed /proj/julianog/sequence_reads/htsf_seq_backups/2014_11_24_Hajime_acineto_illumina/CLIN_A01_TAAGGCG-TAGATCG_L001_R1_001.fastq.gz > A01.kraken

Additional notes:
It is probably only necessary to run the forward reads (i.e. not forward and reverse). Also, consider writing a `for` loop to perform this analysis on all the files at once with minimal effort.