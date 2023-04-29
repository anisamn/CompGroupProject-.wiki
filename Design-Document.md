# Welcome to the scRNA-Seq Variation in Heart Cells Design Document! 

This project was completed by Anisa Nasse, Sid Mehrotra, Saavan Patel and Samantha Rutherford for Dr. Wheeler's COMP 383/483 Computational Biology course. 
The project is meant to add new parameters to the original 'scRNA-Seq Variation in Mouse Heart Pipeline' created by the Barefield Lab.  

## Overview 
The coordinated contraction of a heartbeat is established by the cardiac conduction system. This is an organization of muscle cells in the walls of the heart, essential for its formation and functioning. Disturbances to this system can lead to health defects and even death.
The cardiac conduction system is made up of the sinoatrial node, His bundle, Purkinje fibers, atrioventricular node, and bundle branch. The distinctive components of the cardiac conduction system contain significant intracomponent cell-type heterogeneity, meaning all parts contain unique cardiac cell types, each with their own set of properties.
An analysis of the individual cells within the cardiac conduction system can aid researchers in developing a better understanding of heart development and functioning. 
The complexity of tissue within this system prevents in depth investigation on the cells within. When studying the molecular signatures of cardiac conduction cell types, a number of challenges arise. 
These include: 
- Low total number of muscle cells within the heart
- Understanding the complex organization of the cardiac conduction system  
- Difficulty isolating the muscle cells from the heart 
- Limited number of molecular markers for the cells within the cardiac conduction system

To avoid these issues, single-cell RNA sequencing (scRNA-seq) is used to allow for global gene expression analysis at a single cell resolution. ScRNA-seq can find expression differences between individual cells in tissues. The goal of the original scRNA-Seq Variation in Mouse Heart Pipeline was to create a software tool that would remap, quantify and cluster developing mouse heart cells from their NCBI GEO Repository (https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE132658). This tool can be used to find genes within the cardiac conduction system that express high variance within clusters. 

### References 
Goodyer, W. R., Beyersdorf, B. M., Paik, D. T., Tian, L., Li, G., Buikema, J. W., Chirikian, O., Choi, S., Venkatraman, S., Adams, E. L., Tessier-Lavigne, M., Wu, J. C., &amp; Wu, S. M. (2019). Transcriptomic profiling of the developing cardiac conduction system at single-cell resolution. Circulation Research, 125(4), 379–397. https://doi.org/10.1161/circresaha.118.314578 

## Context 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;As mentioned above, single-cell RNA sequencing is used for global gene expression analysis at a single cell resolution and to improve research on cell-type heterogeneity within the same tissue type. An understanding of cell heterogeneity is significant for developing targeted drugs and for the creation of new therapeutic approaches. It can also allow for a deeper understanding of the tissues and systems that use these cells. To identify the cells present, and map them to clusters, the pipeline scRNA-Seq Variation in Mouse Heart was created. The tool was created to retrieve fastq files from NCBI and map the reads pulled to a heart model created by CellRanger. The CellRanger output, combined with analysis by Seurat, can then be used to make plots and tables of significant clusters and differentially expressed features.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To add to the original scRNA-Seq Variation in Mouse Heart tool, a new parameter will be made after the clustering stage of pipeline two that will create a list of highly expressed MYBPHL positive cells, identify a list of highly expressed genes from these cells, then re-cluster the list of highly expressed genes. 

### Pipeline Breakdown
<img src="https://user-images.githubusercontent.com/125702969/227303265-af49239c-505d-47e4-9476-5bd7e17c3b5d.png" width="500" height="500">

The original tool works in two pipelines. Pipeline one brings in related SRA data from NCBI, converts it to CellRanger useable form, then passes it to the tool CellRanger. Pipeline two brings in related GEO data from NCBI, reformats it to Seurat usable form, then passes it to a final step that runs Seurat, and clusters and quantifies the cells identified. In the end, the program outputs a folder called 'seurat_output' that contains t-SNE plots for the three zones of clustered cells and tables of significant clusters in each zone. The zones in this case represent the three regions of microdissection from which developing mouse heart cells were harvested. Zone I is the sinoatrial node region, Zone II is the atrioventricular node and His region, and Zone III represents the bundle and Purkinje fiber region. An example of these outputs can be seen in the paper linked in the references below. 

