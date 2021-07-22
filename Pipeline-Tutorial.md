Welcome to the iCLIP wiki!

## Getting Started 
You'll need to prepare your local filesystem by cloning the github repository for iCLIP and loading Snakemake.
1. Clone the github repository to your local filesystem.
```
# Clone Repository from Github
git clone https://github.com/RBL-NCI/iCLIP.git

# Change your working directory to the iCLIP repo
cd iCLIP/
```

(optional) 
To pull the current version of activeDev for testing:
```
git checkout remotes/origin/activeDev
```

2. Load Snakemake to your environment.
```bash
# Recommend running snakemake>=5.19
module load snakemake
```
## Preparing Configs and Manifests
Configs and manifests have already been prepared for you. Simply select the type of test you would like to run, and follow the listed directions. 

### Select a test
Choose a test from the options below
##############################################################################
## Small tests
## (multiplex_flag="Y", splice_aware="Y", DE_method="none")
##############################################################################
### one sample, mm10
snakemake_config_1.yaml 

### two samples, mm10
snakemake_config_2.yaml 

### one sample, hg38 (uses test_4)
snakemake_config_3.yaml 

##############################################################################
## Small tests
## (multiplex_flag="N", splice_aware="N", DE_method="none")
##############################################################################
### one sample, mm10 (uses test_7)
snakemake_config_4.yaml 

### two samples, mm10 (uses test_7, test_8)
snakemake_config_5.yaml 

##############################################################################
## Full tests
## (multiplex_flag="Y", splice_aware="Y", DE_method="MANORM")
##############################################################################
### one sample, mm10 (uses test_5)
snakemake_config_6.yaml

### one sample, hg38 (uses test_6)
snakemake_config_7.yaml

### one sample, hg38 (uses test_9)
snakemake_config_8.yaml

### Copy the snakemake file
Move into the location where you have stored your instance of the pipeline and copy the appropriate config file based on your test selection above.
```
cd /path/to/iCLIP/
cp /data/CCBR_Pipeliner/iCLIP/test/configs/snakemake_config_1.yaml config/snakemake_config.yaml
```

### Edit the config file at the following locations:
1. source_dir: change this to the location where your iCLIP instance is stored
2. out_dir: change this to a location where you have read/write access to store the output

## Run the pipeline
1. Complete a dry-run to troubleshoot any initial issues:
```
sh run_snakemake.sh dry-run
```

2. Execute pipeline on the cluster OR locally
```
sh run_snakemake.sh cluster

sh run_snakemake.sh local
```

## Expected Outputs
The following directories are created under the output_directory:
   - 01_remove_adaptor: zipped, fastq files with adaptors removed
   - 02_unzip: unzipped fastq files, with adaptors removed
   - 03_split: unzipped fastq files, split into smaller files to increase processing speed
   - 04_sam:
     > - 01_alignment: intermediate split sam files, aligned to reference
     > - if splice_aware: 02_cleanup: 
     > - if splice_aware: 03_genomic: converted transcriptome coordinates to genomic coordinates sam files, zipped
     > - 04_unmapped
   - 05_reads: header, unique and multi-mapped text files
   - 06_bam_unique: unsorted, sorted, and indexed bam files generated from unique split sam files
   - 06_bam_mm: unsorted, sorted, and indexed bam files generated from multi-mapped split sam files
   - 07_bam_merged_splits: merged sorted, indexed splits of unique and multi-mapped bam files
   - 08_bam_merged: merged sorted, indexed unique and multi-mapped bam files
   - 09_dedup: sorted and indexed deduplicated merged bam file; logs and headers
   - 10_bed: unique bed files
   - 11_SAF: unique peak SAF annotation files  
   - 12_counts: feature counts for all and unique reads
   - 13_annotation: 
     > - 01_project
     > - 02_peaks
     > - [sample].html
     > - [sample].txt
   - 14_MAnorm:
     > - input:
   - [multiplexid]
     >  - 00_qc_pre: fastqc reports for each sample (summarized in /qc/multiqc_report.html)
     >  - 00_qc_post: barcode statistics for each sample (summarized in /qc/qc_report.html)
     >  - 01_renamed: demultiplexed files, renamed to match sampleid
   - qc:
     >  - 00_qc_post
     >  - 00_qc_screen_species
     >  - multiqc_data
     >  - qc_report.html
     >  - 00_qc_screen_rrna
     >  - manifest_clean.txt
     >  - multiqc_report.html
     >  - split_params.tsv
   - log: slurm output files, copies of config and manifest files
   - workflow: saved Snakefile(s) used in run(s)

## Troubleshooting
* Check your email for an email regarding pipeline failure
* Each run creates a log folder in /output/path/log/ that is dated and time stamped (ie 20210721_1155). If an error script is included in each dir for troubleshooting which can be employed with the command below. This will produce an error_log.txt that highlights the rules that failed to complete.
```
cd /path/to/output/log/[date_time]
sh 00_create_error_report.sh
```
* Review /qc/qc_report.html to determine if poor performance was related to barcode mismatching or alignment

