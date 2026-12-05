WARNING!!!! please use cmd given in terminal as samtools does not work with new version of bwa crashing code
1. create new conda enviroment
2. conda install -y -p {sys.prefix} -c conda-forge -c bioconda minimap2 samtools bcftools snippy "bwa=0.7.17" 

part 1 - home/jovyan/zam/Task_2 contains results and code aswell as all other files produced (REAL-Read-Auto-Pipline file is part2)
validation and random mutation code 
the code is in the file Named validation-code.ipynb (IN THE CODE FILE)
only works with given datasets EcoliK12-MG and NC_037282.1 (can be directed to other files via changing path to file) 
is currently setup to do both at once can alter (tfiles=, genomes =, thirtyxTest =) to only do one file or do different ones
run cell 1 
output will show reading, apoplying mutations, saving new fasta file and new report.csv for both genomes
Run cell 2
output will produce a new mutated depth fastq file
Run Cell 3
output will produce variant calling and alignment files 
Run Cell 4 
output will produce a scoring table of mapped reads vs "truth" genome as well as missed snps

Part 2 - /home/jovyan/zam/Task_2/REAL-Read-Auto-Pipeline contains results and code aswell as all other files produced
Pipeline of bcftools and snippy
code file is named RRAP.ipynb
to run code in a working state 
create a new file and insert this code seperate from part 1 code
Instert Illumina and refernce files into the current dir that the code is in 
open RRAP.ipynb
*no need to direct the code to the files as long as there is a fasta and fastq file it will auto detect the files and work*
Run cell 1
Run cell 2
WAIT 3-5 mins may take longer
output will give files of each callers own .vcf with a combined .vcf and a combined score.txt 

Disscusion is in file disscusion.md