### References 
Goodyer, W. R., Beyersdorf, B. M., Paik, D. T., Tian, L., Li, G., Buikema, J. W., Chirikian, O., Choi, S., Venkatraman, S., Adams, E. L., Tessier-Lavigne, M., Wu, J. C., &amp; Wu, S. M. (2019). Transcriptomic profiling of the developing cardiac conduction system at single-cell resolution. Circulation Research, 125(4), 379–397. https://doi.org/10.1161/circresaha.118.314578 

## Goals and Non-Goals 
This pipeline will help to better understand the roles of key genes within the cardiac conduction system.  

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
Our main goal is to add a parameter to the original scRNA-Seq Variation in Mouse Heart pipeline that re-clusters highly expressed genes of cells that are MYBPHL positive.

### Useful Background:  

Seurat: https://satijalab.org/seurat/  
- R package created for exploration of scRNA-seq data and QC 

Cell Ranger: https://support.10xgenomics.com/single-cell-gene-expression/software/pipelines/latest/what-is-cell-ranger  
- A set of five pipelines that processes scRNA-seq data
 

![COMPgpWorkflow (3)](https://user-images.githubusercontent.com/125702969/227310721-23fb91d4-4b5f-41c7-8a1e-86d1c8c3948e.png)
The original scRNA-Seq Variation in Mouse Heart tool is made up of two pipelines. The first contains four steps wherein the program creates two folders that will be filled with genomic data and FastQ files. It then retrieves heart cell SRA data from NCBI, converts it to a CellRanger readable form, then passes it to the tool CellRanger. Outputs from CellRanger will fill the 'cellranger_output' file. The second pipeline works in two steps before passing its outputs to a final program. It first obtains related GEO information, and passes the CellRanger and GEO data to 'Clustering.R'. This is where Seurat reorganizes the input data, and in a final step, the genomic information is quantified and clustered. Once 'Clustering.R' has finished, the program creates a file containing six outputs. Three are images of the gene clusters from each zone, and three are tables containing gene information of the contents of each zone.   

### Solution

**Pipeline 3 Overview** 
![COMPgpWorkflow](https://user-images.githubusercontent.com/125702969/227393937-d72af62e-aec8-4467-913a-bcf7bc7c1e8c.png)

The main goal is to apply a new parameter to the pipeline that would highlight the gene of interest, MYBPHL. As seen in yellow and titled 'New parameter following clustering in pipeline 2' from the image above, the steps of implementing the goal would occur in four steps. Following the clustering of genes in pipeline two, the user would then run the new program that would take in the output CSV files in 'seurat_output' and identify cells that are MYBPHL positive. These cells would then be investigated for highly expressed genes. The genes found would be placed in a CSV file, and used for re-clustering. The final output would contain a CSV table for the genes identified in each zone, and images of their mapping in the zones. The importance of tasks for the main goal are listed in order in yellow from the image above. Overall importance of tasks are listed in order in the Goals and Non-Goals section. 

**Pipeline 3 Closer Look** 

![FinalFlow png-1](https://user-images.githubusercontent.com/125702969/235314213-46f5091d-7cea-4565-ae82-29cc9df8db7b.png)

Pipeline three can be separated into two general steps. The first is the pulling of associated cells, and the second involves re-clustering. Once pipeline three is started, the user will be prompted to input a gene of interest. This string is then passed through cellPull.py, which calls the R script pullCellsAny. This program uses a combination of outputs from pipeline two and Seurat commands to create .path folders, and CSV files containing RNA read counts for the genes identified in each cell the four heart regions. 
Following the completion of cell pulling, the second half of pipeline three is started. This involves the re-clustering of the cells associated with the gene of interest. This section of pipeline three begins in the cluteringAnalysis_GOI.py script where an output file called seurat_output_GOI is created and the R script Clustering_MYBPHL is called. This program then utilizes Seurat and the cell pull outputs to create two t-SNE plots of the re-clustered cells. 


## Milestones 
- Completion of extraction of MYBPHL positive cells by April 5th 
- Completion of list of highly expressed genes from positive cells by April 12th 
- Completion of list re-clustering by April 24th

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
