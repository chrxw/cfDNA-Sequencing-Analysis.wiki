# Snakemake (Configuration and Execution)
1. Git Clone
```bash
git clone https://github.com/chrxw/cfDNA-Sequencing-Analysis.git
```
2. Configuration
Before running the pipeline, ensure the configuration files are set up properly.
Input Files:
Specify the paths to your cfDNA sequence files (.fastq) in the *sample.yml* file.
Example *sample.yml* format:
```yaml
samples_config:
  PATIENTS: '1LB-008P-01' #Patient ID
  PLASMAS: 'plasma-01' #Plasma ID
  SAMPLES: ['1LB-008P-01'] #Sample ID of Patient
  PAIRED: ['R1', 'R2'] #Paired-end sequencing
  directory_fastq: 'path/to/input'
  directory_output: 'path/to/output'
```
   Pipeline Parameters:
Set variables for tools like ichorCNA in the *config.yml* file.
Example *config.yml* format:
```yaml
## Wig params ##
chrs: chr1,chr2,chr3,chr4,chr5,chr6,chr7,chr8,chr9,chr10,chr11,chr12,chr13,chr14,chr15,chr16,chr17,chr18,chr19,chr20,chr21,chr22,chrX
binSize:  1000000 
## ichorCNA params ##
ichorCNA_rscript:  /path/to/ichorCNA/scripts/runIchorCNA.R
ichorCNA_ploidy:  c(2,3)
ichorCNA_normal: c(0.5,0.6,0.7,0.8,0.9,0.95)
```
After configuring the config files, specify the paths of both config files in the *Snakemake.smk* file.
```yaml
configfile: "/path/to/config.yml"
configfile: "/path/to/sample.yml"
```

3. Execution
Navigate to the directory containing your Snakefile and execute the pipeline with the following commands:
```bash
$ snakemake -s snakemake.smk --cores <number_of_cores>
```
Replace <number_of_cores> with the number of CPU cores you want to use.

# Machine learning
# Web application
