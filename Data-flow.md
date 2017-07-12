[1.0] The data is retrieved from SRA archives with the `download_data.R` script in a binary (SRA) format.

[2.0] SRA files are unpacked with fastq-dump utility using the following command line:

    fastq-dump --gzip --skip-technical --readids --dumpbase --split-files --clip -L 5 -v ERR209701.SRA

[3.0] Resulting FASTQ files are run through quality control tool called `FaQCs`, for this you first need to load piret module with `$ module load PiReT`.

    FaQCs -1 ../fastq/ERR209701_1.fastq.gz -2 ../fastq/ERR209701_2.fastq.gz --prefix ERR209701 -d .

[4.0] Processed by QC files then fed into the GOTTCHA2 for taxonomy assignment

[5.0] Finally, individual taxonomic assignment are merged with MetaComp and used for the co-occurrence network construction... 