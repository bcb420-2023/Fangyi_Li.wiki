# Objectives 
- [x] Differential Gene Expression
- [x] Thresholded Over-representation Analysis
- [x] Submit HTML on Quercus
- [x] Finish assignment and journal by **2023-03-14 20:00 (extends to 2023-03-16 20:00)**

| Duration |  |
| - | - |
| Time Estimated (hr) | 20 |
| Time Taken (hr) | 15.5 |
| Date Started | 2023-02-27 |
| Date Completed | 2023-03-16 |

# 1. Preparation
I didn't save the normalized data from A1, so I added the normalization steps in A2. Some extra packages are needed for A2: `ComplexHeatmap`, `circlize`, `gprofiler2`. Exact same process as A1.

# 2. Differential Gene Expression

## 2.1 Heatmaps 

```{r initial heatmap, message=FALSE, warning=FALSE}
# Create a numerical heatmap matrix
heatmap_matrix <- normalized_tcell_exp[, 3:ncol(normalized_tcell_exp)]
rownames(heatmap_matrix) <- normalized_tcell_exp$ensembl_gene_id
colnames(heatmap_matrix) <- colnames(normalized_tcell_exp[, 3:ncol(normalized_tcell_exp)])

# Scale
heatmap_matrix <- t(scale(t(heatmap_matrix)))

# Decide the colour by range
heatmap_col = circlize::colorRamp2(c(min(heatmap_matrix), 0, 
                                     max(heatmap_matrix)), c("blue", "white", "red"))  

# Create the heatmap
current_heatmap <- ComplexHeatmap::Heatmap(as.matrix(heatmap_matrix), 
                                           show_row_dend = TRUE,
                                           show_column_dend = TRUE,  
                                           col=heatmap_col,
                                           show_column_names = TRUE,
                                           show_row_names = FALSE,
                                           show_heatmap_legend = TRUE)
```
<img src="https://user-images.githubusercontent.com/90292683/225749613-fe55281f-e258-4a8e-b5a9-9681ce822e79.png" width="50%" height="60%">

* Original heatmap not exhibiting clear gene expression variations 
* differential gene expression analysis is necessary.

<img src="https://user-images.githubusercontent.com/90292683/225749469-8f0e09a5-a74e-4f74-b183-81ebf49424c4.png" width="50%" height="60%">

* Annotated version is much better.
* Clearer differences and clusters.

## 2.2 MDS Plots
```
# Plot MDS by tissue type
limma::plotMDS(normalized_tcell_exp[, 3:36], 
               labels = samples$tissue_type, 
               col = c("darkgreen", "red")[factor(samples$tissue_type)],
               main = "Figure 5. MDS Plot by Tissue Type")
```
<img src="https://user-images.githubusercontent.com/90292683/225749856-fc6cb1b0-3665-422b-9dfe-3d9b644e06a1.png" width="50%" height="60%">

```
# Plot MDS by patient
limma::plotMDS(normalized_tcell_exp[, 3:36], 
               labels = samples$patient, 
               col = unlist(rainbow(10))[factor(samples$patient)],
               main = "Figure 6. MDS Plot by Patient")
```
<img src="https://user-images.githubusercontent.com/90292683/225749874-27c4af8c-c2d2-4fb5-ad7d-c2e81f8720c0.png" width="50%" height="60%">

* By tissue only, cluster better!

## 2.3 Compare Methods & MA Plot

* Tissue-only better than tissue+patient
* QLF (edgeR) better than Limma
<img src="https://user-images.githubusercontent.com/90292683/225752042-75ffe3fa-f809-4518-a273-6765c22f4fd3.png" width="50%" height="60%">

* Good separation of up- and down-regulated genes
* Goes into threshold over-representation analysis

# 3. Thresholded Over-representation Analysis

## 3.1 G:Profiler
* Use `gprofiler2` package to analyze
* Separate genes into: the whole list, up-regulated only, down-regulated only
* Ex: up-regulated Manhattan plot
<img src="https://user-images.githubusercontent.com/90292683/225752883-b48950c8-8855-4b6a-802d-dee37199b880.png" width="50%" height="60%">

