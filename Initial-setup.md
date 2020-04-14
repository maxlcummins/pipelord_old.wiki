# Introduction
This wiki will provide information on how to set up and run Snakemake workflows to perform the analysis you require. It assumes that you have access to the iHPC, that you have miniconda installed and that you have a basic understanding of bash and job submission systems on this cluster. Note that if you are running your work on the eresearch HPC these workflows will not work. We may modify the workflows and how to's in a fashion that lets them be run on either cluster.

# About Snakemake
All workflows in pipelord are orchestrated using the architecture of Snakemake. Snakemake is a workflow management system aimed at facilitating the coordination, documentation of reproducible and scalable computational analysis.

Snakemake can be installed using the command on the line below. Note that different versions of Snakemake may cause conflicts with scripts. Most Snakefiles were built using Snakemake version 4.5.4, so it may be helpful to install that version of Snakemake if you are having difficulties getting things running.

```
conda create -n snakemake -c bioconda snakemake
```