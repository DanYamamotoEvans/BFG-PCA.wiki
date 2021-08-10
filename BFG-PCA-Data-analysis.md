# Overview
This page describes step-by-step details of the data analysis BFG-PCA script, and required inputs.
There are four major steps to analyze BFG-PCA data from raw fastq files.
A dedicated jupyter-notebook is prepared in the [GitHub repository](https://github.com/DanYamamotoEvans/BFG-PCA) for each of the four steps. 

- Barcode calling
> This notebook creates the BLAST databse based on your barcode database file, and performs BLAST on the fastq files you provide. The results will be parsed to combine the count data. Please look at the wiki for input file specifications.

- Normalization
> This notebook normalizes the count data, and compute raw PPI signals based on the barcode counts in the control condition and auto-activity level. It will also output some csv files for plotting stats.

- Performance measure
> Based on the normalized scores, this notebook computes the agreement against the BioGRID database. It will compute the agreement for various percentile values of the PPI scores generated from multiple replicates.

- Visualization
> This notebook will help you plot the data you obtained from the BFG screening. Please go to the visualization page in the wiki for more details on the plots.


***
# Preparing the Inputs 

***

# Barcode calling

***

# Normalization

***

# Performance measure

***

# Visualization

***
