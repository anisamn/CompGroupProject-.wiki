# Welcome to the scRNA-Seq Variation in Heart Cells Design Document! 

This project was completed by Anisa Nasse, Sid Mehrotra, Saavan Patel and Samantha Rutherford for Dr. Wheeler's COMP 383/483 Computational Biology course. 
The project is meant to add and improve the original 'scRNA-Seq Variation in Mouse Heart Pipeline' created by the Barefield Lab.  

## Overview 
The coordinated contraction of a heartbeat is established by the cardiac conduction system. This is an organization of muscle cells in the walls of the heart, essential for its formation and functioning. Disturbances to this system can lead to health defects and even death.
The cardiac conduction system is made up of the sinoatrial node, His bundle, Purkinje fibers, atrioventricular node, and bundle branch. The distinctive components of the cardiac conduction system contain significant intracomponent cell-type heterogeneity, meaning all parts contain unique cardiac cell types, each with their own set of properties.
An analysis of the individual cells within the cardiac conduction system can aid researchers in developing a better understanding of heart development and functioning. 
The complexity of tissue within this system prevents in depth investigation on the cells within. When studying the molecular signatures of cardiac conduction cell types, a number of challenges arise. 
These include: 
- Low total number of muscle cells within the heart
- Understanding the complex organization of the cardiac conduction system  
- Difficulty isolating the muscle cells from the heart 
- limited number of molecular markers for the cells within the cardiac conduction system

To avoid these issues, single-cell RNA sequencing (scRNA-seq) is used to allow for global gene expression analysis at a single cell resolution. ScRNA-seq can find expression differences between individual cells in tissues. The goal of the original scRNA-Seq Variation in Mouse Heart Pipeline was to create a software tool that would remap, quantify and cluster developing mouse heart cells from their NCBI GEO Repository (https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE132658). This tool can be used to find genes within the cardiac conduction system that express high variance within clusters. 

### References 
Goodyer, W. R., Beyersdorf, B. M., Paik, D. T., Tian, L., Li, G., Buikema, J. W., Chirikian, O., Choi, S., Venkatraman, S., Adams, E. L., Tessier-Lavigne, M., Wu, J. C., &amp; Wu, S. M. (2019). Transcriptomic profiling of the developing cardiac conduction system at single-cell resolution. Circulation Research, 125(4), 379–397. https://doi.org/10.1161/circresaha.118.314578 

## Context 
As mentioned above, single-cell RNA sequencing is used for global gene expression analysis at a single cell resolution and to improve research on cell-type heterogeneity of cells within the same tissue type. An understanding of cell heterogeneity is significant for developing targeted drugs and for the creation of new therapeutic approaches. It can also allow for a deeper understanding of the tissues and systems that use these cells. To identify the cells present, and map them to clusters, the pipeline scRNA-Seq Variation in Mouse Heart was created. The tool was created to retrieve fastq files from NCBI and map the reads pulled to a heart model created by CellRanger. The CellRanger output, combined with analysis by Seurat, can then be used to make plots and tables of significant clusters and differentially expressed features.  
To add to the original scRNA-Seq Variation in Mouse Heart tool, a new parameter will be added after the clustering stage of pipeline two that will create a list of highly expressed MYBPHL positive cells, identify a list of highly expressed genes from these cells, then re-cluster the list of highly expressed genes. The MYBPHL gene is of interest because... 

### Pipeline Breakdown
 
