# Singularity images on /proj/omics/

Many popular bioinformatics software and tools are available as [Singularity](https://apptainer.org/user-docs/3.8/index.html) or [Docker](https://www.docker.com/) containers. Accessing software via containers reduces conflicts between software dependencies, allows you to "drop in" to virtual environments with that software without needing to install them yourself, and can be easily updated when developers release fixes.

-----

For MCGomics users, I download and verify Singularity software containers to `/proj/omics/bioinfo/databases/nfx_singularity_cache/`. When you are on Poseidon, to load any of these as if you were in a shell environment, first start a job then:

```
module load singularity
singularity shell \
	--cleanenv \
	--bind="/proj/omics/,/vortexfs1/omics/,/vortexfs1/scratch/${USER},/vortexfs1/home/${USER}" \
	/proj/omics/bioinfo/databases/nfx_singularity_cache/{image.sif}
```

Since you're entering a container that is in essence a "new environment", you need to "bind" the paths to common directories, like `/proj/omics/` and the `scratch` directory, so that you can interact with those directories within the container.


Then once you are "in the container" you can run commands that should be accessible via the software.

-----

Another way to use the containerized software is to provide it the command you need with `singularity exec`. For example, to use [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki/Trinity-in-Docker#running-trinity-using-singularity) in a Singularity container:

```
singularity exec \
	--cleanenv \
	--bind="/proj/omics/,/vortexfs1/omics/,/vortexfs1/scratch/${USER},/vortexfs1/home/${USER}" \
	/proj/omics/bioinfo/databases/nfx_singularity_cache/trinity_2.15.1.simg  Trinity \
	--seqType fq \
	--left ${indir}/reads_1.fq.gz  \
	--right ${indir}/reads_2.fq.gz \
	--max_memory 1G \
	--CPU 4 \
	--output ${outdir}/trinity_out_dir
```

Take note that the tool's options for resource allocation (`--max_memory` and `--CPU`) need to **match or be less than** the job resources you requested. 

----

Some software containers have helper scripts to generate the necessary environment paths for you to effectively use the Singularity container. RStudio is an IDE for the R programming language, and you can also use the HPC resources to run RStudio via a Singularity container.

Let me know if you want to see more software containers!

----
_Sharon Grim_ <sharon.grim@whoi.edu>