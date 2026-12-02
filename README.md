# DGEA on Lung Adenocarcinoma

This repository performs differential gene analysis (DGEA) on TCGA lung adenocarcinoma primary tumors against normal healthy lung tissue.


## Overview

This analysis seeks to identify the top 3 down-regulated genes and the top 3 up-regulated genes.
The notebook runs two QC checks using the coefficient of variation and sample distributions through PCA. The final report includes a volcano plot including statistically significant down-regulated genes and up-regulated genes.


## Data

Primary Datasource: [UCSC Xena](https://xena.ucsc.edu/), GDC Hub, cohort *GDC TCGA Lung Adenocarcinoma (LUAD)* |
Primary Dataset: "STAR - Counts" (gene expression RNA-seq), n = 589 samples 

## Results
<img width="537" height="392" alt="Screenshot 2026-12-02 at 1 40 45 AM" src="https://github.com/user-attachments/assets/8fe3169e-1908-40be-9eab-d406633b9841" />  
Coefficient of Variation
<img width="536" height="442" alt="Screenshot 2026-12-02 at 1 41 06 AM" src="https://github.com/user-attachments/assets/6d2a59bd-b77c-4088-bcbd-a2ebd1847aba" />  
PCA
<img width="536" height="404" alt="Screenshot 2026-12-02 at 1 41 22 AM" src="https://github.com/user-attachments/assets/18d6197e-dec2-4c03-9749-655eec0c86e2" />  
Volcano Plot




**Top 3 genes by adjusted p-value**
Upregulated: SACK1A, PYCR1, ETV4

- SACK1A intermediary gene in a tumor growth pathway
- PYCR1 last part of an amino acid building pathway that helps build tumors
- ETV4 similar to a switch that turns on that causes a tumor to grow and spread

Downregulated: OTUD1, EPAS1, SPAAR
- OTUD1 acts as a safety net that is supposed to keep excessive growth in check
- EPAS1 has an unclear and complicated role. Functions similar to a switch that turns on other survival genes when oxygen is running low
- SPAARs is another gene that is supposed to act like a brake to prevent excessive cell growth 


Andrew Kao — MS Bioinformatics Student, San José State University
