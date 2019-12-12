The sequence read archive (SRA - https://www.ncbi.nlm.nih.gov/sra) is one of the largest repositories of biological sequence data in the world, with many top journals such as Nature mandating deposition of data in this database in order for submissions to be considered for acceptance. This allows for open source sharing of data, where other researchers are free to download and analyze data as they see fit. All files held in this database are in raw **.sra** file format, which contains sequence information and a plethora of other metadata. For almost all purposes, **.sra** files will have to be converted into **.fastq** format. 

### fastq file format

This file format specifies information about individual reads, such as the platform they were run on, the sample name, and encoded quality scores, as described below (for the purposes of this practical, this is what we are most concerned with). For an example fastq file, encoded as such can be interpreted at each line like so: 

![](https://github.com/shaneoconnell1996/data/blob/master/example_fastq.png)

Interpretation of the quality score can be done like so (whereby different versions have different encodings - you will need to check the machine to be able to understand everything in the context of how the q score is encoded)
![](https://github.com/shaneoconnell1996/data/blob/master/qscores.gif)

Each line in a file separated by the + character corresponds to an individual read, which you can count in a fastq file by using the following command:
`grep -c + file.fastq`
This will allow you to see how many reads are in a given file. 

### Download and conversion

Conveniently, there is a package named **sra-toolkit** that facilitates easy querying of the SRA database. By using the `prefetch` command on an accession number, a file in sra format can be downloaded. For this practical however, we can use a quicker and cleaner syntax that will download the file and convert it to fastq format in the same command. This can all be called from the singularity container provided in your data directory as such:

`singularity exec -B /data/yourname/ practical_1.simg fastq-dump ACCESSION` 

Raw .fastq files are usually big - and not necessary, so we can zip them up using compression straight from this command: 

`singularity exec -B /data/yourname/ practical_1.simg fastq-dump --gzip ACCESSION`

For **paired end** data, we can also attach the following flag to split the files accordingly

`singularity exec -B /data/yourname/ practical_1.simg fastq-dump --split-files --gzip ACCESSION`

**Read the accession entry at SRR649944 to see what command is best for this data (ie whether it is paired end or single end), then download and zip the accession number**

**With the result, `gunzip` the .gz extension and count the number of reads. Then `gzip` the file again when complete.** 


Proceed to the QC section to continue with the practical!



#### Sources:
1. https://molb7621.github.io/workshop/Miscellaneous/data.html
2. 