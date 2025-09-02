# HackBioNGS2025
# Print your name
  1 echo Amaka

#Create a folder titled your name
  2  mkdir Amaka_dir

#Create another new directory titled biocomputing and change to that directory with one line of command
  3  mkdir biocomputing cd biocomputing
  4  cd biocomputing

#Download the attached files
  5  wget https://raw.githubusercontent.com/josoga2/dataset-repos/main/wildtype.fna
  6  wget https://raw.githubusercontent.com/josoga2/dataset-repos/main/wildtype.gbk
  7  cd ../
  8  ls

#Move the .fna file to the folder titled your name
  9  mv biocomputing/wildtype.fna Amaka_dir/
  10  cd biocomputing
  11  ls

#Delete the duplicate .gbk file
  12  rm wildtype.gbk.1
  13  ls

#Confirm if the wildtype.fna file is mutant or wildtype (tatatata vs tata)
  14  cd Amaka_dir
  15  grep 'tatatata' wildtype.fna

#Move the mutant genes to a new file
  16  touch mutant_genes
  17  grep 'tatatata' wildtype.fna mutant_genes

#Moving mutated genes to another file
  18  grep 'tatatata' wildtype.fna > mutant_genes
  19  cd ../

 #Counting the number of lines in the wildtype.gbk file excluding the header
  20  cd biocomputing
  21  tail -n+2 wildtype.gbk | wc -l

#Print sequence lenght
  22  grep 'LOCUS' wildtype.gbk

#Print source organism
  23  grep 'SOURCE' wildtype.gbk

#List all the gene names in the .gbk file
  24  grep 'gene' wildtype.gbk
  25  cd ../

#Print all commands used 
  26  clear
  27  history

#Activate your base conda environment
  28  wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
  29  bash Miniconda3-latest-Linux-x86_64.sh
  30  conda init bash
  31  history

#Create a conda environment named funtools
  32  conda activate funtools
  33  conda deactivate

#Install Figlet using conda or apt-get
  34  sudo apt-get install Figlet
  35  ls

#Run figlet <your name>
  36  figlet AMAKA

#Install bwa through the bioconda channel
  37  conda install bwa

#Install blast through the bioconda channel
  38  conda install blast

#Install samtools through the bioconda channel
  39  conda install samtools

#Install bedtools through the bioconda channel
  40  conda install bedtools

#Install spades.py through the bioconda channel
  41  conda install -c bioconda spades

#Install bcftools through the bioconda channel
  42  conda install bcftools

#Install fastp through the bioconda channel
  43  conda install fastp

#Install multiqc through the bioconda channel
  44  conda install multiqc
  45  history
