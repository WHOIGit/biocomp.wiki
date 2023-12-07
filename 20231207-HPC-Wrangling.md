On Poseidon HPC, how do we keep track of the jobs we submit and their resource allocation?


Slurm job scheduler on the Poseidon HPC lets you query your jobs by user and get some statistics:
```
sacct -u sharon.grim --starttime=2023-06-30 --state=CD,S,TO --format=JobID,JobName,ReqTres,ReqCPUS,CPUTime,ReqMem,MaxVMSize,Elapsed

sacct -u sharon.grim --starttime=2023-06-30 --state=CD,S,TO --name=rstudio_singularity --brief
```

In this job I was attempting to make a Tx2Gene Db to use in DESeq2 in RStudio. From these statistics, I determined that I was submitting jobs that requested 8Gb or 16Gb of memory. But the job error code suggested I needed more than 16Gb memory.

```
scontrol show job 3162940 -dd
sacct -j 3162891 --format=JobID,JobName,CPUTime,TotalCPU,ReqMem,MaxRSS,Elapsed,AllocTres
seff 3162891
```