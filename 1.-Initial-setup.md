# Introduction
This wiki will provide information on how to set up and run [Snakemake]() workflows to perform the analysis you require. It assumes that you have access to the [UTS iHPC](), that you have [miniconda]() installed and that you have a basic understanding of bash and job submission systems on this cluster. Note that if you are running your work on the [eresearch HPC]() these workflows will not work. We may modify the workflows and how to's in a fashion that lets them be run on either cluster.

# Troubleshooting
Please note the [FAQ section]() in the sidebar. Please check there to see if your issues are covered in this section, then check the Issues tab above or accessible [here](). If you cannot solve your issue in this way, try googling the most informative looking parts of your error messages to see if others have had your problems more generally on the world wide interwebs. Failing success, only then should you post in the issues tab.

# About Snakemake
All workflows in pipelord are orchestrated using the architecture of [Snakemake](). Snakemake is a workflow management system aimed at facilitating the coordination, documentation of reproducible and scalable computational analysis. Snakemake will be briefly described here but if you want to have even the slightest idea of what you are doing it is important you read the documentation and also consider developing your own simple Snakemake workflows to get an understanding of how they work.


# Snakemake installation
Snakemake can be installed using the command on the line below. Note that different versions of Snakemake may cause conflicts with scripts. If you have difficulties in installation first ensure you have miniconda installed properly and then consult the Snakemake installation documentation.

```
conda create -n snakemake -c bioconda snakemake
```

Note: Most Snakefiles were built using Snakemake version 5.4.5, so it may be helpful to install that version of Snakemake if you are having difficulties getting things running:

```
conda create -n snakemake -c bioconda snakemake=5.4.5
```

# Snakemake and pipelord
Snakemake pipelines are directed by snakefiles. These are written in a modified Python syntax, and they break down a pipeline into specific steps known as rules. Each rule typically has a specific input file(s) and output file(s), and the outputs of rules can be passed as the input of rules for subsequent steps.

Typically a Snakemake workflow from pipelord will consist of:
1. One or more files which specify the software and software versions used by the workflow (the dependencies).
2. A config file wherein the paths to input files and other parameters can be configured
3. A snakefile which directs the workflow 

Lets take a look at [abricatelord]() as an example.
```
.
├── config
│   ├── abricate.yaml
│   └── config.yaml
└── Snakefile

1 directory, 3 files
```

In this case, ```abricate.yaml```, ```config.yaml``` and ```Snakefile``` constitute these files. Note that the first two of these files are in a directory called ```config```, which is typical of snakemake workflows from pipelord.

# Editing config.yaml


# Snakemake usage

# 