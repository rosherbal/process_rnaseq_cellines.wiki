# Exploration of CMP (release 19-04-15_1133)

The RNAseq dataset is released by [Cell Model Passports](https://cellmodelpassports.sanger.ac.uk/downloads) 
in a table of 4 columns: gene, raw_counts, rfpk and dataset. The samples come from two different sources: 
Sanger Institute and Broad CCLE institute. They represent a total of 1081 unique samples (Figure 1).
The two sources are not only different in the number of samples,
but they also differ in the number of genes they retrieve and the depth of sequencing (Figure 1 and 2).

<p align="center">
  <img align="left" src="pics/venn_samples_BS.png" width="320" height="250"/>
  <img align="right" src="pics/venn_genes_BS.png" width="320" height="250"/>
</p>
<sub>Figure 1. Distribution of samples and genes based on the institution.</sub>

<p align="center">
  <img src="pics/rnaseq_2019-06-26_sequncing_depth.png"/>
</p>
<sub>Figure 2. Depth of sequencing based on the institution.</sub>

Due to this discrepancies, the samples are processed in parallel but separated based on the institution they come from.
They are merge once the normalization step has been done.

During the step of removing non-expressed genes with average CPM <= 0, 
the number of genes are reduced for both sets:
- Sanger: 35004 -> 16492
- Broad: 37260 -> 16634

This number is further reduced once the datasets are merge (after normalization),
keeping only the common genes (15991). 
It is worth to mention that, if the merge is done before removing the non-expressed genes,
the shared genes between both datasets are 34985. Once the removing step 
(genes with average CPM <=0) is done, this set keeps 16523 genes (432 more genes).

The difference of these numbers (15991 in the separated processing, and 16523 in the joined one)
may have come for the compensation between samples. 
Sanger samples are less, but the depth of sequencing is big, while Broad presents the reversed scenario.
In this context, genes with lower expression might be better captured by Sanger, and compensates the Broad samples.

Before the batch correction using ComBat, an exploratory PCA is performed to check the data structure (Figure 3 left).
The first 2 principal components only explain a total of 23.33% of the data variability. 
Interestingly, there are two visible groups that are not based on the institution where the samples where sequencing.
In fact, that separation does not match with any biological variable that is given in the mata-information of the samples.

<p align="center">
  <img align="left" src="pics/rnaseq_2019-06-26_PCA.png"  width="320" height="250"/><img align="right" src="pics/rnaseq_2019-06-26_PCAcomBat.png" width="320" height="250"/>

</p>
<sub>Figure 3. First 2 principal components PCA before (left) and (after) batch correction using ComBat.</sub>


The batch correction is performed using tissue and duplicates as covariant.
After this step, another PCA is performed. The groups are maintained, 
but the components explains a tiny bit more (23.62%) of the variance (Figure 3 right). 

# Comparison to previous dataset ()

In order to assess the similarities between the new CMP release and 
the previous dataset, a series of comparison have been performed.

In the CMP dataset, the samples that come from GENENTECH have been removed,
and new ones from the Broad (CCLE) Institute have been added (Figure 4).
Although most of the genes are shared, the CMP dataset retains more genes (15991 against 15388).

<p align="center">
  <img align="left" src="pics/samples_voomComBat.png" width="320" height="350"/>
  <img align="right" src="pics/genes_voomComBat.png" width="320" height="350"/>
</p>
<sub>Figure 4. Shared number of samples and genes between CMP and GDSC+CCLE+GENENTECH.</sub>

The GDSC+CCLE+GENENTECH dataset keeps the same data structure as the CMP one,
based on first 2 principal components (figure 5).
Besides, in order to confirm that the gene expression values are the same between the two datasets 
(among the shared genes and samples), all gene expressions are sum by gene,
and it's density is shown in figure 6.

<p align="center">
  <img src="pics/voom_PCA.png"/>
</p>
<sub>Figure 5. First 2 principal components PCA before batch correction using ComBat.</sub>


<p align="center">
  <img src="pics/density_expression_voomComBat.png"/>
</p>
<sub>Figure 6. Density of sums of Expression per gene in each of the First 2 principal components PCA  batch correction using ComBat.</sub>



