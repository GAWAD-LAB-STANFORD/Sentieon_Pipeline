This folder keeps old scripts and notes. Nothing in submit_all.sh or scripts/ calls a file in it. The email subject and the /oak paths below refer to the lab's internal mail and Oak storage.

# Earlier master scripts
- `high_priority_submit_all.sh` and `test_submit_all.sh` are earlier versions of `submit_all.sh`. They were moved here from `scripts/` and `test/`.
- `high_priority_submit_all.sh` sets `PIPELINE_DIR` to `/oak/stanford/groups/cgawad/Scripts/Sentieon_Pipeline`, and `test_submit_all.sh` sets it to the folder that holds the script. In both, *-d* replaces it.
- Both submit their steps as `${PIPELINE_DIR}/<name>`, for example `1_sentieon_BAM_construction.sh`, `3_germline_variant_calling.sh` and `4_vcf_concat.sh`. Those names were at the top of the repo until commit f53dcd6 moved or removed them on 2024-02-12. With `PIPELINE_DIR` at the top of the repo, at `old/` or at the Oak path, sbatch cannot open them, and neither script queues a pipeline step after demultiplexing.
- In both scripts, *--skip_variant_call* and *--only_variant_call* set their variable to 0, the default, and have no effect. `submit_all.sh` sets both variables to 1 and exits if either is combined with *--scan2*.

# Sentieon instructions
- Sentieon loading and license
    - Refer to email with subject "FW: [SRCC #57081] SCAN2 performance"
- Sentieon instruction manual
    - https://support.sentieon.com/manual/introduction/intro/
- Sentieon HPC cluster parallelization instructions
    - https://github.com/Sentieon/Sentieon-cwl
- Github running instructions
    - https://github.com/Sentieon/sentieon-dnascope-ml


# Test data location
- Miniseq WGS run
    - /oak/stanford/groups/cgawad/Cancer_Studies/SC_MRD_Immunogenotyping/210921_MRD_BALL_4084Bulk_CNV/
- Nova-seq WGS run
    - /oak/stanford/groups/cgawad/Cancer_Studies/SC_MRD_Immunogenotyping/2021-03-15_CellReport_WGS/
