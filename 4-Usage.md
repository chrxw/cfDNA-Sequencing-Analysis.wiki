# Snakemake (Configuration and Execution)

## 1. Configuration

Before running the pipeline, edit the `config.yaml` file to specify the input/output directories, reference genome, and ichorCNA parameters.

### Input and Output Configuration

```yaml
configs:
  directory_fastq: "path/to/input_files"
  directory_output: "path/to/output"
  ref_genome: "path/to/reference_genome/GCA_000001405.15_GRCh38_no_alt_plus_hs38d1_analysis_set.fna"
```

- **directory_fastq** – Directory containing paired-end FASTQ files.
- **directory_output** – Directory where all pipeline results will be saved.
- **ref_genome** – Path to the reference genome (FASTA format).

### Wig Parameters

```yaml
chrs: chr1,chr2,chr3,chr4,chr5,chr6,chr7,chr8,chr9,chr10,chr11,chr12,chr13,chr14,chr15,chr16,chr17,chr18,chr19,chr20,chr21,chr22,chrX
binSize: 1000000
```

### ichorCNA Parameters

```yaml
ichorCNA:
  ichorCNA_rscript: /path/to/ichorCNA/scripts/runIchorCNA.R
  ichorCNA_normalPanel: /path/to/PoN_median.rds

  ichorCNA_ploidy: c(2,3)
  ichorCNA_normal: c(0.8,0.9,0.95,0.99,0.995)
  ichorCNA_maxCN: 4

  ichorCNA_gcWig: /path/to/gc_hg38_1000kb.wig
  ichorCNA_mapWig: /path/to/map_hg38_1000kb.wig
  ichorCNA_centromere: /path/to/GRCh38_centromere_acen.txt

  ichorCNA_includeHOMD: TRUE
  ichorCNA_chrs: paste0('chr', c(1:22, "X"))
  ichorCNA_chrTrain: c(1:18,20:22)

  ichorCNA_estimateNormal: TRUE
  ichorCNA_estimatePloidy: TRUE
  ichorCNA_estimateScPrevalence: TRUE

  ichorCNA_scStates: c(1,3)
  ichorCNA_txnE: 0.9999
  ichorCNA_txnStrength: 10000
  ichorCNA_genomeStyle: UCSC
  ichorCNA_minSegmentBin: 20
  ichorCNA_altFracThreshold: 0.05
```

> **Note:** Update all file paths (reference genome, Panel of Normals, GC wig, mappability wig, centromere file, and `runIchorCNA.R`) to match your local installation.

## 2. Execution

Navigate to the `Snakemake_Update` directory and run the pipeline:

```bash
snakemake --cores <number_of_cores>
```

For example:

```bash
snakemake --cores 8
```

Replace `<number_of_cores>` with the number of CPU cores available on your system.

The workflow will automatically execute all analysis steps, including quality control, read alignment, BAM processing, and copy number analysis using **ichorCNA**.

# Machine learning
# Web application
