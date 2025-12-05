# Goodbye /vortexfs1

*20251205*

*Sharon Grim*
***

In October 2025, WHOI IT notified all users of the HPC, "*we will be retiring the /vortexfs1 storage mappings (including symbolic links)*" at the end of November. After all WHOI research data storage was migrated from vortex to the new hardware VAST back in 2023, these paths to vortexfs1 were maintained as mirrors to ease the transition. But now it's time to say goodbye to `/vortexfs1` path mappings.

Specifically, the deprecated mappings and current paths are:
*  `/vortexfs1/omics` -> `/proj/omics`
*  `/vortexfs1/home` -> `/user`
*  `/vortexfs1/scratch` -> `/scratch`

To help you find `/vortexfs1` paths in your data files, I wrote a bash script that you can run in any directory you can access.

```
sbatch /proj/omics/bioinfo/scripts/slurm/1_mcgomics_identify_vortexfs1.sh $INDIR
```

where $INDIR = full directory path you are searching

If you want to test this out, request fewer resources such as:
```
	sbatch --time=00:15 --cpus-per-task=1 --mem=1Gb --partition=compute 
	/proj/omics/bioinfo/scripts/slurm/1_mcgomics_identify_vortexfs1.sh ~
```

***

For example, I ran the script to identify any files in a subdirectory that contained /vortexfs1 mappings. Here is the output:

```
bash /proj/omics/bioinfo/scripts/slurm/1_mcgomics_identify_vortexfs1.sh  /user/sharon.grim/sandbox/lipidomics
# Found 1 files: 
# /user/sharon.grim/sandbox/lipidomics/processing.R
# Here is where we write the found files:  /user/sharon.grim/found_vortexfs1_filenames_01_sandbox_lipidomics_6444.tsv
# Here is where we write the found lines:  /user/sharon.grim/found_vortexfs1_filelines_01_sandbox_lipidomics_6444.tsv

```

If there weren't any files with references to vortexfs1, you'd see this output:

```
# Found 2 files: 
# /user/sharon.grim/projects/kujawinski/sharongrim.mzconfig
# /user/sharon.grim/projects/kujawinski/sharongrim.mzuser
# No results found in the provided directory: /user/sharon.grim/projects/kujawinski 
```

***

The output files (`found_vortexfs1_filenames_*.tsv` and `found_vortexfs1_filelines_*.tsv`) will list both the filenames and the lines in those files with the matches to `/vortexfs1/omics`, `/vortexfs1/home`, and `/vortexfs1/scratch`.