![COMPgpWorkflow (2)](https://user-images.githubusercontent.com/125702969/227303265-af49239c-505d-47e4-9476-5bd7e17c3b5d.png)
# change image size!
# change flow to include new goal
The original tool works in two pipelines. Pipeline one brings in related SRA data from NCBI, converts it to CellRanger useable form, then passes it to the tool CellRanger. Pipeline two brings in related GEO data from NCBI, reformats it to Seurat usable form, then passes it to a final step that runs Seurat, clusters and quantifies the cells identified. In the end, the program outputs a folder called 'seurat_output' that contains t-SNE plots for the three zones of clustered cells and tables of significant clusters in each zone. 

## Goals and Non-Goals 
This pipeline will help researchers more easily differentiate cells from the same tissue samples. 
### Goals 
- Main goal: Add a parameter that re-clusters highly expressed genes of cells that are MYBPHL positive. 
-- if time -- 
- With clusters, sort and identify new clusters from hallmark gene list 
- Find and list highly differently expressed genes 
### Non-Goals 
- Don't worry too much about errors in pipeline one 
- Don't need to combine pipelines one and two 
- Don't worry too much about plots output by pipeline 2

## Proposed Solution 
![COMPgpWorkflow (3)](https://user-images.githubusercontent.com/125702969/227310721-23fb91d4-4b5f-41c7-8a1e-86d1c8c3948e.png)
The original scRNA-Seq Variation in Mouse Heart tool is made up of two pipelines. The first is made of of four steps wherein the program creates two folders that will be filled with genomic data and FastQ files. It then retrieves heart cell SRA data from NCBI, converts it to a CellRanger readable form, then passes it to the tool CellRanger. Outputs from CellRanger will fill the 'cellranger_output' file. The second pipeline works in two steps before passing its outputs to a final program. It first obtains related GEO information, and passes the CellRanger and GEO data to 'Clustering.R'. In a final step, the genomic information is quantified and clustered. Once 'Clustering.R' has finished, the program creates a file containing six outputs. Three are images of the gene clusters from each zone, and three are tables containing gene information of the contents of each zone.   

![COMPgpWorkflow (1)](https://user-images.githubusercontent.com/125702969/227280361-35b35634-d0da-4003-8a6d-f23735daa36f.png)
![COMPgpWorkflow](https://user-images.githubusercontent.com/125702969/227393937-d72af62e-aec8-4467-913a-bcf7bc7c1e8c.png)


The main goals are to merge the two pipelines as suggested by the original scRNA-Seq Variation in Mouse Heart Pipeline GitHub and to add a parameter to pipeline two that would see if genes of interest are highly expressed from the output CSVs. **(A.)** This is where the proposed merging of the two pipelined will occurr. **(B.)** This is where the optional parameters mentioned in 'Goals and Non-Goals' will be added.  


## Milestones 
- Completion of extraction of MYBPHL positive cells (A) by April 5th 
- Completion of list of highly expressed genes from positive cells (B) by April 12th 
- Completion of list re-clustering (C) by April 24th

### Timeline 

| Week | Anisa | Sid | Saavan | Samantha | 
| --- | --- | --- | --- | --- |
| March 17th | Read papers and install software | Read papers and install software | Read papers and install software | Read papers and install software | 
| March 21st | Write design doc and work on presentation, create a better timeline | Brainstorm design doc and work on presentation, create timeline | Brainstorm design doc and work on presentation, create timeline | Brainstorm design doc and work on presentation, create timeline |
| March 27th |  Fully understand pipeline by Tuesday at 4pm, on Tueday, plan out how coding will be distributed, start working on extraction of MYBPH+ cells |  Fully understand pipeline by Tuesday at 4pm, on Tueday, plan out how coding will be distributed, start working on extraction of MYBPH+ cells |  Fully understand pipeline by Tuesday at 4pm, on Tueday, plan out how coding will be distributed, start working on extraction of MYBPH+ cells |  Fully understand pipeline by Tuesday at 4pm, on Tueday, plan out how coding will be distributed, start working on extraction of MYBPH+ cells |
| April 3rd | Finish extraction of MYBPH+ cells, start on list of highly expressed genes | Finish extraction of MYBPH+ cells, start on list of highly expressed genes | Finish extraction of MYBPH+ cells, start on list of highly expressed genes | Finish extraction of MYBPH+ cells, start on list of highly expressed genes | 
| April 10th | Finish gene list, start on reclustering – Meeting with Barefield | Finish gene list, start on reclustering – Meeting with Barefield | Finish gene list, start on reclustering – Meeting with Barefield | Finish gene list, start on reclustering – Meeting with Barefield |
| April 17th | Finish reclustering, Test and debug pipeline, implement comments from Dr. Barefield | Finish reclustering, Test and debug pipeline, implement comments from Dr. Barefield | Finish reclustering, Test and debug pipeline, implement comments from Dr. Barefield | Finish reclustering, Test and debug pipeline, implement comments from Dr. Barefield |
| April 24th | Prepare final presentation, Test and debug pipeline | Prepare final presentation, Test and debug pipeline | Prepare final presentation, Test and debug pipeline | Prepare final presentation, Test and debug pipeline |