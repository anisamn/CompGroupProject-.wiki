# Welcome to the scRNA-Seq Variation in Heart Cells Design Document! 

This project was completed by Anisa Nasse, Sid Mehrotra, Saavan Patel and Samantha Rutherford for Dr. Wheeler's COMP 383/483 Computational Biology course. 
The project is meant to add and improve the original 'scRNA-Seq Variation in Mouse Heart Pipeline' created by the Barefield Lab.  

## Overview 
The coordinated contraction of a heartbeat is established by the cardiac conduction system, an organization of muscle cells in the walls of the heart. This is an intricate structure within the body essential for the formation and functioning of the heart. Disturbances to this system can lead to health defects and even death.
The cardiac conduction system is made up of sinoatrial node, His bundle, Purkinje fibers, atrioventricular node, and bundle branch. Each component is made up of unique cardiac cell types, each with their own set of properties. Each component of the cardiac conduction system contains significant intracomponent cell-type heterogeneity, meaning each part of the CCS system contains unique cells with their own properties. 
An analysis of the individual cells within the CCS can aid researchers in developing a better understanding of heart development and functioning. 
The complexity of tissue within this system prevents in depth investigation on the cells within. When studying the molecular signatures of cardiac conduction cell types, a number of challenges arise. These include: 
- -- Low total number of conduction cells in the heart(?) --
- -- Complexity in the 3D anatomy of the ccs -- 
- -- inability to isolate the cells from the surrounding myocardium -- 
- limited number of molecular markers for the cells within the CCS 
To avoid these issues, single-cell RNA sequencing is used to allow for global gene expression analysis at a single cell resolution. scRNA-seq can find expression differences between individual cells in tissues. The original goal of the scRNA-Seq Variation in Mouse Heart Pipeline was to 're-map, cluster, and quantify scRNA-seq data from (GEO paper)'. This will 'identify genes in the CCS with high expression variance within clusters'. 

## Context 
To improve research on intracomponent cell-type heterogeneity of cells within the same tissue type, single-cell RNA sequencing is used to allow for global gene expression analysis at a single cell resolution. To identify the cells present, and map them to clusters, the pipeline scRNA-Seq Variation in Mouse Heart was created. 


## Goals and Non-Goals 
This pipeline will help researchers more easily differentiate cells from the same tissue samples. 
- See if genes of interest are highly expressed in a cluster 
- quantify the within cluster variation 
- Try merging pipeline one and two ourselves 

## Proposed Solution 
The main goals are to merge the two pipelines as suggested by the original scRNA-Seq Variation in Mouse Heart Pipeline GitHub and to see if genes of interest are highly expressed from the output CSVs. 

### Pipeline Breakdown

## Milestones 

### Timeline 

| Week | Anisa | Sid | Saavan | Samantha | 
| --- | --- | --- | --- | --- |
| March 17th | Read papers and install software | Read papers and install software | Read papers and install software | Read papers and install software | 
| March 21st | Write design doc and work on presentation, create a better timeline | Brainstorm design doc and work on presentation, create timeline | Brainstorm design doc and work on presentation, create timeline | Brainstorm design doc and work on presentation, create timeline |
| April 3rd | Implement Dr. Barefield's feedback on output | Implement Dr. Barefield's feedback on output | Implement Dr. Barefield's feedback on output |
| April 10th | Test and debug pipeline | Test and debug pipeline | Test and debug pipeline | 
| April 17th | Test and debug pipeline | Test and debug pipeline | Test and debug pipeline | 
| April 24th | Prepare final presentation | Prepare final presentation | Prepare final presentation |