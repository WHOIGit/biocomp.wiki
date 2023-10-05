# What do you do with your duplicate files?

## Reproducible science means doing it over and over...

Let's say you run an analysis in 2021 on 24 samples that had the 16S rRNA gene sequenced via amplicon sequencing.
You start with **raw data** but can end up with some or all of the following:
* trimmed and QC'ed
* merged from different lanes/runs
* overlapping reads merged into continuous 16S rRNA gene sequences
* a set of unique reads from the study representing the ASV/OTUs present

Say you made a script to process this, and put these results in `/proj/omics/robots/yup/cool2021/`

You work with these datasets, and it looks interesting--
**But wait!**

You sequence an additional 24 samples and want to include them. So you go back to your notes, find where you did your computational work, and follow those steps to trim, merge, and include the new samples in the analysis--

Oh, but the script you used to trim, QC, merge, and generate ASVs, started from the directory with all the raw files, and you have to make a new directory for the new results. Cool v2.

`/proj/omics/robots/yup/cool2023/`

Assuming your software and options didn't change, it's likely you now have duplicate file(s) in those directories. Over time, the density of those duplicate files can fill your drive, then you get a pointed message from your PI or WHOI IT that you're using more than your Fair Share of space.

***
## Find and remove duplicate files to streamline storage and analyses

I made a script to find your duplicate files so you can figure out which one(s) to keep.

Use it as follows:

    sbatch /proj/omics/bioinfo/scripts/slurm/mcgomics_find_dupes.sh <output> <dir>

where *dir* is the directory you want to search for duplicate files (make it a place that you have privileges), and it'll write out a text file called **hash-dupes_<slurm_job_id>.txt** to the *output* directory.


For example:

    sbatch /proj/omics/bioinfo/scripts/slurm/mcgomics_find_dupes.sh ~/projects ~/projects

will look for duplicate files in your **projects** folder in your **HOME** directory on Poseidon, and output the **hash-dupes_<slurm_job_id>.txt** file in that same folder. It looks for identical md5sum values across the files in that directory, then provides the location and filenames of potential duplicates.


Try it out and see!

***
*Sharon Grim <sharon.grim@whoi.edu*