# Oysters-Data Dataset Description
This repository stores core data for genetic research in oyster populations, including genotypes, pedigree, and phenotypic information for **3,653 Pacific oyster (*Crassostrea gigas*) individuals**. The data was obtained from a publicly shared research dataset whose original public link is no longer available, and is preserved here as a local backup.

## Dataset Overview
The raw sequencing data originally contained **2,068,330 SNP loci**. After strict quality control and filtering using **PLINK v1.90**, a final set of **144,570 high-quality SNP loci** was retained, excluding loci with excessive missing data, low minor allele frequency, and deviation from Hardy–Weinberg equilibrium. The data formats are compatible with standard genomic analysis pipelines and can be directly used for GWAS, genomic selection, population genetic structure analysis, and related research.

## File Details
### 1. Oysters_Genotypes.vcf
The core genotypic data file in VCF v4.2 format, containing genotype calls for 3,653 oyster individuals at 144,570 SNP loci, supporting subsequent genetic analyses.

### 2. Oysters_Pedigree.txt
Pedigree information file documenting parent–offspring relationships among individuals, formatted as *Individual ID Sire ID Dam ID*. It can be used for relatedness analysis and breeding value estimation.

### 3. Oysters_Phenotypes.txt
Phenotypic data file including growth-related traits of oysters, such as whole weight, shell weight, tissue weight, shell length, width, and area, supporting genotype–phenotype association studies.

## Data Source & Usage Notes
Data were originally obtained from the figshare public dataset:
https://figshare.com/articles/dataset/Oysters_Phenotypes/28732385
The link is currently inactive.

This dataset is strictly for **academic research purposes only** and may not be used for commercial applications. Users may refer to the filtered, high-quality data provided in this repository for analyses.
