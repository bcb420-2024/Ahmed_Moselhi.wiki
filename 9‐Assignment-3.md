# Goal
Document my process and workflow for completing the differential expression and ORA assignment.

# Time estimate
**Estimated:** 5 hours  
**Actual:** 12 hours 

# Introduction
The first step was initializing a new rmarkdown file. I made sure to copy the same settings and style inputs as the previous rmarkdown for assignments 1 and. As part of the assignment introduction, I reintroduced the paper and it's focus. I then proceeded to recap my work for assignment 1 and 2.

## Loading the data
I went back into my assignment 2 and created 4 RDS files for my differential expression analysis of the 4 protocols vs iPSCs. These were Inhibitor Free (IF), WNT inhibition, Dual inhibition and Triple inhibition. I also made RDS files for my unregulated and down regulated summaries from my thresholded analysis. This would be used for the eventual comparison between the thresholded and non-thresholded analysis.

## Ranking 
To rank my differential expression files, I used the equation provided in the tutorial as follows:

``` test```

However, because I had 4 protocols, it would be tedious to repeat lines of code over and over again. So instead, I create a for loop which would create all the ranked files for me, starting with a list of my inputs.


```test```

# Non-thresholded GSEA analysis
## Run GSEA
I initially hoped to use the GSEA Gui. However, my GSEA 4.3.3 download would crash immediately as it was launching. With no identifiable error, I was a bit lost at what to do. I stumbled, into [this post](https://groups.google.com/g/gsea-help/c/zz0ueYHxIKk) and it seems like there is an ongoing issue with updated Macs. Since there was no information on how to resolve it, I proceeded to evaluate my alternatives, fgsea, or command line GSEA.

Given that I was more familiar with R packages, I proceeded with fgsea. In doing so, I had to make sure that the gene names in my ranked file were not columns but rather attached as names to the scores. I analyzed each protocol separately for gene sets between 15 and 200 terms for 2000 permutations as recommended. I then separated positive and negative Net enrichment scores (NES) for FDR < 0.05. 

### fgsea output format
Unfortunately, fgsea does not output identical formats to command line GSEA. I had to use a function provided by professor Isserlin to make sure that my table was in the same format. The function:

```test```

## Assess GSEA results
I had to decide on the best way to view my GSEA results. Now given that I had 4 protocols, I believe it made more sense to show data in a tabular format, so I proceeded to make summary tables for my statistics and my GSEA results for every protocol.

However, like assignment 2, I thought it would be interesting to isolate pathways which were unique to every protocol so that I could assess protocol to protocol differences. I used R set operations and common operators to make that exclusion. Example below:

``` test ```

## Compare to thresholded GO

I loaded in my thresholded GO results and made a comparison between the top 15 unique terms for every protocol in thresholded and non-thresholded analysis. Unfortunately, there seemed to be little obvious overlap between the results. In fact, the non-thresholded analysis seemed to give me a lot of genes which I did not expect to see. This is because they were either tied to intracellular processes or linked to a completely different tissue than the brain. Responses to the prompts are in the R notebook.

# Cytoscape Visualization
## Automation attempt
This was one of the longest steps, I had a lot of trouble getting Cytoscape to work remotely first. Once it did, I experience several problems with staying connected. The CyrestAPI would occasionally crash meaning I had to restart Cytoscape completely. Once I got past those issues, I began automating the package loading. Unfortunately, since I eventually bailed on the automation, this code got removed. You can see it here:

``` test ```

## Cytoscape GUI
Because the automation was throwing a lot of errors. I decided I would try to implement things through the gui first to get a sense of what I was doing wrong. I downloaded all my files, then using the tutorial mesenchymal vs immunoreactive files, I switched in my files slowly one by one to try and isolate out the files at fault. The gmt file was good and posed no issues.

### Positive and negative files
Because I wasn't initially aware of the difference between GSEA format and fgsea format, and my need to reformat. I ran into a lot of issues, with both my positive and negative files. My best guess is that Cytoscape was expecting fields which it didn't see and threw me an error.

## Rank file
I also struggled quite a bit making sure I could download all my files in the correct format. I was getting a lot of errors saying there was no match between my ranks and gene sets. I tried ```write.table```,```write.csv``` and even ```save```, to no avail. Until I eventually checked my file in text editor and realized there was an automatic quotation added around every gene ID. So I used the ``` test``` parameter on ```write.table```. This resolved the issues and the GUI started working.

## EnrichmentMap
With my initial data upload working, I could start playing around in enrichment map. The question here was whether to use my unique analysis or non-unique exclusion analysis for every protocol. A Quick Look at the non-unique analysis made me realize it was quite taxing on my computer (which was already running Cytoscape and docker) and it was incredibly busy. 

Here is an example of the busy enrichment map 
<img width="825" alt="Screenshot 2024-04-07 at 12 30 14 AM" src="https://github.com/bcb420-2024/Ahmed_Moselhi/assets/47895966/a66afa86-81ae-4366-ae3b-28baf63897a3">


## Statistics
I used BH correction throughout the assignment and relied on a stringent cutoff for my DEGs of FDR <0.01. This is because there is a huge set of DEGs between hESCs and organoids and I was getting almost 10,000 DEGs in some cases.

## Repetitive Volcano plots
Because of my 4 protocols in comparison to the control. I had to repeat a lot of code to regenerate plots and outputs. As such, I put a lot of effort into writing up functions that could produce figures for me quickly. For example

```
create_volcano_plot <- function(data,title) {
  data$direction <- with(data, ifelse(logFC > 1 & FDR < 0.01, "Upregulated",
                                      ifelse(logFC < -1 & FDR < 0.01, "Downregulated", "None")))
  top_genes <- data %>%
    arrange(FDR, abs(logFC)) %>%
    slice_head(n= 5, by = direction)
  
  ggplot(data, aes(x = logFC, y = -log10(FDR), color = direction)) +  
    geom_point(alpha = 0.5) + 
    theme_linedraw()+
    labs(title = paste(title, "DEGs"), x = "Log Fold Change", y = "-log10(FDR)") +
    scale_color_manual(values = c("Upregulated" = "darkred", "Downregulated" = "darkblue", "None" = "darkgrey"))+
    theme(legend.title = element_blank())+
    geom_vline(xintercept = c(-1,1), linetype = "longdash", color = "black", linewidth = .4) +
    geom_hline(yintercept = -log10(0.01), linetype = "longdash", color = "black", linewidth = .4)+
    geom_text_repel(data = top_genes, aes(label = rownames(top_genes)), size = 3, nudge_y = 5) 

}

```

## Gene sets 
As discussed, after doing the DEG for all protocols compared to the control, I needed to compare inter-protocol DEGs. I had thousands of DEGs even after stringent FDR and logFC cutoffs. So I initially combined them using the ```union()``` function, to get a master list of the top combined DEGs. This list essentially could be viewed as an average hESC vs multi-protocol neural organoid gene set. Then I used the ```setdiff()``` function to get unique DEGs for all the protocols. This left me with a few hundred significant DEGs.

## Venn Diagram
I found that a venn diagram was a really nice way to represent this, so I used it as a visual. Here, I ran into some trouble with suppressing the logging output of the venn diagram package. This left quite an ugly logging output, however, I think the venn diagram is quite a usual visual so I kept it. In the future I will switch to an alternate venn diagarm function.

## Heatmaps
Making the heatmops was straightforward. I chose to make two, one with my top combined list of DEGs and another with a combined list of the unique DEGs. This would help better highlight the differences in the expression between the protocols and slightly improved clustering.

# Threshold over-representation analysis

## Thresholding
I used the same logFC cut offs I used to obtain my top genes for the thresholding. However, I changed the FDR cut off to FDR < 0.05 since I know that gene ontology searches can require quite a few genes to get good statistical significance. I then made two sets of lists, combined all upregulated and all downregulated lists, as well as protocol specific upregulated and downregulated lists. After confirming that running gProfiler alone vs together did not affect results I proceeded.

## Gene ontology for all organoids
The results here were self explanatory. There was a significnat upregulation of pathways related to neural organoid formation, neurogenesis, synaptic formation etc. This made sense since we were comparing a differentiation process.

## Gene ontology between protocols
To assess inter-protocol differences, I applied the same strategies used in the DE analysis. I used only the unique set of genes to run the gProfiler query for each protocol. Unfortunately, because it had the most unique DEGs, the dual protocol tended to dominate the output and had all the neurogenesis related pathways. So I shifted strategies slightly.

I instead, ran the gProfiler query for each individuals protocols own top gene hit list. This gave me protocol specific pathways. I then used the same ```setdiff()``` approach to identify pathways unique to each protocol. Here I was able to discern some pretty interesting insights.

# Interpretation
I think the results of the preliminary ORA were quite interesting. It seems like the protocols segment into either guided (triple and dual) vs highly unguided (WNT and IF). This emerges in both the heatmap variability as well as the gprofiler results. The highly guided protocols are enriched for neural specification pathways, with the triple-i seemingly denoting a more differentiated/developmentally advanced stage of neural organoids. This corresponds to the hypothesis that the triple-i protocol is more effective as cortical specification, which the paper claims. The dual SMAD-i appeared to maintain a more neural precursor/stem like state, which was shown in literature through the selection of notch-high organoids. The unguided protocols had much more varying set of pathways related to general development as opposed to strictly neurodevelopment. 


  



