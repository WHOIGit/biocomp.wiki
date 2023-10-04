At today's MCGOmics Bash session, we went over several aspects of job submission on Poseidon and data parsing.

## Checking job efficiency on Poseidon

`seff <job_id>`

e.g. 
**seff 3162891**

* Job ID: 3162891
* Cluster: slurm_cluster
* User/Group: sharon.grim/domain users
* State: CANCELLED (exit code 0)
* Nodes: 1
* Cores per node: 2
* CPU Utilized: 00:23:52
* CPU Efficiency: 12.76% of 03:07:00 core-walltime
* Job Wall-clock time: 01:33:30
* Memory Utilized: 16.20 GB
* Memory Efficiency: 101.23% of 16.00 GB

***


## Sourcing your shell profiles to get your aliases

What's an *alias*? In the Unix shell, it's shorthand for a command. I have two aliases in my profile on Poseidon:

    more .bashrc

    alias soar="srun -N 1 -n 1 --mem=1G --time=01:00:00 --pty bash"
    alias soar2="srun -p compute -N 1 --mem=1gb --time=02:00:00 --ntasks-per-node 2 
--pty bash"

So when I log into Poseidon, I can type **soar** and launch a 1-hr long, interactive job to putz around on the server. If I wanted a longer job, I'd type **soar2**.


To make sure your aliases are accessible, you want to *source the profile*. To source a bash profile:

    cd ~
    source .bashrc

***

## Writing small scripts to submit in a sbatch job

If you need to process the download of files from SRA through fasterq-dump, a for loop might do the job:

    for f in `cat sra_ids.txt`; do
        echo $f
        fasterq-dump --split-3 --verbose -O sras/ $f
    done


Your file *sra_ids.txt* would have one SRA accession number per line.


Take this for_loop and put it in a shell script for extra portability:

    #!/bin/bash

    for f in `cat sra_ids.txt`; do
        echo $f
        fasterq-dump --split-3 --verbose -O sras/ $f
    done

If you make it a **bash script** by including that first line *(#!/bin/bash)*, make it **executable**:

    chmod +x for_loop.sh


Then you can submit it to Poseidon as a batch script:

    sbatch -p compute -t 1:00 --mem=8G for_loop.sh

