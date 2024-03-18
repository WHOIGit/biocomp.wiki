## Overview

**Author: Sharon Grim <sharon.grim@whoi.edu>**



I installed a Singularity container for Alphafold2. All Singularity containers will be accessible here:

`/proj/omics/bioinfo/databases/nfx_singularity_cache`

****

## Instructions
Here is how to use Alphafold2 via the Singularity container:

 

1. Log into Poseidon    
2. Start a job on Poseidon

 

 `srun -N 1 -n 1 --mem=2G --time=01:00:00 --pty bash`


3. Load the required modules.

```
module load bio
module load singularity
```

4. Check that your profile in the container looks okay.

```
 singularity exec --cleanenv /proj/omics/bioinfo/databases/nfx_singularity_cache/alphafold2.sif env
```


4a. Singularity one-liner:

```
singularity shell \
--cleanenv \
--bind="/proj/omics/,/scratch/${USER},/user/${USER}" \
/proj/omics/bioinfo/databases/nfx_singularity_cache/alphafold2.sif
```


4b. Or split it up.

```
export SINGULARITY_BIND="/proj/omics/,/scratch/${USER},/user/${USER}"
singularity shell /proj/omics/bioinfo/databases/nfx_singularity_cache/alphafold2.sif
```


5. This is just like a regular shell, but now the command ascp works. You can go anywhere, such as

`cd /proj/omics/`




Make an example file for your protein analyses. Here put it in $HOME and made a new directory for output in $SCRATCH.

```
cd $SCRATCH
pwd
mkdir -p alphafold_test/

cd $HOME
vi alphafold_test.faa

```

Let's try out the container. Here are two ways, first in a "shell format":

```
singularity shell \
--cleanenv \
--bind="/proj/omics/,/scratch/${USER},/user/${USER}" \
/proj/omics/bioinfo/databases/nfx_singularity_cache/alphafold2.sif

python3 /app/alphafold/run_alphafold.py \
--fasta_paths=~/alphafold_test.faa \
--max_template_date=2024-12-31 \
--data_dir=/proj/omics/bioinfo/databases/alphafold2/ \
--output_dir=$SCRATCH/alphafold_test/

```



***

### Advanced uses

this space left blank intentionally