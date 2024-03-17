# Goal
Document my process and workflow for completing the differential expression and ORA assignment.

# Time estimate
**Estimated:** 6 hours  
**Actual:** 9 hours 

# Introduction
The first step was initializing a new rmarkdown file. I made sure to copy the same settings and style inputs as the previous rmarkdown for assignment 1. I also rearranged and organized my projects folder since it had become quite messy with various figures and files. As part of the assignment introduction, I reintroduced the paper and it's focus. I also included the same figure which I had previously used which describes how the samples are distributed. I then proceeded to recap my work for assignment 1 in case the reader was not familair with what I had done. 

## Loading the data
I went back into my assignment 1 and created 2 RDS files for my final data frame as well as the sample information dataframe, which I would be using to label my data. I then saved these in the same file as my markdown and used them as inputs for assignment 2. 

## Decisions on sample type and timepoints
My dataset had 2 interesting features. The first is that a small number of samples (4) were collected at day 17. This was meant as a way to show the progression of the organoids as they aged. However, I am not interested in assessing this question and I am instead, more interested in looking at the inter protocol variation. The day 17 timepoints also appeared to cluster close to each other in an MDS plot (Supp. Fig1) and were quite underpowered compared to the other data. This gave me further confidence that including them would overcomplicated my subsequent analysis and so I excluded them.

### Supplementary Figure 1
![Age](https://github.com/bcb420-2024/Ahmed_Moselhi/assets/47895966/810bccde-6b1f-465d-972d-fff6f4023bbe)


Some of the samples (4) had been also collected as pooled organoids, while the remainder (27) had been single organoids. However, further analysis indicated this didn't seem to affect their distribution in the data (Supp.Fig2). So the those data points were treated as identical in further analyses. 

### Supplementary Figure 2
![Type](https://github.com/bcb420-2024/Ahmed_Moselhi/assets/47895966/cf6d93b7-d178-42ad-9ee8-87d93bb43919)

## Design Matrix
Making the design matrix was quite a straightforward process. However, I ran into an issue, whereby the dual protocol in my data was referenced. Therefore, it was being assessed as the control which all my data would be compared to. After doing some troubleshooting, I discovered that by converting my protocol labels in my sample info table to factors and then storing them as levels, I could change my reference. I was able to successfully make the hESC control condition my reference.

# Variance and Dispersion 
The variance and dispersion analyses were fairly straightforward using MDS and BCV plots. Unfortunately, I ran into an issue whereby my rmarkdown would sporadically fail at rendering my BCV plot and disrupt the compilation. 

```Error in plot.new() : 
  could not open file '/home/rstudio/.local/share/rstudio/notebooks/8D7939E4-A2_AhmedMoselhi/1/0FE533E8a1d1046c/chk34mq65tx9b_t/_rs_chunk_plot_001.png'
```

As such, I made a decision to exclude from my final submission and chose to output the BCV and dispersion values. The BCV plot can be seen here (Supp. Fig3) 

### Supplementary Figure 3
![BCV](https://github.com/bcb420-2024/Ahmed_Moselhi/assets/47895966/f9581aca-a6d7-4797-ada8-23cf9be3a96e)

# Differential Expression Analysis
## GLM comparison direction
The main decision during this analysis was what to use as my main comparison axis. I knew that I wanted to assess inter-protocol differences, and that the existence of the control was just a formality. Getting differentially expressed genes (DEGs) which showed a shift from a stem cell to a neural organoid was not particularly insightful. However, I also recognized that doing a pairwise comparison with my GLM would both be tedious and **not yield global insights**. I would be able to tell the DEGs between, lets say, the WNT and Dual protocols, but wouldn't be able to put that in context of the other protocols. Instead I relied on a trick which I learnt from my work analyzing gene essentiality.

This involves comparing all your conditions to baseline to extract the differential expression compared to the control hESCs. Most of those top genes would likely be the same (neurogenesis etc) for all the protocols (and they were). However, by running a subsequent step where I overlapped the DEGs identified the "core" organoid genes, I could extract unique DEGs for every condition. This would be the main axis by which I could asses inter-protocol differences.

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


  



