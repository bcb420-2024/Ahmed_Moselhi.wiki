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

``` Rank <- sign(working_df$logFC) * -log10(working_df$PValue)```

However, because I had 4 protocols, it would be tedious to repeat lines of code over and over again. So instead, I create a for loop which would create all the ranked files for me, starting with a list of my inputs.


```
for (i in names(protocols)) {
  ## Extract the current data frame
  working_df <- protocols[[i]]
  
  ## Perform the operation
  rank_df <- data.frame(Name = rownames(working_df), 
                        Rank = sign(working_df$logFC) * -log10(working_df$PValue))
  
  ## Ordering the calculated ranks
  rank_df <- rank_df[order(rank_df$Rank),]
  ## Make my ranks into a named vector so I can use it with fgsea
  rank_stats <- rank_df$Rank
  names(rank_stats) <- rank_df$Name
  
  ## Outputting individual rank and stats object for every protocol
  assign(paste0(i, "_stats"), rank_stats)
  assign(paste0(i, "_rank"), rank_df)
  
  rm(working_df, rank_df, rank_stats, i)

}
```

# Non-thresholded GSEA analysis
## Run GSEA
I initially hoped to use the GSEA Gui. However, my GSEA 4.3.3 download would crash immediately as it was launching. With no identifiable error, I was a bit lost at what to do. I stumbled, into [this post](https://groups.google.com/g/gsea-help/c/zz0ueYHxIKk) and it seems like there is an ongoing issue with updated Macs. Since there was no information on how to resolve it, I proceeded to evaluate my alternatives, fgsea, or command line GSEA.

Given that I was more familiar with R packages, I proceeded with fgsea. In doing so, I had to make sure that the gene names in my ranked file were not columns but rather attached as names to the scores. I analyzed each protocol separately for gene sets between 15 and 200 terms for 2000 permutations as recommended. I then separated positive and negative Net enrichment scores (NES) for FDR < 0.05. 

### fgsea output format
Unfortunately, fgsea does not output identical formats to command line GSEA. I had to use a function provided by professor Isserlin to make sure that my table was in the same format. The function:

```
format_fgsea_results<- function(current_fgsea_results, current_ranks ){
    #calculate the rank at max
    #fgsea returns the leading edge.  Just need to extract the highest rank from 
    ## set to get the rank at max
     calculated_rank_at_max <- apply(current_fgsea_results,1,FUN=function(x){
       max(which(names(current_ranks) %in% unlist(x[8])))})
     #The last column is a comma separated list of genes that are found in the leading edge
    gsea_results <- cbind(current_fgsea_results$pathway,
                                     current_fgsea_results$pathway,
                                     "Details",
                                     current_fgsea_results$size,
                                     current_fgsea_results$ES,
                                     current_fgsea_results$NES,
                                     current_fgsea_results$pval,
                                     current_fgsea_results$padj,
                                     0,
                                     calculated_rank_at_max,
                                     apply(current_fgsea_results,1,
                                           FUN=function(x){paste(unlist(x[8]),collapse=",")}))
    colnames(gsea_results) <-
      c("NAME","description","GSdetails","SIZE","ES","NES","pval","padj","FWER","Rank at Max","leading edge genes")
   return(gsea_results)
      
}
```

## Assess GSEA results
I had to decide on the best way to view my GSEA results. Now given that I had 4 protocols, I believe it made more sense to show data in a tabular format, so I proceeded to make summary tables for my statistics and my GSEA results for every protocol.

However, like assignment 2, I thought it would be interesting to isolate pathways which were unique to every protocol so that I could assess protocol to protocol differences. I used R set operations and common operators to make that exclusion. Example below:

``` 
unique_dual_names_pos = setdiff(dual_gsea_pos$NAME,
                      union(triple_gsea_pos$NAME,
                            union(IF_gsea_pos$NAME,
                                  all_gsea_pos$NAME)))
unique_dual_pos <- dual_gsea_pos[dual_gsea_pos$NAME %in% unique_dual_names_pos, ] 
```

## Compare to thresholded GO

I loaded in my thresholded GO results and made a comparison between the top 15 unique terms for every protocol in thresholded and non-thresholded analysis. Unfortunately, there seemed to be little obvious overlap between the results. In fact, the non-thresholded analysis seemed to give me a lot of genes which I did not expect to see. This is because they were either tied to intracellular processes or linked to a completely different tissue than the brain. Responses to the prompts are in the R notebook.

# Cytoscape Visualization
## Automation attempt
This was one of the longest steps, I had a lot of trouble getting Cytoscape to work remotely first. Once it did, I experience several problems with staying connected. The CyrestAPI would occasionally crash meaning I had to restart Cytoscape completely. Once I got past those issues, I began automating the package loading. Unfortunately, since I eventually bailed on the automation, this code got removed. You can see it here:

``` 
base <- "http://host.docker.internal:1234/v1"
cytoscapePing(base.url = base)
cytoscapeVersionInfo(base)

to_install <- c("clustermaker2","enrichmentmap","autoannotate","wordcloud", "stringapp","aMatReader")

# Function to check if an app is already installed
is_app_installed <- function(app_name) {
  # Getting list of installed apps in lowercase
  installed_apps <- tolower(getInstalledApps(base))
  # Stripping all other characters from the list names
  installed_app_names <- gsub("name: ([^,]+).*", "\\1", installed_apps)
  # Checking if app is in the installed list
  app_name %in% installed_app_names
}

# Looping through the list of apps and installing if they arent installed
for (app in to_install) {
  # If list isn't installed
  if (!is_app_installed(app)) {
    # Install it
    installApp(app, base)
    cat(app, "installed successfully.\n")
    # Otherwise tell me
  } else {
    cat(app, "is already installed.\n")
  }
}
```

## Cytoscape GUI
Because the automation was throwing a lot of errors. I decided I would try to implement things through the gui first to get a sense of what I was doing wrong. I downloaded all my files, then using the tutorial mesenchymal vs immunoreactive files, I switched in my files slowly one by one to try and isolate out the files at fault. The gmt file was good and posed no issues.

### Positive and negative files
Because I wasn't initially aware of the difference between GSEA format and fgsea format, and my need to reformat. I ran into a lot of issues, with both my positive and negative files. My best guess is that Cytoscape was expecting fields which it didn't see and threw me an error.

## Rank file
I also struggled quite a bit making sure I could download all my files in the correct format. I was getting a lot of errors saying there was no match between my ranks and gene sets. I tried ```write.table```,```write.csv``` and even ```save```, to no avail. Until I eventually checked my file in text editor and realized there was an automatic quotation added around every gene ID. So I used the ``` quote = FALSE``` parameter on ```write.table```. This resolved the issues and the GUI started working.

## EnrichmentMap
With my initial data upload working, I could start playing around in enrichment map. The question here was whether to use my unique analysis or non-unique exclusion analysis for every protocol. A Quick Look at the non-unique analysis made me realize it was quite taxing on my computer (which was already running Cytoscape and docker) and it was incredibly busy. 

Here is an example of the busy enrichment map 
<img width="825" alt="Screenshot 2024-04-07 at 12 30 14 AM" src="https://github.com/bcb420-2024/Ahmed_Moselhi/assets/47895966/a66afa86-81ae-4366-ae3b-28baf63897a3">

Other options I tried included a group analysis where all protocols were merged on the same map. This allows me to use different colours to separate them. However, it was a tradeoff between the colours for the samples and the up regulation and down regulation colours.

<img width="805" alt="Screenshot 2024-04-07 at 12 36 52 AM" src="https://github.com/bcb420-2024/Ahmed_Moselhi/assets/47895966/86333c60-7009-4d3f-a1de-732519a48f85">

I settled on using the unique maps for every protocol since they gave well sized and reasonably presentable maps. Given the focus of the paper is on the triple inhibition protocol. I chose to only focus on it alongside the other new dual inhibition protocol.

# Post Analysis
For my post analysis I was really interested in using the transcription factor (TF) signature set to find links to my triple inhibition and dual inhibition maps. The goal was to see if there was potential any differentiating TFs which maybe drove one protocol or the other. I did a large scale screen of those TFs and although there was many hits across both protocols. Few were strong and there was no discernible pattern across them. Therefore, I chose to focus on a select few which I saw have had links to neurodevelopment and neurodevelopmental disorders.
