# Goal
Create a new Docker image with Pheatmap and DESeq2 packages and compute Fold-change.

# Time Estimate
**Estimated:** 60 minutes  
**Actual:** 90 minutes 

# Workflow

Created my Dockerfile with inputs to the ```FROM``` command to inherit a base image and ```RUN``` command to install my packages:

```
#inherit base Docker image
FROM risserlin/bcb420-base-image:winter2024

#Install packages in docker image

RUN R -e 'install.packages("pheatmap")'

RUN R -e 'BiocManager::install("DESeq2")'
```
In the same file as my Dockerfile, I ran the ```Build``` command to build my image:
```
docker image build -t ahmedmoselhi/base-image-plus:deseq_pheat .
```
I created my R Notebook and my 5x10 matrix with conditions/ctrls and genes. I computed Foldchange using the DESeq2 package
and a formula for Foldchange.

After uploading my files to my repo, I shut down my container and verified the file was saved locally.  

# Tasks Completed
1. Create new Docker image with required packages and verified it works.
2. Computed Fold chanage 2 different ways on a generated dataset.
3. Logged work in Journal
4. Uploaded [Rnotebook and Dockerfile](https://github.com/bcb420-2024/Ahmed_Moselhi/tree/main/Homework) to repo. 

# Conclusion 
Had some trouble when making my docker image. My Dockerfile was not being detected. 
After some troubleshooting and I found out that I had saved my Dockerfile as the wrong filetype and switching it to plain text
fixed the issue.

# Next Steps
* Review R Basics and complete tasks before the quiz next week.

# License
This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).

