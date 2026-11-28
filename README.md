# Guide to Sentieon Pipeline

- [Purpose](#purpose)
- [Requirements](#requirements)
- [How To Run](#how-to-run)
- [Resources](#resources)

## Purpose
- This pipeline is built to call variants (CNVs, Indels, SNPs) and perform other analyses on Whole Genome, Whole Exome, or Gene Panels from paired fastq.gz files or BCL files

## Requirements
- The pipeline runs on a SLURM cluster. `submit_all.sh` and each script it submits request the `cgawad` partition with `#SBATCH --partition=cgawad`.
- Most scripts load Sentieon and other tools as environment modules with `ml` or `module load`. `scripts/0_element_demultiplex.sh` activates the Python virtual environment `/home/groups/cgawad/element_python_environment`. `scripts/3_scan2.sh` and `scripts/7_filter_annotated_variants.sh` activate conda environments from `/home/groups/cgawad/miniconda3`. Trimmomatic, Ginkgo and ANNOVAR run from the lab paths in `TOOLS_DIR`, `GINKGO_DIR` and `ANNOVAR_DIR`.
- The Sentieon steps need a Sentieon license server. Most Sentieon scripts read it from the `SENTIEON_LICENSE` environment variable and fall back to `srcc-license-srcf.stanford.edu:8990`. `scripts/scan2_germline_call.sh`, `scripts/scan2_joint_genotyping.sh` and `scripts/Variant_Force_call.sh` set `license4.stanford.edu:5443` and do not read `SENTIEON_LICENSE`. `scripts/3_sentieon_generate_pon.sh` calls Sentieon without setting a license server or loading the Sentieon module.
- The pipeline reads reference files, tools and Python libraries from lab paths under `/oak/stanford/groups/cgawad` and `/home/groups/cgawad`. `submit_all.sh` sets these paths in its `# Hardcoded paths and variables` and `# hg38 reference files` blocks. Scripts in `scripts/` also set their own lab paths, for example `GINKGO_DIR` in `scripts/3_ginkgo_cnv.sh` and `PYTHON_LIBS` in `scripts/6_annovar.sh`.

## How To Run
- The master script, [`submit_all.sh`](submit_all.sh), runs the pipeline. It does not call every file in `scripts/`. Four scripts that run on their own are described under [Standalone scripts](#standalone-scripts).
- To make job submission easier, use the submit_all.sh script to submit the master script
    - For help, use the *-h* or *--help* option like:

    ```bash
    sh submit_all.sh --help
    ```

- You can use ~ if your file or folder is in your home directory, but otherwise use absolute paths

- You can include '/' at the end of a directory path but you don't need to, either is fine:
    - /home/groups/cgawad/results/
    - /home/groups/cgawad/results

### submit_all.sh
- **Run this script in order to run the entire pipeline**
- Required arguments: -p/--project >arg<, and either -f/--fastq_dir >arg< or -r/--results_dir >arg<
    - Specify where your fastq.gz files are located (or will be put after if you opt for the auto-demultiplexing) using *-f* or *--fastq_dir* and/or specify where to output the results with *-r* or *--results_dir*
        - If you do not specify a fastq directory, the program will assume the fastq.gz files are in the results directory you specified, and will end the program if no fastq.gz files are found
        - If you do not specify a results directory, the program will make a new folder with the current date in the name within the fastq directory 
    - Specify the project name as a prefix for all final and summarized files with *-p* or *--project*

- Optional arguments: -s/--scratch_dir >arg<, --err_out_dir >arg<, --skip_scratch, -b/--run_dir >arg<, --sample_sheet >arg<, --skip_variant_call, --only_variant_call, --R1_suffix >arg<, --R2_suffix >arg<, --element, --skip_trimming, --rna, --bam_suffix >arg<, --normal_sample_name >arg<, --scan2, --cross_dir >arg<, --skip_panel >arg<, --exome, --targeted, --exome_bed_version >arg<, --panel_bed >arg<, --panel_interval_list >arg<, --manta, --ginkgo_mb_sizes >arg<, --slurm >arg<
    - If you want to specify a directory to perform all intermediate steps in, specify with *-s* or *--scratch_dir*
    - If you want to specify a directory to output the standard error and out print statements of all jobs to, specify with *--err_out_dir*
    - If you want to skip having the pipeline run intermediate steps in scratch, add *--skip_scratch*
    - If you want the script to demultiplex your BCL files into fastq.gz files, specify the run folder with *-b* or *--run_dir*. The program will look for a sample sheet called SampleSheet.csv, or RunManifest.csv with *--element*, in the first level within the run_dir or you can specify a different sample sheet with *--sample_sheet*. The program will make the fastq directory if it does not exist and tell you the sizes of undeteremined vs fully demultiplexed reads. With *--element*, `scripts/0_element_demultiplex.sh` does not receive the sample sheet
    - If you only need to do a quality control (QC) run (only the first half of the pipeline), add *--skip_variant_call*. The pipeline copies the scratch folder to the results folder before the merge-metrics and Ginkgo jobs it submits have finished, so their outputs stay in the scratch folder unless *--skip_scratch* is given
    - If you want to just call variants on already existing BAM files (only the second half of the pipeline), add *--only_variant_call*. The pipeline looks for the BAMs in the scratch directory, which is the results directory with *--skip_scratch*. Each BAM needs the `<sample>_recal_data.table` that BAM construction writes beside it. Pass the BAM folder with *-r* and *--skip_scratch*, or with *-s*. The option cannot be combined with *--scan2*
    - If your read 1 and read 2 fastq.gz files differentiate themselves by some pattern other than _L001_R1_001.fastq.gz and _L001_R2_001.fastq.gz or _R1_001.fastq.gz and _R2_001.fastq.gz or _R1.fastq.gz and _R2.fastq.gz, specify with *--R1_suffix* and *--R2_suffix*
    - If you want to demultiplex Element type BCL files, add *--element*
    - If you don't want trimmomatic to run, add *--skip_trimming*
    - If you want to process RNA instead of DNA data, add *--rna* and the program will align the sequences using STAR instead of BWA
    - If your BAMs do not end in ".recalibrated_realigned_deduped_sorted.bam" then specify their suffix with *--bam_suffix*
    - Specify *--normal_sample_name* to run somatic variant calling (Sentieon TNscope) of each sample against that normal sample. Scan2 also requires it. Germline variant calling (Sentieon Haplotyper) runs for every sample with or without it, and joint genotyping then runs once across all samples. The annotation step, `scripts/6_annovar.sh`, exits with code 1 when no normal sample name is given.
    - If you want the pipeline to run Scan2, add *--scan2* **(CAUTION: still experimental with bugs)**
        - `scripts/3_scan2.sh` needs a modified SCAN2 build. The note at the top of that script describes the change. In SCAN2's `gatk3_joint` Snakemake file, the `make_arg_file`, `gatk_gather` and `gatk_scatter` rules only echo their names, and the pipeline makes the GATK VCFs with Sentieon instead. The script activates that build from the `scan2` conda environment of `/home/groups/cgawad/miniconda3`.
    - If you have a cross sample directory for Scan2, specify with *--cross_dir*. `scripts/3_scan2.sh` exits with code 1 when *--cross_dir* is not given, with any *--skip_panel* value
        - Add *--skip_panel 0* to build the Scan2 cross-sample panel from this run's BAMs and the BAMs in *--cross_dir*. The bulk BAM in *--cross_dir* needs a name that starts with `bulk`. The default, 1, runs Scan2 without a panel.
        - If you want to run Scan2, you must specify a normal sample name with *--normal_sample_name* as above
    - If your data is whole exome sequencing instead of the default assumption of whole genome sequencing, add *--exome*
    - If your data is whole exome sequencing or gene panel sequencing instead of default assumption of whole genome sequencing, add *--targeted*
    - If you want to use another version of the whole exome targets BED file instead of the default version 1, specify with *--exome_bed_version*
    - If you want to further restrict the analysis to a smaller subset of genes than whole exome sequencing, you need to provide a bed file and interval list file using *--panel_bed* and *--panel_interval_list* together with *--targeted* or *--exome*. `submit_all.sh` uses both options only when one of those two flags is set.
    - If you want the pipeline to run Manta, add *--manta*
    - If you want to specify multiple Ginkgo CNV runs in addition to the default 5M read run, specify millions of reads (aka megabases) separated by commas and don't include the M or spaces. All Ginkgo CNV runs will only be run for WGS.
        - Example for 10 and 20 million reads:
        ```
        ... --ginkgo_mb_sizes 10,20
        ```
    - Besides the already implemented job name and standard error and output print statements, you can specify additional slurm commands for the **very first** pipeline submission job following the use of the *--slurm* option. It will not be passed along to future jobs within the pipeline run. If you use this option, **make sure it is the last one you use**
        - A useful example would be setting a future time to run the pipeline and asking for email notifications like so:

        ```
        ... --slurm --begin=now+12hours --mail-type=ALL 
        ```

- Get some example submissions by using *-h* or *--help* options like:

    ```bash
    sh submit_all.sh --help
    ```
    
- Defaults:
    - If no fastq_dir specified, uses results_dir
    - If no results_dir specified, makes new directory in fastq_dir
    - scratch_dir: /scratch/groups/cgawad/date_project_Scratch
    - sample_sheet: SampleSheet.csv, or RunManifest.csv with --element
    - R1_suffix: _L001_R1_001.fastq.gz or _R1_001.fastq.gz or _R1.fastq.gz
    - R2_suffix: _L001_R2_001.fastq.gz or _R2_001.fastq.gz or _R2.fastq.gz
    - Will not assume element BCL/fastq data
    - Will run trimmomatic
    - WGS assumed
    - Will not run Scan2
    - Will skip Scan2 panel
    - Will run Ginkgo on 5M read downsampled BAMs for WGS
    - Other Ginkgo runs will only be run for WGS
    - Will not run manta
    - Exome BED version: 1

### Standalone scripts
- `submit_all.sh` does not call the following scripts in `scripts/`. It also does not call other files there, for example `scripts/STAR_align_reads.sh` and `scripts/circle_map_runner.sh`.
    - `scripts/3_ptato.sh` runs the PTATO Nextflow install at `/oak/stanford/groups/cgawad/Scripts/PTATO` with that install's `configs/run.config` and the `slurm` profile. It takes no arguments.
    - `scripts/3_sentieon_generate_pon.sh` merges the `.vcf.gz` files in *--results_dir* whose names contain *--normal_pattern* into a panel-of-normals VCF with bcftools. It merges only records with FILTER `PASS` or `.`, keeps sites with `SUM(AC)>1`, and writes `${SAMPLE}_panel_of_normal.vcf` in the working directory. It requires *--ref_fasta*, *--normal_pattern*, *--results_dir* and *--sample_string*, and picks its sample from *--sample_string* by `SLURM_ARRAY_TASK_ID`. It runs a Sentieon TNscope call before the merge, and that call uses `NORMAL_SAMPLE_NAME` and `OUT_NORMAL_VCF`, which the script never sets.
    - `scripts/Variant_Force_call.sh` calls Sentieon TNscope with `--force-call-filtered-alleles` against the sample named by *--normal_sample_name*, then runs Sentieon GVCFtyper on the `.g.vcf` files that match *--sample_prefix*. The script limits both calls to the xGen exome targets BED and works in `$SCRATCH/$PROJECT`. Its TNscope call reads `$Pre_filtered_Vcf` and `$dbSNP`, which the script never sets.
    - `scripts/high_priority_submit_all.sh` is a second master script with its own options, for example *--skip_scan2* and *--skip_circle_map*. It sets `PIPELINE_DIR` to `/oak/stanford/groups/cgawad/Scripts/Sentieon_Pipeline` and submits scripts from there by names that are not in this repo, for example `2_scan2.sh` and `5_annovar.sh`.

## Resources

### Creating input files: BED interval and targets interval list
- If targets.bed file (aka BED interval file) is indexed based on
    another reference genome
    - Use UCSC genome LifeOver tool to change indexing
        - https://genome.ucsc.edu/cgi-bin/hgLiftOver
    - Common errors that occur without matching genome indexing include:
        - differing chromosome lengths during creation of .interval_list file
        - unusually high number of uncovered targets after bedtools coverage analysis
        - .sai file creating errors in indexing when run with mismatching genome or .interval_list during bedtoolscoverage analysis
- If .fai/.genome file does not exist
    - Create .fai/.genome file from .fasta reference genome

    ```bash
    samtools faidx ref_genome.fasta
    ```

    - Separate out first two columns to new file

    ```bash
    awk -v OFS='\t' {'print $1,$2'} ref_genome.fasta.fai > ref_genome.genome
    ```

    - Source: https://www.biostars.org/p/70795/
- If .dict file does not exist
    - Create .dict with Picard from .fasta reference genome

    ```bash
    java -jar picard.jar CreateSequenceDictionary R=ref_genome.fasta O=ref_genome.dict
    ```
- If .interval_list file (aka Targets Interval file) does not exist
    - Sort targets.bed file (aka BED Interval file) if needed

    ```bash
    sort -V -k1,1 -k2,2 targets.bed > targets_sorted.bed
    ```

    - Create .interval_list with Picard from .dict file

    ```bash
    java -jar picard.jar BedToIntervalList I=targets.bed O=targets.interval_list SD=ref_genome.dict SORT=true
    ```

    - Notice: the Picard syntax may be changing in the near future