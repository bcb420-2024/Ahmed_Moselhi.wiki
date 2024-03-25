# Goal
To practice running GSEA analysis using Preranked genes and Bader lab gene set

# Time Estimate
**Estimated:** 60 minutes       
**Actual:** 100 minutes

# Workflow
1. I downloaded the new bader lab geneset and the ranked gene score file.

2. I initially planned on using the GSEA which I had previously downloaded. However, I had updated my mac since and could not get it to open.  Redownloading it also didn't work and it seems that there is and issue with GSEA 4.3.3 on mac since [February 2024](https://groups.google.com/g/gsea-help/c/zz0ueYHxIKk).

3. I downloaded the command line version of GSEA and moved it to my BCB420 directory and crafted a command based on the [command line GSEA user guide](https://www.gsea-msigdb.org/gsea/doc/GSEAUserGuideFrame.html) and the parameters outlined in the [GSEA tutorial.](https://risserlin.github.io/CBW_pathways_workshop_R_notebooks/run-gsea-from-within-r.html)

4. I ran the GSEA analysis using the following command
```
./gsea-cli.sh GSEAPreranked 
-gmx Human_GOBP_AllPathways_noPFOCR_no_GO_iea_March_01_2024_symbol.gmt 
-collapse No_Collapse 
-nperm 1000 
-rnk MesenchymalvsImmunoreactive_edger_ranks.rnk 
-scoring_scheme weighted 
-rpt_label my_analysis_Mesenchymal_vs_Immunoreactive 
-plot_top_x 20 
-rnd_seed 12345 
-set_max 200 
-set_min 15 
-zip_report false 
-out output_file
```

# Questions

## 1. Explain the reasons for using each of the above parameters.
We used a 15 term min limit and 200 term max limit to reduce the rates of false negatives and false positives respectively. ```set_max 200``` also ensure that we are not picking up large and incredibly broad biological processes and gene sets. This helps us narrow down specifically defined processes, while reducing run time.```set_min 15``` ensures we are not picking up narro biological processes which may not be comprehensively annotated or descriptive.

## 2. What is the top gene set returned for the Mesenchymal sub type? 
HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION

### a. What is its pvalue, ES, NES and FDR associated with it.
**P-value:** 0.0      
**ES:** 0.86670643   
**NES:** 2.3973465   
**FDR:** 0.0   

### b. How many genes in its leading edge?
**Genes:** 144

### c. What is the top gene associated with this geneset.

**Top Gene:** [COL16A1](https://ensembl.org/Search/Results?q=COL16A1)

## 3. What is the top gene set returned for the Immunoreactive subtype? 
HALLMARK_INTERFERON_ALPHA_RESPONSE

### a. What is its pvalue, ES, NES and FDR associated with it.
**P-value:** 0.0   
**ES:** -0.86890405   
**NES:** -2.9345577   
**FDR:** 0.0   

### b. How many genes in its leading edge?
**Genes:** 79

### c. What is the top gene associated with this geneset.

**Top Gene:** [PROCR](https://ensembl.org/Search/Results?q=PROCR)




