_March 14, 2024_

First, Happy Pi Day! _(03.14)_

On the HPC Poseidon server, users have access to a _**home**_ directory (backed up, 1TB storage) and a _**scratch**_ directory (not backed up, shared 200TB, users need to manage their data storage and frequently clean their space). Our group also uses the **_omics_** directory for storage and bioinformatic work.


Since the inception of HPC, we accessed these via `/vortexfs1/home/$USER`, `/vortexfs1/scratch/$USER`, `/vortexfs1/omics/$GROUP`


The `vortexfs1` system is gradually being decommissioned, **likely offline during the summer.** So we need to get in the habit of accessing these directories via

```
$HOME=/user/$USER
$SCRATCH=/scratch/$USER
omics=/proj/omics/$GROUP
```

Many times, folks' notes and code scripts incorporate the full directory paths. Those work currently because `/vortexfs1/*` is mirroring the existing locations. But after it goes offline, referencing your hard-linked paths can throw errors. 

In any new code or notes you generate to use on the HPC, **take the time now to use the updated paths.**

Sometimes in your `.bashrc` profile these paths are used in aliases to more easily access them, instead of typing out the whole directory path. I can help with editing those with you! 

_Questions? Email [Sharon](mailto:sharon.grim@whoi.edu)_