* Check HTML for more moving figures
* Only up-regulated set passed the threshold (p-value < 0.05)
* Keywords: Cytokine Signaling in Immune system, Type II interferon signalling

# 4. Discussion Questions

Links can only be used in the HTML file.

## 4.1 Differential Gene Expression Questions

**Q1. Calculate p-values for each of the genes in your expression set. How many genes were significantly differentially expressed? What thresholds did you use and why?**

P-values of genes in my expression set are calculated in [2.3 Limma](http://localhost:8787/files/projects/Fangyi_Li/A2/A2_FangyiLi.html#limma) and [2.4 edgeR (Quasi Liklihood Model)](http://localhost:8787/files/projects/Fangyi_Li/A2/A2_FangyiLi.html#edger-quasi-liklihood-model) under different models.

* 2043 genes were significantly differentially expressed under the tissue-only model analyzed by limma
* 1712 genes were significantly differentially expressed under the tissue+patient model analyzed by limma
* 2421 genes were significantly differentially expressed under the tissue-only model analyzed by edgeR

P-value < 0.05 is used as a threshold for statistical significance in Fisher’s exact test. Using a p-value < 0.05 is a common practice in many fields for several decades, and it is a widely accepted convention nowadays. Also, setting a threshold of 0.05 implies that we are interested in detecting relatively large effects, rather than small or trivial effects.

**Q2. Multiple hypothesis testing - correct your p-values using a multiple hypothesis correction method. Which method did you use? And Why? How many genes passed correction?**

I used the Empirical Bayes model (eBayes) in limma and Quasi Likelihood (QLF) model (glmQLFit) in edgeR for multiple hypothesis testing and correction. I found the number of genes with false discovery rate (FDR) < 0.05 in each model. FDR of genes in my expression set are calculated in [2.3 Limma](http://localhost:8787/files/projects/Fangyi_Li/A2/A2_FangyiLi.html#limma) and [2.4 edgeR (Quasi Liklihood Model)](http://localhost:8787/files/projects/Fangyi_Li/A2/A2_FangyiLi.html#edger-quasi-liklihood-model) under different model.

* 0 genes passed correction under the tissue-only model analyzed by limma
* 1 passed correction under the tissue+patient model analyzed by limma
* 300 passed correction under the tissue-only model analyzed by edgeR

**Q3. Show the amount of differentially expressed genes using an MA Plot or a Volcano plot. Highlight genes of interest.**

The amount of differentially expressed genes was shown by Figure 14. MA Plot in [2.6 MA Plot](http://localhost:8787/files/projects/Fangyi_Li/A2/A2_FangyiLi.html#ma-plot). Up-regulated genes are highlighted in red, and down-regulated genes are highlighted in blue.

**Q4. Visualize your top hits using a heatmap. Do you conditions cluster together? Explain why or why not.**

By comparing the Figure 4. Initial Heatmap in [2.1 Heatmap](http://localhost:8787/files/projects/Fangyi_Li/A2/A2_FangyiLi.html#heatmap) and Figure 15. Annotated Heatmap in [2.7 Annotated Heatmap](http://localhost:8787/files/projects/Fangyi_Li/A2/A2_FangyiLi.html#annotated-heatmap), the conditions cluster together better. There are two conditions: NBP and tumor in the data set. Some discoveries:

* Some red clusters in the top left under tumor condition
* Some red clusters in the bottom right under the NBP condition
* Clear distinction between NBP and tumor

By conclusion, the annotated heatmap that contains top hits provides a better visualization compared to the initial heatmap.

## 4.2 Thresholded Over-representation Analysis Questions

**Q1. Which method did you choose and why?**

I chose to use g:Profiler and its gprofiler2 R package because it is a very easy and useful annotating tool for homo sapiens genomes.

**Q2. What annotation data did you use and why? What version of the annotation are you using?**

I used go:BP, KEGG, REAC and WP. Because these annotation data are updated regularly and widely used in researches. Check Table 16. Versions of Annotation Data in [3.2 G:Profiler](http://localhost:8787/files/projects/Fangyi_Li/A2/A2_FangyiLi.html#gprofiler).

**Q3. How many genesets were returned with what thresholds?**

11446 genesets were returned with a threshold of 0.05 for the whole gene list. More details can be found in [3.3 All Genes](http://localhost:8787/files/projects/Fangyi_Li/A2/A2_FangyiLi.html#all-genes).

**Q4. Run the analysis using the up-regulated set of genes, and the down-regulated set of genes separately. How do these results compare to using the whole list (i.e all differentially expressed genes together vs. the up-regulated and down regulated**

* 8777 genesets were returned using the up-regulated set of genes in [3.4 Up-regulated Genes](http://localhost:8787/files/projects/Fangyi_Li/A2/A2_FangyiLi.html#up-regulated-genes)
* 9164 genesets were returned using the down-regulated set of genes in [3.5 Down-regulated Genes](http://localhost:8787/files/projects/Fangyi_Li/A2/A2_FangyiLi.html#down-regulated-genes)

The up-regulated genes are more significantly marked (-log10(p-adj) > 16) in Figure 19. Manhattan plot (Up-regulated Genes) in [3.4 Up-regulated Genes](http://localhost:8787/files/projects/Fangyi_Li/A2/A2_FangyiLi.html#up-regulated-genes), and the down-regulated genes are not significantly marked in Figure 21. Manhattan plot (Down-regulated Genes) in [3.5 Down-regulated Genes](http://localhost:8787/files/projects/Fangyi_Li/A2/A2_FangyiLi.html#down-regulated-genes). By comparing the results between all genes (Table 18. Significant Result of All Genes in [3.3 All Genes](http://localhost:8787/files/projects/Fangyi_Li/A2/A2_FangyiLi.html#all-genes)) and up-regulated genes (Table 20. Significant Result of Up-regulated Genes in [3.4 Up-regulated Genes](http://localhost:8787/files/projects/Fangyi_Li/A2/A2_FangyiLi.html#up-regulated-genes)), two sets share many common results, such as “Cytokine Signaling in Immune system” and “Type II interferon signaling”.

## 4.3 Interpretation Questions

**Q1. Do the over-representation results support conclusions or mechanism discussed in the original paper?**

The original paper states that “a number of cytokine and chemokine receptor genes, most notably CCR8, were upregulated in tumor-resident Treg cells in comparison to normal tissue resident ones.” in the summary (Plitas et al. 2016). The over-representation results support this conclusion. The up-regulated genes are more significantly marked, and CCR8 is found in the up-regulated gene list as expected.

**Q2. Can you find evidence, i.e. publications, to support some of the results that you see. How does this evidence support your results.**

In paper, The Role of Cytokines in Breast Cancer Development and Progression, it states that “cytokines involved in angiogenesis. The inflammatory infiltrate that is usually found in breast tumors produce IL-6, IL-1α, and IL-1β, which upregulate COX-2, which, in turn, increases VEGF expression in tumor cells promoting angiogenesis.” IL-1α (IL1A) can be found under the up-regulated gene list, and the paper “suggests that cytokines play an important role in the regulation of both induction and protection in breast cancer (Esquivel-Velázquez et al. 2015).”

# Conclusion
So many graphs... But, A2 is finished...


# References
* Chen, Yunshun, Aaron A T Lun, and Gordon K Smyth. 2016. “From Reads to Genes to Pathways: Differential Expression Analysis of RNA-Seq Experiments Using Rsubread and the edgeR Quasi-Likelihood Pipeline.” F1000Research 5: 1438. https://doi.org/10.12688/f1000research.8987.2.
* Chen, Yunshun, Aaron TL Lun, Davis J McCarthy, Matthew E Ritchie, Belinda Phipson, Yifang Hu, Xiaobei Zhou, Mark D Robinson, and Gordon K Smyth. 2022. edgeR: Empirical Analysis of Digital Gene Expression Data in r.
* Davis, Sean. 2022. GEOquery: Get Data from NCBI Gene Expression Omnibus (GEO).
* Davis, Sean, and Paul Meltzer. 2007. “GEOquery: A Bridge Between the Gene Expression Omnibus (GEO) and BioConductor.” Bioinformatics 14: 1846–47.
* Durinck, Steffen, and Wolfgang Huber. 2022. biomaRt: Interface to BioMart Databases (i.e. Ensembl).
* Durinck, Steffen, Yves Moreau, Arek Kasprzyk, Sean Davis, Bart De Moor, Alvis Brazma, and Wolfgang Huber. 2005. “BioMart and Bioconductor: A Powerful Link Between Biological Databases and Microarray Data Analysis.” Bioinformatics 21: 3439–40.
* Durinck, Steffen, Paul T. Spellman, Ewan Birney, and Wolfgang Huber. 2009. “Mapping Identifiers for the Integration of Genomic Datasets with the r/Bioconductor Package biomaRt.” Nature Protocols 4: 1184–91.
* Esquivel-Velázquez, Marcela, Pedro Ostoa-Saloma, Margarita Isabel Palacios-Arreola, Karen E Nava-Castro, Julieta Ivonne Castro, and Jorge Morales-Montor. 2015. “The Role of Cytokines in Breast Cancer Development and Progression.” Journal of Interferon & Cytokine Research 35 (1): 1–16.
* Gentleman, R., V. Carey, M. Morgan, and S. Falcon. 2022. Biobase: Base Functions for Bioconductor. https://bioconductor.org/packages/Biobase.
Gu, Zuguang. 2022a. Circlize: Circular Visualization. https://cran.r-project.org/package=circlize.
* ———. 2022b. “Complex Heatmap Visualization.” iMeta. https://doi.org/10.1002/imt2.43.
* ———. 2022c. ComplexHeatmap: Make Complex Heatmaps.
* Gu, Zuguang, Roland Eils, and Matthias Schlesner. 2016. “Complex Heatmaps Reveal Patterns and Correlations in Multidimensional Genomic Data.” Bioinformatics. https://doi.org/10.1093/bioinformatics/btw313.
* Gu, Zuguang, Lei Gu, Roland Eils, Matthias Schlesner, and Benedikt Brors. 2014. “Circlize Implements and Enhances Circular Visualization in r.” Bioinformatics 30: 2811–12.
* Huber, W., V. J. Carey, R. Gentleman, S. Anders, M. Carlson, B. S. Carvalho, H. C. Bravo, et al. 2015a. “Orchestrating High-Throughput Genomic Analysis with Bioconductor.” Nature Methods 12 (2): 115–21. http://www.nature.com/nmeth/journal/v12/n2/full/nmeth.3252.html.
* Huber, W., Carey, V. J., Gentleman, R., Anders, et al. 2015b. “Orchestrating High-Throughput Genomic Analysis with Bioconductor.” Nature Methods 12 (2): 115–21. http://www.nature.com/nmeth/journal/v12/n2/full/nmeth.3252.html.
* Isserlin, Ruth. 2023a. “BCB420 Lecture 1 Notes about Docker.” https://q.utoronto.ca/courses/294979/files/24086816?module_item_id=4315655.
* ———. 2023b. “BCB420 Lecture 3 Notes about Expression Data.” https://q.utoronto.ca/courses/294979/files/24593564?module_item_id=4468602&fd_cookie_set=1.
* ———. 2023c. “BCB420 Lecture 4 Notes about Normalization.” https://q.utoronto.ca/courses/294979/files/24035536?module_item_id=4287827.
* ———. 2023d. “BCB420 Lecture 5 Notes about Identifier Mapping.” https://q.utoronto.ca/courses/294979/files/24035540?module_item_id=4287835.
* ———. 2023e. “BCB420 Lecture 7 Notes about Annotations and ORA.” https://q.utoronto.ca/courses/294979/files/24035552?module_item_id=4287853.
* ———. 2023f. “BCB420 Lecture 7 Notes about RMarkdown.” https://q.utoronto.ca/courses/294979/files/24035549?module_item_id=4448907.
* McCarthy, Davis J, Yunshun Chen, and Gordon K Smyth. 2012. “Differential Expression Analysis of Multifactor RNA-Seq Experiments with Respect to Biological Variation.” Nucleic Acids Research 40 (10): 4288–97. https://doi.org/10.1093/nar/gks042.
* Morgan, Martin. 2022. BiocManager: Access the Bioconductor Project Package Repository. https://cran.r-project.org/package=BiocManager.
* Müller, Kirill, Hadley Wickham, David A. James, and Seth Falcon. 2022. RSQLite: SQLite Interface for r. https://cran.r-project.org/package=RSQLite.
* Plitas, George, Catherine Konopacki, Kenmin Wu, Paula D Bos, Monica Morrow, Ekaterina V Putintseva, Dmitriy M Chudakov, and Alexander Y Rudensky. 2016. “Regulatory t Cells Exhibit Distinct Features in Human Breast Cancer.” Immunity 45 (5): 1122–34.
* R Core Team. 2022. R: A Language and Environment for Statistical Computing. Vienna, Austria: R Foundation for Statistical Computing. https://www.r-project.org/.
* R Special Interest Group on Databases (R-SIG-DB), Hadley Wickham, and Kirill Müller. 2022. DBI: R Database Interface. https://cran.r-project.org/package=DBI.
* Ritchie, Matthew E, Belinda Phipson, Di Wu, Yifang Hu, Charity W Law, Wei Shi, and Gordon K Smyth. 2015. “limma Powers Differential Expression Analyses for RNA-Sequencing and Microarray Studies.” Nucleic Acids Research 43 (7): e47. https://doi.org/10.1093/nar/gkv007.
* Robinson, Mark D, Davis J McCarthy, and Gordon K Smyth. 2010. “edgeR: A Bioconductor Package for Differential Expression Analysis of Digital Gene Expression Data.” Bioinformatics 26 (1): 139–40. https://doi.org/10.1093/bioinformatics/btp616.
* Smyth, Gordon, Yifang Hu, Matthew Ritchie, Jeremy Silver, James Wettenhall, Davis McCarthy, Di Wu, et al. 2022. Limma: Linear Models for Microarray Data. http://bioinf.wehi.edu.au/limma.
* Team, The Bioconductor Dev. 2022. BiocGenerics: S4 Generic Functions Used in Bioconductor. https://bioconductor.org/packages/BiocGenerics.
* Wickham, Hadley, and Maximilian Girlich. 2022. Tidyr: Tidy Messy Data. https://cran.r-project.org/package=tidyr.
* Xie, Yihui. 2014. “Knitr: A Comprehensive Tool for Reproducible Research in R.” In Implementing Reproducible Computational Research, edited by Victoria * Stodden, Friedrich Leisch, and Roger D. Peng. Chapman; Hall/CRC. http://www.crcpress.com/product/isbn/9781466561595.
* ———. 2015. Dynamic Documents with R and Knitr. 2nd ed. Boca Raton, Florida: Chapman; Hall/CRC. https://yihui.org/knitr/.
* ———. 2022. Knitr: A General-Purpose Package for Dynamic Report Generation in r. https://yihui.org/knitr/.
* Zhu, Hao. 2021. kableExtra: Construct Complex Table with Kable and Pipe Syntax. https://cran.r-project.org/package=kableExtra.
* Zhu, Jack, and Sean Davis. 2022. GEOmetadb: A Compilation of Metadata from NCBI GEO.
* Zhu, Yuelin, Sean Davis, Robert Stephens, Paul S. Meltzer, and Yidong Chen. 2008. “GEOmetadb: Powerful Alternative Search Engine for the Gene Expression Omnibus.” Bioinformatics (Oxford, England) 24 (23): 2798–2800. https://doi.org/10.1093/bioinformatics/btn520.