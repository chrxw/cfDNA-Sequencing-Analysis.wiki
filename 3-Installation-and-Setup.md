## Prerequisites

Before starting the project, the following prerequisites installed:

- [Ubuntu](https://ubuntu.com/) or another Linux OS
- [Conda](https://conda.org/)
- [R](https://www.r-project.org/)
- [Python](https://www.python.org/)
- [Django](https://www.djangoproject.com/)
- [Node.js](https://nodejs.org/)
- [React](https://reactjs.org/)
- [Vite](https://vitejs.dev/)

## Installation

Divided into 3 steps as follows.

### 1. **Snakemake Workflow**

* The cfDNA analysis pipeline uses Conda for package management. Set up the Conda environment as follows:

     ```bash

     # Clone the ichorCNA repository
     $ git clone https://github.com/broadinstitute/ichorCNA.git

     ```

     Creating a Conda Environment with Required Packages

     ```bash
     Create environment with r-base and ichorCNA
     $ conda create --name env r-base bioconda::r-ichorcna=0.3.2
     $ conda activate env
     ```

     Install R devtools

     ```bash
     $ conda install conda-forge::r-devtools
     ```

     Install Snakemake for workflow management

     ```bash
     $ conda install bioconda::snakemake
     ```

     Install FastQC for quality control

     ```bash
     $ conda install bioconda::fastqc
     ```

     Install BWA for read alignment

     ```bash
     $ conda install bioconda::bwa
     ```

     Install SAMtools for data manipulation

     ```bash
     $ conda install bioconda::samtools
     ```

     Install Picard for high-throughput data manipulation

     ```bash
     $ conda install bioconda::picard
     ```

     Install HMMcopy for copy number analysis

     ```bash
     $ conda install bioconda::hmmcopy
     ```

This command will start the workflow according to the instructions defined in the Snakefile, enabling automated cfDNA sequencing analysis for pediatric cancer samples.


<h3 id="prepare-env">2. <strong>Prepare the environment</strong> for training machine learning models and predicting cancer</h3>



* Packages used for the machine learning process are as follows:

    1. Install [cfdnakit](https://github.com/Pitithat-pu/cfdnakit) for length analysis and Copy-number Alteration (CNA) of cfDNA (circulating free DNA):

        ```r
        if (!requireNamespace("BiocManager", quietly = TRUE))
        install.packages("BiocManager")

        BiocManager::install("cfdnakit")
        ```
    
    2. Install [Biostrings](https://bioconductor.org/packages/release/bioc/html/Biostrings.html) for organizing and analyzing DNA, RNA, and protein sequences, with functions to search, organize, and compare sequences:

        ```r
        if (!require("BiocManager", quietly = TRUE))
        install.packages("BiocManager")
        
        BiocManager::install("Biostrings")
        ```

    3. Install [caret](https://topepo.github.io/caret/index.html) that helps partition data to create datasets for machine learning. It also includes tools for parameter tuning and model evaluation:

        ```r
        install.packages("caret")
        ```

    4. Install [ggplot2](https://ggplot2.tidyverse.org/) for creating highly flexible and beautiful graphs used for creating visualizations in data analysis:

        ```r
        install.packages("ggplot2")
        ```

    5. Install [pROC](https://xrobin.github.io/pROC/) for analyzing and drawing ROC (Receiver Operating Characteristic) graphs to evaluate the performance of classification models:

        ```r
        install.packages("pROC")
        ```

    6. Install [kernlab](https://cran.r-project.org/web/packages/kernlab/index.html) for machine learning that provides Kernel-based models such as SVM and Kernel PCA:

        ```r
        install.packages("kernlab")
        ```

    7. Install [e1071](https://cran.r-project.org/web/packages/e1071/index.html) for machine learning using Support Vector Machine (SVM) models:

        ```r
        install.packages("e1071")
        ```

    8. Install [class](https://www.stats.ox.ac.uk/pub/MASS4/) for machine learning using K-Nearest Neighbors (KNN) models:

        ```r
        install.packages("class")
        ```

    9. Install [xgboost](https://xgboost.readthedocs.io/en/stable/R-package/index.html) for machine learning using XGBoost (Extreme Gradient Boosting) models:

        ```r
        install.packages("xgboost")
        ```

    10. Install [gridExtra](https://cran.r-project.org/web/packages/gridExtra/index.html) that helps organize and arrange graphics created from ggplot2 or other graphs in custom ways:

        ```r
        install.packages("gridExtra")
        ```

    11. Install [gtools](https://github.com/r-gregmisc/gtools) that provides tools for various data manipulations, such as sorting, merging files, and creating custom functions:

        ```r
        install.packages("gtools")
        ```

    12. Install [dplyr](https://dplyr.tidyverse.org/) for high-performance data management used for filtering, sorting, summarizing, and converting data into tables:

        ```r
        install.packages("dplyr")
        ```

    13. Install [recipes](https://recipes.tidymodels.org/) for preparing data for machine learning. It has functions for converting data, parameter adjustment, and data verification:

        ```r
        install.packages("recipes")
        ````

    14. Install [rmarkdown](https://github.com/rstudio/rmarkdown) for creating report documents that can include code, text, and data analysis results in HTML, PDF, and Word formats:

        ```r
        install.packages("rmarkdown")
        ```

    15. Install [knitr](https://yihui.org/knitr/) an rmarkdown companion package for creating reports that can automatically combine R code and results:

        ```r
        install.packages("knitr")
        ```

    16. Install [tinytex](https://github.com/rstudio/tinytex) that helps install LaTeX, a document management system used for creating beautifully formatted PDF documents:

        ```r
        install.packages("tinytex")
        ```

    17. Install [kableExtra](https://github.com/haozhu233/kableExtra) that helps create tables in rmarkdown and knitr by adding flexible and elegant table formatting functionality:

        ```r
        install.packages("kableExtra")
        ```

### 3. **Web Application**

    * install Dependency:
    * Frontend
    * cd frontend
    * npm install
    * Backend
    * cd backend
    * pip install -r requirements.txt

* Running Snakemake (Configuration and Execution)
   1. Configuration
      Before running the pipeline, ensure the configuration files are set up properly.
      Input Files: Specify the paths to your cfDNA sequence files (.fastq) in the *sample.yml* file.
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

      Pipeline Parameters: Set variables for tools like ichorCNA in the *config.yml* file.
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

      After setting up all the configuration files, specify the directory of the configuration file in snakemake.smk to define the file to be used for running the workflow.
      ```bash
      configfile: "/Path/to/config/config.yml"
      configfile: "/Path/to/config/sample.yml"
      ```

   2. Execution
      Navigate to the directory containing your Snakefile and execute the pipeline with the following commands:
      ```bash
      $ snakemake -s snakemake.smk --cores <number_of_cores>
      ```
      Replace <number_of_cores> with the number of CPU cores you want to use.


     Notes:
    
    For web application development, there are quite a lot of packages used. It might be better to have separate files for frontend and backend packages. However, here is a brief list:

    - Backend Packages: Django, djangorestframework, psycopg2, etc.
    - Frontend Packages: React, Axios, react-router-dom, etc.