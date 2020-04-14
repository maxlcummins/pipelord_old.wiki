# Introduction
This wiki will provide information on how to set up and run [Snakemake]() workflows to perform the analysis you require. It assumes that you have access to the [UTS iHPC](), that you have [miniconda]() installed and that you have a basic understanding of bash and job submission systems on this cluster. Note that if you are running your work on the [eresearch HPC]() these workflows will not work. We may modify the workflows and how to's in a fashion that lets them be run on either cluster.

# Troubleshooting
Please note the [FAQ section]() in the sidebar. Please check there to see if your issues are covered in this section, then check the Issues tab above or accessible [here](). If you cannot solve your issue in this way, try googling the most informative looking parts of your error messages to see if others have had your problems more generally on the world wide interwebs. Failing success, only then should you post in the issues tab.

# About Snakemake
All workflows in pipelord are orchestrated using the architecture of [Snakemake](). Snakemake is a workflow management system aimed at facilitating the coordination, documentation of reproducible and scalable computational analysis.

# Snakemake installation
Snakemake can be installed using the command on the line below. Note that different versions of Snakemake may cause conflicts with scripts.
```
conda create -n snakemake -c bioconda snakemake
```

Note: Most Snakefiles were built using Snakemake version 5.4.5, so it may be helpful to install that version of Snakemake if you are having difficulties getting things running:

```
conda create -n snakemake -c bioconda snakemake=5.4.5
```
