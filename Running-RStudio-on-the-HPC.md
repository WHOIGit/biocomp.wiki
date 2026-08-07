**Author: Sharon Grim <sharon.grim@whoi.edu>**

> Edited 2026-08-07: new HPC server, new R version documented here: [here](https://whoigit.github.io/biocomp/protocols/rstudio_hpc.html)

### Overview
I created a shared directory for the MCG bioinformatics group, where I will deposit databases, software containers, and scripts for users. That is located at `/proj/omics/bioinfo/`


To create an RStudio environment, I wrote a job submission script that invokes the Singularity container software, prepares an RStudio-server location for the user, and provides the user with instructions on accessing the RStudio instance through their browser. The job script outputs those instructions in the user's home directory (`/vortexfs1/home/<user>`)


***

**Step 0: if you don't have an account on the WHOI HPC, go here to request an account on Poseidon: [WHOI HPC account request](https://whoi-it.whoi.edu/new-service-request-form/)**


***

### Instructions

1. Log into Poseidon however you usually do. Many users will log in via:

 `ssh <user>@poseidon.whoi.edu`
 


2. Once you are logged into Poseidon, to start that RStudio-server instance, submit the job script to the HPC by copy+pasting:
 

 `sbatch /proj/omics/bioinfo/scripts/slurm/singularity_launch_rstudio.sh`

> > *Another version that uses a securely generated password for you extra paranoid folk:*
> > `sbatch /proj/omics/bioinfo/scripts/slurm/singularity_securelaunch_rstudio.sh`


You should see text like, `Submitted job <jobid>`

 

3. View the job output in your home directory:
 

 `more /vortexfs1/home/<user>/rstudio-server.job.<jobid>`
 

and follow the instructions to SSH tunnel into the RStudio instance. 


4. That output looks like:

> 1. SSH tunnel from your Local Workstation using the following command:
>
>    `ssh -Nf -L ${LOCALPORT}:${HOSTNAME}:${RINGPORT} ${SINGULARITYENV_USER}@poseidon.whoi.edu`
>
>    and point your web browser to http:// localhost :${LOCALPORT}
>
> 2. log in to RStudio Server using the following credentials:
>
>    user: ${SINGULARITYENV_USER}
>
>    password: ${SINGULARITYENV_PASSWORD}
>
> When done using RStudio Server, terminate the job by:
>
> 1. Exit the RStudio Session ("power" button in the top right corner of the RStudio window)
> 2. Issue the following command on the Poseidon login node:
>
>       scancel -f ${SLURM_JOB_ID}
>

5. When you are finished with RStudio before your job time is up, back in your Terminal/Putty window type

 `scancel -f ${SLURM_JOB_ID}`

***

### Advanced uses

Do you need more time or more resources for your RStudio instance?
Feel free to copy the job submission script to wherever you work on scripts, and modify as you see fit.

 `rsync -zav --update /proj/omics/bioinfo/scripts/slurm/singularity_launch_rstudio.sh $HOME/<sandbox>/modified_singularity_launch_rstudio.sh`

`chmod +x $HOME/<sandbox>/modified_singularity_launch_rstudio.sh`