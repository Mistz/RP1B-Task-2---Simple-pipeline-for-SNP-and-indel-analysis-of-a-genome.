WARNING!!!! please use cmd given in terminal as samtools does not work with new version of bwa crashing code
1. create new conda enviroment
2. conda install -y -p {sys.prefix} -c conda-forge -c bioconda minimap2 samtools bcftools snippy "bwa=0.7.17" 

part 1 - home/jovyan/zam/Task_2 contains results and code aswell as files
validation and random mutation code 
the code is in the file Named validation-code.ipynb (IN THE CODE FILE)
only works with given datasets EcoliK12-MG and NC_037282.1 (can be directed to other files via changing path to file) 
run cell 1 
output will show reading, apoplying mutations, saving new fasta file and new report.csv for both genomes
Run cell 2
output will produce a new mutated depth fastq file
Run Cell 3
output will produce a table showing the scoring base of mapping each genome
Run Cell 4 
output will produce a scoring table of mapped reads vs "truth" genome as well as missed snps

Part 2 - /home/jovyan/zam/Task_2/REAL-Read-Auto-Pipeline contains results and code aswell as files
Pipeline of bcftools and snippy
code file is named RRAP.ipynb
to run code in a working state 
Instert Illumina files into the current dir that the code is in (in a seperate file from previous code!!!)
open RRAP.ipynb
*no need to direct the code to the files as long as there is a fasta and fastq file it will auto detect the files and work*
Run cell 1
Run cell 2
WAIT 3-5 mins may take longer
output will give files of each callers own .vcf with a combined .vcf and a combined score.txt 
