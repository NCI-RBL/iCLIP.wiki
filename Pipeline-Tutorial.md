Welcome to the iCLIP Pipeline Tutorial!

## Getting Started 
Review the information on the [WikiPage](https://github.com/RBL-NCI/iCLIP/wiki) for a complete overview the pipeline. Use the information below to run specific tests.

1. Change working directory to the iCLIP repository
> ```
> cd /data/RBL_NCI/Pipelines/iCLIP/[version number]
> ```
2. Load Snakemake to your environment.
> ```bash
> # Recommend running snakemake>=5.19
> module load snakemake
> ```
3. Initialize Pipeline
> ```bash
> sh run_snakemake.sh -p initialize -o /path/to/output/dir
```

## Select a test set
Determine the type of test you would like to complete, and choose from the list below. 

1. Small tests, multiplex_flag="Y", splice_aware="Y", DE_method="none"
   > one sample, mm10: snakemake_config_1.yaml

   > one sample, hg38: snakemake_config_2.yaml 

2. Small tests, multiplex_flag="N", splice_aware="N", DE_method="none")
   > two samples, mm10: snakemake_config_3.yaml 

   > two samples, mm10: snakemake_config_4.yaml 

3. Full tests (multiplex_flag="Y", splice_aware="Y", DE_method="MANORM")
   > one sample, mm10: snakemake_config_5.yaml

   > one sample, hg38: snakemake_config_6.yaml

Copy the necessary files to your output directory. For example, to run test_1:

```bash
sh /data/CCBR_Pipeliner/iCLIP/test/run_test.sh -t test_1 -o /path/to/output/dir
```

## Preparing Configs
Config files have been pre-populated for the majority of variables. 
1. Open the /path/to/output/dir/config/snakemake_config.yaml
2. Edit the outputDir to your /path/to/output/dir
```bash
#path to output directory
outputDir: "/path/to/output/dir/"
```
3. Save your changes


## Run the pipeline
1. Move to the iCLIP dir
```bash
cd /data/RBL_NCI/Pipelines/iCLIP/v2.0
```

2. Check the manifests to ensure here are no errors.
```bash
#run command
sh run_snakemake.sh -p check -o /path/to/output/dir/

#ensure the clean_manifest file was created
cat /path/to/output/dir/qc/manifest_clean.txt 
```

3. Complete a dry-run to troubleshoot any initial issues
```
sh run_snakemake.sh -p dry -o /path/to/output/dir/
```

4. Execute pipeline on the cluster OR locally
```
sh run_snakemake.sh -p cluster -o /path/to/output/dir/
```

## Review outputs
Review the expected outputs on the [WikiPage](https://github.com/RBL-NCI/iCLIP/wiki).

## Troubleshooting
Review the steps for troubleshooting on the [WikiPage](https://github.com/RBL-NCI/iCLIP/wiki).