## Overview

**Author: Sharon Grim <sharon.grim@whoi.edu>**

> *Edit 8/1/2023: I am in the process of making this a slurm submission script that sets up the upload environment. Maybe also parses your ascp command. Lmk*

The supported method to upload data from WHOI's HPC server, Poseidon, to NCBI SRA is to use Aspera Connect.


> _(If your data are NOT on Poseidon, e.g. they are on Google Drive, you can use Globus to transfer those data from Google Drive to Poseidon._
>
> _Last option is to download them locally and upload them via FTP or HTTP, but now your bottleneck is your internet speed.)_


I installed a Singularity container for ASCP to be able to upload files to SRA. All Singularity containers will be accessible here:

`/proj/omics/bioinfo/databases/nfx_singularity_cache`

****

## Instructions
Here is how to use ASCP via the Singularity container:

 

1. Log into Poseidon    
2. Start a job on Poseidon

 

 `srun -N 1 -n 1 --mem=2G --time=01:00:00 --pty bash`


3a. (optional) Start a screen or tmux session to be able to resume this if your terminal window closes.


 `screen`

_(Or)_

 `tmux new -s ascp`


3b. Load the required modules.

```
module load bio
module load singularity/3.7
```

4. Check that your profile in the container looks okay.


 `singularity exec --cleanenv /proj/omics/bioinfo/databases/nfx_singularity_cache/aspera_connect.sif env`


4a. Singularity one-liner:

```
singularity shell \
--bind="/proj/omics/,/vortexfs1/omics/" \
/proj/omics/bioinfo/databases/nfx_singularity_cache/aspera_connect.sif
```


4b. Or split it up.

```
export SINGULARITY_BIND="/vortexfs1/omics/,/proj/omics/"
singularity shell /proj/omics/bioinfo/databases/nfx_singularity_cache/aspera_connect.sif
```


5. This is just like a regular shell, but now the command ascp works. You can go anywhere, such as

`cd /vortexfs1/omics/huber/mserres/`


6. Use ascp as follows:
```
ascp -i /proj/omics/huber/mserres/aspera.openssh -QT -l500m -k1 -d /proj/omics/huber/mserres/Siders/Raw_Sequence_Files/*/  subasp@upload.ncbi.nlm.nih.gov:uploads/mserres_whoi.edu_UHtEIL0j
```

For subsequent uploads, the command looks like:
```
ascp -i {key location} -QT -l500m -k1 -d {/path/to/directory/with/raw/fastq/files/} subasp@upload.ncbi.nlm.nih.gov:uploads/{username}_whoi.edu_{distinct_directory}
```

***

### Advanced uses

this space left blank intentionally