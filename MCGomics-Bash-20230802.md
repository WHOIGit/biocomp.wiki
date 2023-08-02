
###### tags: `Meeting` `MCGomics Bash` `R` `omics`

:::info
- **Location:** Fye 134
- **Date:** Aug 2, 2023 1-2pm
- **Agenda**
1. Intros
2. Topics to discuss?
3. Follow up
- **Contact:** Sharon <sharon.grim@whoi.edu>
- **Host:** SG

:::

## Intros

I'm hoping to hold frequent discussions with MCG members interested in running computational biology tools and bioinformatics analyses, both on their local machines as well as on the HPC.

 
We're calling these sessions
<center><b>MCGomics Bash</b></center>

---
## Topics to discuss

### Using DESeq2 and/or edgeR to analyze differential expression patterns in meta'omics data

#### Motivation
Here's an example experiment. 
- You have two locations
- four treatments
- four timepoints in that experiment.
- In addition, within one of those locations, you have three distinct biomes. 

You want to determine what genes are significantly differentially expressed due to treatment, over time, or between locations. Or due to a combination of those factors.

For this demonstration I am referencing a [repository](https://github.com/labsyspharm/seqpain) that uses some very specific terms. The experiment was designed to understand genetic expression in human samples that were treated with different chemicals. The analyses relies on a well-curated human reference genome/transcriptome available via [AnnotationHub](https://bioconductor.org/packages/release/bioc/html/AnnotationHub.html). 

#### A MCGomics-specific version of this repository is available [here](https://github.com/WHOIGit/super-waffle/)


## Follow up
---
- Hugo Tavares wrote a tutorial about [creatively phrasing the formula design](https://github.com/tavareshugo/tutorial_DESeq2_contrasts). What if you don't want DESeq2 to use the first sample it encounters as the control/baseline? In the formula design, use "~0 + " [as described here:](https://github.com/tavareshugo/tutorial_DESeq2_contrasts/blob/main/DESeq2_contrasts.md#extra-recoding-the-design-slide-12)

```
    - "~0 + celltype_treatment_timepoint + SeqRun"
```


- What happens when you don't have the density of replicates to satisfy DESeq2, but you still want to compare between two of the conditions? Make dummy groups to trick DeSeq2 into accepting your the design:

```
df <- data.frame(
   Sample_name = c(interaction(c("FS", "LV"), seq(891,917), sep = "") %>%
                  simplify %>%
                  levels())) %>%
   dplyr::mutate(sample = paste0(Sample_name, "_RNA_abundance.tsv")) %>%
   dplyr::mutate(Sample_name = factor(Sample_name))

```


