WARNING!!!! please use cmd given for the terminal as snippy does not work with new version of bwa 
conda install -y -p {sys.prefix} -c conda-forge -c bioconda minimap2 samtools bcftools snippy "bwa=0.7.17" 

part 1 - home/jovyan/zam/Task_2 contains results and code aswell as files
validation and random mutation code 
the code is in the file Named validation-code.ipynb (IN THE CODE FILE)
works with given datasets EcoliK12-MG and NC_037282.1

Part 2 - /home/jovyan/zam/Task_2/REAL-Read-Auto-Pipeline contains results and code aswell as files
Pipeline of bcftools and snippy
code file is named RRAP.ipynb
to run code in a working state 
Instert Illumina files into the current dir that the code is in (in a seperate file from previous code!!!)
open RRAP.ipynb
*no need to direct the code to the files as long as there is a fasta and fastq file it will auto detect the files and work*
Run code
WAIT 3-5 mins may take longer
output will give files of each callers own .vcf with a combined .vcf and a combined score.txt 
