

# Final Project - Analysis of Blood Cells in Non-Hodgkin Lymphoma Patients

## By Kyle Wakerley



#### Overview



This project explores single-cell RNA sequencing data from patients with cutaneous T-cell lymphoma (CTCL) and healthy controls. Analyses include exploratory data analysis, dimensionality reduction, and multinomial logistic regression.



The data used for my analyses can be found at this link: https://cellxgene.cziscience.com/collections/be2285ed-d27d-4249-97a2-9b23ea924413. The blood data (I did not use the skin data) is downloaded by navigating to "A single-cell atlas identifies oncogenic transcriptional programs and immune escape mechanisms in CTCL (blood)". The downloaded data is a H5AD file, around 3.15 gigabytes. Use the read\_h5ad function through the anndataR package to load the data in as a Seurat object. For my analysis, the subsetted data was created using an in-house function (lines 45-75 in project.qmd), and saved using R's saveRDS function. Loading the subset can done using readRDS() to avoid having to reload the large dataset again.



#### Software



All compuataions were done in R4.5.1. The packages and versions used are listed below. LateX is required to render the document.



anndataR - 1.0.2

Seurat - 5.6.0

dplyr - 1.2.1

ggplot2 - 4.0.3

tidyverse - 2.0.0

knitr - 1.52

patchwork - 1.3.2

tidytext -  0.4.3

forcats - 1.0.1

Matrix - 1.7-3

pheatmap - 1.0.13

tibble - 3.3.0

nnet - 7.3-20



#### Files



project.qmd contains all of the raw code used to create the project figures. Note that not all figures and exploratory analysis was mentioned on the report or the presentation slides. 



Final\_Project\_Report.qmd contains all code used to render the final report. 



Final\_Project\_Report.pdf is the associated PDF report file.



Supplementary\_Figures.qmd is the quarto document used to generate the supplementary figures.



Supplementary\_Figures.pdf is the supplementary figures document.



Author\_Supplemental\_Methods\_References\_and\_Figures.pdf The authors provide a supplemental figures and methods document, which explain a lot of the packages they used, code they ran, and detailed information on how the data was collected.



Wang\_et\_al.pdf is the original author paper.



references.bib



vancouver-superscript.csl



#### Reproducing the Analysis



1. Download the dataset on CellxGene
2. Install and load the above packages
3. Replace current data file destinations with your own
4. Subset the data if necessary
5. Run the project.qmd file
6. Render





