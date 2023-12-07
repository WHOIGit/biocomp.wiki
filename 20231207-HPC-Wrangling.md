_2023-12-07_
----
## On Poseidon HPC, how do we keep track of the jobs we submit and their resource allocation?


Slurm job scheduler on the Poseidon HPC lets you query your jobs by user (`-u`) and get some statistics:
```
sacct -u sharon.grim --starttime=2023-06-30 --state=CD,S,TO --format=JobID,JobName,ReqTres,ReqCPUS,CPUTime,ReqMem,MaxVMSize,Elapsed

sacct -u sharon.grim --starttime=2023-06-30 --state=CD,S,TO --name=rstudio_singularity --brief
```

In jobs named `rstudio_singularity` I was attempting to make a Tx2Gene Db to use in DESeq2 in RStudio. From these statistics, I determined that I was submitting jobs that requested 8Gb or 16Gb of memory. But the job error code suggested I needed more than 16Gb memory. So I submitted a job requesting 32Gb of memory, and wanted to check its allocations:

```
scontrol show job 3162940 -dd
````
If you want to see the metrics after the job has completed, you can specify the job id (`-j`):

`sacct -j 3162891 --format=JobID,JobName,CPUTime,TotalCPU,ReqMem,MaxRSS,Elapsed,AllocTres`

or

`seff 3162891`

-----
## _Other references:_

[HMS: Command Cheat Sheet for their HPC](https://harvardmed.atlassian.net/wiki/spaces/O2/pages/1594261585/O2+Command+CheatSheet)

[HMS: Optimizing Jobs](https://harvardmed.atlassian.net/wiki/spaces/O2/pages/2061598721/Optimizing+O2+Jobs)

[Slurm Workload Manager](https://slurm.schedmd.com/resource_limits.html)

-----
Qs? ping Sharon Grim <sharon.grim@whoi.edu>