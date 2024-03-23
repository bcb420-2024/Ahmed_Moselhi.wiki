# Goal
Getting familiar with g:Profiler using the [list of genes provided on Github](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt)


# Time Estimate
**Estimated:** 45 minutes       
**Actual:** 60 minutes

# Workflow

1. I coped the list of genes off the github file and pasted it into g:Profiler using the parameters provided in the instructions.
2. For the ambiguous genes, those with the most GO annotations were selected
3. I then followed the question instructions to complete my analysis.

## Result Overview
<img width="1146" alt="Screenshot 2024-03-23 at 4 21 06 AM" src="https://github.com/bcb420-2024/Ahmed_Moselhi/assets/47895966/72e80e36-e1e9-4d43-8c50-65d576469121">

# Questions
## 1. What is the top term returned in each data source?
**GO Biological Process:** immune system process     
**Reactome:** Immune system   
**WikiPathways:** TYROBP causal network in microglia   

## 2. How many genes are in each of the above genesets returned? 
**GO Biological Process - immune system process:** 2776   
**Reactome - Immune system:** 2052   
**WikiPathways - Allograft rejection:** 88  

## 3. How many genes from our query are found in the above genesets?
**GO Biological Process - immune system process:** 290   
**Reactome - Immune system:** 222   
**WikiPathways - Allograft rejection:** 32  

## 4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

The results changed for go biological process and reactome, the new top terms are:    
**GO Biological Process:** antigen processing and presentation      
**Reactome:** Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell     

The gene set sizes are:    
**antigen processing and presentation:** 115  
**Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell:** 181   

And the overlaps with our query gene set are:    
**antigen processing and presentation:** 44   
**Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell:** 47   
   

## 5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?
There are 4 ovarian cancer subtypes according to [recent studies](https://www.frontiersin.org/articles/10.3389/fcell.2020.00647/full).
These are: Immunoreactive, Mesenchymal, Proliferative and Differentiated
Based on the return terms, this likely list represents expression form the ***immunoreactive*** subtype. This is because the annotations returned are highly linked with immune activation and immunoregulation and the subtype is characterized by the [upregulation of immune activation genes.](https://pubmed.ncbi.nlm.nih.gov/35138498/)

## Bonus. The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?

TFEC is only found in GO BP, the top 10 processes it is associated with in our query are:
1. response to stimulus
2. response to stress
3. cellular response to stimulus
4. positive regulation of biological process
5. positive regulation of cellular process
6. positive regulation of cellular biosynthetic process
7. positive regulation of biosynthetic process
8. positive regulation of macromolecule biosynthetic process
9. positive regulation of cellular metabolic process
10. positive regulation of metabolic process