# Objectives 
- [x] Non-thresholded gene set enrichment analysis
- [x] Visualize gene set enrichment analysis in Cytoscape
- [x] Interpretation and detailed view of results
- [ ] ~4 bonus code mark~
- [x] Upload A3 files (.rmd, HTML & .bib) to GitHub
- [x] Submit HTML on Quercus
- [x] Finish assignment and journal by **2023-04-04 20:00**

| Duration |  |
| - | - |
| Time Estimated (hr) | 20 |
| Time Taken (hr) | 19 |
| Date Started | 2023-03-21 |
| Date Completed | 2023-04-04 |

# 1. Setup

## 1.1 Packages

```{r}
# Old packages
library(BiocManager)
library(GEOmetadb)
library(biomaRt)
library(edgeR)
library(DBI)
library(limma)
library(knitr)
library(kableExtra)
library(ComplexHeatmap)
library(circlize)
library(gprofiler2)
```

```
# New packages
library(GSA)
library(VennDiagram)

BiocManager::install("RCy3")
library(Rcy3) # Cytoscape automation
```

## 1.2 Docker Image (with GSEA)
Base image that you can use to run EM pipeline R notebooks.

1. Clone the Cytoscape_workflows repository (if you want to run this docker with example code).
```
git clone https://github.com/BaderLab/Cytoscape_workflows.git
```
2. Run the image
```
docker run -v ${PWD}:/home/rstudio/projects -e PASSWORD=password -p 8787:8787 --add-host "localhost:###.###.###.###" risserlin/em_base_image
```
* Update the localhost to map to your current IP address.
* Map your current working directory to the docker. (If you are using the cytoscpae workflow examples use `"$(pwd)"/Cytoscape_workflows` as the base directory.
* Once the container is running, in your web browser, go to localhost:8787 and login with the username=`rstudio` , password=`password`.

What should be in the directory:

* Your rank file
* `Protocol2_createEM.Rmd` - RNotebook with EM pipeline. You will need to substitute `host_machine_dir` parameter at the top of the notebook with the full path to the current directory that you mapped to the docker.
  * For example, at the top of the notebook, I set - `host_machine_dir: /Users/ruthisserlin/fake_em_dir`

If you are using the Cytoscape_workflows:

1. Navigate to `projects/EnrichtmentMapPipeline`
2. Open `Protocol2_createEM.Rmd`
3. Run notebook.
* When running GSEA make sure the directory to GSEA shell script is set in the notebook param section to:
  * `gsea_jar: /home/rstudio/GSEA_4.1.0/gsea-cli.sh`

# 2. Non-thresholded Gene Set Enrichment Analysis

## 2.1 `fgsea` Bug
During using `fgsea`, I attempted to have this bug:

`Error in preparePathwaysAndStats(pathways, stats, minSize, maxSize, gseaParam, ...): Not all stats values are finite numbers`

So, I have to remove the infinite values in my gene list.

Inf values were removed, but it takes too long to run `fgsea` on the fly, so I gave up. Run on the local machine instead.


## 2.2 Questions

**1. What method did you use? What genesets did you use? Make sure to specify versions and cite your methods.**

For the analysis, I used the GSEA pre-ranked algorithm (version 4.3.2) and the human Gene Ontology Biological Processes (GOBP) gene set from the Bader lab (Subramanian et al. 2005). The specific GOBP file I used included all pathways and excluded terms inferred from electronic annotations (IEA) (version April 2nd, 2023). The parameters for the GSEA analysis are described in section [2.2 Run GSEA](http://localhost:8787/files/projects/Fangyi_Li/A3/A3_FangyiLi.html#run-gsea) of the report, and the sample GSEA reports for up-regulated and down-regulated genes can be found in Tables 5. Up-regulated GSEA Report and Tables 6. Down-regulated GSEA Report.

**2. Summarize your enrichment results.**

Sample GSEA reports for up-regulated and down-regulated genes can be found in Tables 5. Up-regulated GSEA Report and Tables 6. Down-regulated GSEA Report.

Summary for up-regulated genes:
* 3133 / 5561 gene sets are up-regulated in tumor phenotype
* 1289 gene sets are significant at FDR < 25%
* 660 gene sets are significantly enriched at nominal pvalue < 1%
* 1028 gene sets are significantly enriched at nominal pvalue < 5%

Summary for down-regulated genes:
* 2428 / 5561 gene sets are down-regulated in tumor phenotype
* 204 gene sets are significantly enriched at FDR < 25%
* 150 gene sets are significantly enriched at nominal pvalue < 1%
* 342 gene sets are significantly enriched at nominal pvalue < 5%

**3. How do these results compare to the results from the thresholded analysis in Assignment #2. Compare qualitatively. Is this a straight forward comparison? Why or why not?**

Up-regulated gene set analysis: The GSEA and thresholded analyses both identified a large number of significant up-regulated gene sets, but the specific pathways identified differences between the two methods. The GSEA analysis was dominated by the interferon-related pathway, while the thresholded analysis identified mostly immune response and cytokine signaling pathways. These differences suggest that the two approaches may capture different aspects of the biological response, and combining the results from both analyses may provide a more comprehensive picture of the up-regulated pathways.

Down-regulated gene set analysis: In contrast to the up-regulated gene sets, both GSEA and the thresholded analyses identified relatively few significant down-regulated gene sets. However, the specific pathways identified by each analysis differ. The GSEA analysis identified protein synthesis as significant for down-regulated genes, while the thresholded analysis identified mostly cytoplasmic-related pathways. These differences suggest that the two approaches may capture different aspects of the biological response, and combining the results from both analyses may provide a more comprehensive picture of the down-regulated pathways.

This is a straightforward comparison. While both GSEA and g:Profiler used the Benjamini-Hochberg FDR method and should produce comparable results, there were differences between the gene sets identified by each analysis (Subramanian et al. 2005). Notably, the GSEA analysis produced heavily clustered output compared to the g:Profiler results. Nevertheless, the similarities and differences between the results from both analyses provide complementary information about the biological response, and combining the results may provide a more comprehensive understanding of the pathways involved.

# 3. Visualize your Gene set Enrichment Analysis in Cytoscape

Run on the local machine as well. Spent a lot of time finding the legend...

## 3.1 Questions
**1. Create an enrichment map - how many nodes and how many edges in the resulting map? What thresholds were used to create this map? Make sure to record all thresholds. Include a screenshot of your network prior to manual layout.**

The EnrichmentMap app (version 3.3.5) is used for building the enrichment map (Merico et al. 2010). There are 617 nodes and 6630 edges in the resulting map. Thresholds I used:

* FDR q-value cutoff (node): 0.05
* P-value cutoff (node): 1.0
* Edge cutoff (similarity): 0.375

**2. Annotate your network - what parameters did you use to annotate the network. If you are using the default parameters make sure to list them as well.**

The AutoAnnotate app (version 1.4.0) annotates the original enrichment map (Kucera et al. 2016). Parameters used:

* Cluster algorithm: MCL Cluster
* Edge weight column: similarity_coefficient
* Label column: GS_DESCR
* Label algorithm: WordCloud: Adjacent Words
* Max words per label: 3
* Minimum word occurrence: 1
* Adjacent word bonus: 8

The result shows that the largest up-regulated cluster is “gli3 proteasome degradation” with 96 nodes, and the largest down-regulated cluster is “selenocysteine synthesis valine” with 40 nodes.

**3. Make a publication ready figure - include this figure with proper legends in your notebook.**

- [x] publication ready figure

**4. Collapse your network to a theme network. What are the major themes present in this analysis? Do they fit with the model? Are there any novel pathways or themes?**

The major themes are “gli3 proteasome degradation”, “selenocysteine synthesis valine,” “regulatory immune immunity,” “packaging telomere secretory,” “differentiation alpha beta,” etc. Some themes fit the model, and some do not.”Regulatory immune immunity” seems to be the novel theme since regulatory T cells (Tregs) play a critical role in maintaining immune homeostasis and preventing autoimmune diseases. The other pathways listed, including “gli3 proteasome degradation”, “selenocysteine synthesis valine,” “packaging telomere secretory,” and “differentiation alpha beta,” do not appear to be directly related to T cells or the immune system.

- [x] Present your results with the use of tables and screenshots. All figures should have appropriate figure legends.
- [x] If using figures create a figures directory in your repo and make sure all references to the figures are relative in your Rmarkdown notebook.

# 4. Interpretation and Detailed View of Results

## 4.1 Questions
**1. Do the enrichment results support conclusions or mechanism discussed in the original paper? How do these results differ from the results you got from Assignment #2 thresholded methods?**

The original paper reports the upregulation of cytokine and chemokine receptor genes in tumor-resident Treg cells compared to normal tissue resident ones (Plitas et al. 2016). In our up-regulated GSEA analysis, 25 cytokine-related pathways were identified but ranked below the top 100 pathways. However, in the cluster network analysis, the “cytokine stimulus mediated” pathway was up-regulated and ranked 18 in all clusters. Notably, cytokine-related pathways were more significantly enriched in the previous thresholded over-representation analysis conducted by g:Profiler. Overall, while the enrichment results partially support the conclusions and mechanisms discussed in the original paper, the differences between the GSEA and thresholded analysis suggest further investigation.

**2. Can you find evidence, i.e. publications, to support some of the results that you see. How does this evidence support your result?**

The paper, The Role of Cytokines in Breast Cancer Development and Progression, states that “cytokines involved in angiogenesis. The inflammatory infiltrate that is usually found in breast tumors produces IL-6, IL-1α, and IL-1β, which upregulate COX-2, which, in turn, increases VEGF expression in tumor cells promoting angiogenesis.” IL-1α (IL1A) can be found under the upregulated gene list. The paper “suggests that cytokines play an important role in the regulation of both induction and protection in breast cancer (Esquivel-Velázquez et al. 2015).”

The upregulated GSEA analysis suggests a significant association between Type I interferon (IFN-α/β) and Tregs. This finding is supported by a previous study that reports the direct influence of IFN-α/β on the fate of CD4+ and CD8+ T cells during the early stages of antigen recognition, as well as its role as a counter-regulator of T helper type 2 and type 17 responses (Kumar, Connors, and Farber 2018). The enrichment results also indicate that interferon-related pathways rank among the top, further supporting the potential involvement of IFN-α/β in Treg function.

## 4.2 Dark Matter Analysis

**Task**: Sometimes the most interesting information is the gene that has no information. In this type of pathway analysis we can only discover what we have already described previously in the literature or pathway databases. Often pathways found in one disease are applicable to other diseases so this technique can be very helpful. It is important to highlight any genes that are significantly differentially expressed in your model but are not annotated to any pathways. We refer to this set of genes as the dark matter.

- [x] Venn Diagram of Dark Matter Overlaps
- [x] Heatmaps

```
# Define a heatmap-creating function
createHeatmap <- function(geneset, my_caption) {
  heatmap_matrix <- normalized_tcell_exp[, 3:ncol(normalized_tcell_exp)]
  rownames(heatmap_matrix) <- normalized_tcell_exp$ensembl_gene_id
  colnames(heatmap_matrix) <- colnames(normalized_tcell_exp[, 3:ncol(normalized_tcell_exp)])

  # Scale
  heatmap_matrix <- t(scale(t(heatmap_matrix)))
  rownames(heatmap_matrix) <- normalized_tcell_exp$hgnc_symbol

  # Create top hit version of heatmap matrix
  heatmap_matrix_tophits <- heatmap_matrix[which(rownames(heatmap_matrix) %in% geneset),]
  heatmap_matrix_tophits <- heatmap_matrix_tophits[, c(grep("tumor", colnames(heatmap_matrix_tophits)),
                            grep("NBP", colnames(heatmap_matrix_tophits)))]

  # Decide the colour by range
  heatmap_col = circlize::colorRamp2(c(min(heatmap_matrix_tophits), 
                                     0,
                                     max(heatmap_matrix_tophits)),
                                     c("blue", "white", "red"))

  # Set colours
  ha_colours <- c("red", "darkgreen")
  names(ha_colours) <- c("tumor", "NBP")

  # Set annotations
  ha <- ComplexHeatmap::HeatmapAnnotation(df = data.frame(type = rep(c("tumor", "NBP"), c(22, 12))),
                                          col = list(type = ha_colours))

  # Plot annotated heatmap
  heatmap_result <- ComplexHeatmap::Heatmap(as.matrix(heatmap_matrix_tophits),
                           cluster_rows = TRUE,
                           cluster_columns = FALSE,
                           show_row_dend = TRUE,
                           show_column_dend = FALSE,
                           col = heatmap_col,
                           show_column_names = TRUE,
                           show_row_names = FALSE,
                           show_heatmap_legend = TRUE,
                           top_annotation = ha,
                           column_title = my_caption)

    return(heatmap_result)
}
```

Both heatmaps above do not show any distinct clustering of genes among the NBP and tumor samples. Hence, it is reasonable to conclude that the dark matter component of the data is random and has a limited impact on the enrichment analysis.

# 5. Bonus Code Mark
(bonus) Code - limited code in this assignment.

- [ ] ~If GSEA and Cytoscape and EM performed on the fly then you can get up to 4 bonus marks on the assignment.~

Can't finish this because it takes too much time to find good packages and too much time to generate on the fly.

# Conclusion
Using graphic interface software is much easier than running on the fly. 

BCB420, my last required study course at U of T, is finished. Overall, it's a good course to have!

# References
* Chen, Hanbo. 2022. VennDiagram: Generate High-Resolution Venn and Euler Plots.
* Chen, Yunshun, Aaron A T Lun, and Gordon K Smyth. 2016. “From Reads to Genes to Pathways: Differential Expression Analysis of RNA-Seq Experiments Using * Rsubread and the edgeR Quasi-Likelihood Pipeline.” F1000Research 5: 1438. https://doi.org/10.12688/f1000research.8987.2.
* Chen, Yunshun, Aaron TL Lun, Davis J McCarthy, Matthew E Ritchie, Belinda Phipson, Yifang Hu, Xiaobei Zhou, Mark D Robinson, and Gordon K Smyth. 2022. edgeR: Empirical Analysis of Digital Gene Expression Data in r.
* Davis, Sean. 2022. GEOquery: Get Data from NCBI Gene Expression Omnibus (GEO).
* Davis, Sean, and Paul Meltzer. 2007. “GEOquery: A Bridge Between the Gene Expression Omnibus (GEO) and BioConductor.” Bioinformatics 14: 1846–47.
* Durinck, Steffen, and Wolfgang Huber. 2022. biomaRt: Interface to BioMart Databases (i.e. Ensembl).
* Durinck, Steffen, Yves Moreau, Arek Kasprzyk, Sean Davis, Bart De Moor, Alvis Brazma, and Wolfgang Huber. 2005. “BioMart and Bioconductor: A Powerful Link Between Biological Databases and Microarray Data Analysis.” Bioinformatics 21: 3439–40.
* Durinck, Steffen, Paul T. Spellman, Ewan Birney, and Wolfgang Huber. 2009. “Mapping Identifiers for the Integration of Genomic Datasets with the r/Bioconductor Package biomaRt.” Nature Protocols 4: 1184–91.
* Efron, Brad, and R. Tibshirani. 2022. GSA: Gene Set Analysis. http://www-stat.stanford.edu/~tibs/GSA.
* Esquivel-Velázquez, Marcela, Pedro Ostoa-Saloma, Margarita Isabel Palacios-Arreola, Karen E Nava-Castro, Julieta Ivonne Castro, and Jorge Morales-Montor. 2015. “The Role of Cytokines in Breast Cancer Development and Progression.” Journal of Interferon & Cytokine Research 35 (1): 1–16.
* Gentleman, R., V. Carey, M. Morgan, and S. Falcon. 2022. Biobase: Base Functions for Bioconductor. https://bioconductor.org/packages/Biobase.
* Gu, Zuguang. 2022a. Circlize: Circular Visualization. https://cran.r-project.org/package=circlize.
* ———. 2022b. “Complex Heatmap Visualization.” iMeta. https://doi.org/10.1002/imt2.43.
* ———. 2022c. ComplexHeatmap: Make Complex Heatmaps.
* Gu, Zuguang, Roland Eils, and Matthias Schlesner. 2016. “Complex Heatmaps Reveal Patterns and Correlations in Multidimensional Genomic Data.” * Bioinformatics. https://doi.org/10.1093/bioinformatics/btw313.
* Gu, Zuguang, Lei Gu, Roland Eils, Matthias Schlesner, and Benedikt Brors. 2014. “Circlize Implements and Enhances Circular Visualization in r.” Bioinformatics 30: 2811–12.
* Huber, W., V. J. Carey, R. Gentleman, S. Anders, M. Carlson, B. S. Carvalho, H. C. Bravo, et al. 2015a. “Orchestrating High-Throughput Genomic Analysis with Bioconductor.” Nature Methods 12 (2): 115–21. http://www.nature.com/nmeth/journal/v12/n2/full/nmeth.3252.html.
* Huber, W., Carey, V. J., Gentleman, R., Anders, et al. 2015b. “Orchestrating High-Throughput Genomic Analysis with Bioconductor.” Nature Methods 12 (2): 115–21. http://www.nature.com/nmeth/journal/v12/n2/full/nmeth.3252.html.
* Isserlin, Ruth. 2023a. “BCB420 Lecture 1 Notes about Docker.” https://q.utoronto.ca/courses/294979/files/24086816?module_item_id=4315655.
* ———. 2023b. “BCB420 Lecture 10 Notes about GSEA.” https://q.utoronto.ca/courses/294979/files/24035531?module_item_id=4287872.
* ———. 2023c. “BCB420 Lecture 11 Notes about EM and Other Apps.” https://q.utoronto.ca/courses/294979/files/24035526?module_item_id=4287888.
* ———. 2023d. “BCB420 Lecture 12 Notes about EM.” https://q.utoronto.ca/courses/294979/files/24035559?module_item_id=4287901.
* ———. 2023e. “BCB420 Lecture 3 Notes about Expression Data.” https://q.utoronto.ca/courses/294979/files/24593564?module_item_id=4468602&fd_cookie_set=1.
* ———. 2023f. “BCB420 Lecture 4 Notes about Normalization.” https://q.utoronto.ca/courses/294979/files/24035536?module_item_id=4287827.
* ———. 2023g. “BCB420 Lecture 5 Notes about Identifier Mapping.” https://q.utoronto.ca/courses/294979/files/24035540?module_item_id=4287835.
* ———. 2023h. “BCB420 Lecture 6 Notes about Differential Expression.” https://q.utoronto.ca/courses/294979/files/24035542?module_item_id=4287844.
* ———. 2023i. “BCB420 Lecture 7 Notes about Annotations and ORA.” https://q.utoronto.ca/courses/294979/files/24035552?module_item_id=4287853.
* ———. 2023j. “BCB420 Lecture 7 Notes about RMarkdown.” https://q.utoronto.ca/courses/294979/files/24035549?module_item_id=4448907.
* Kolberg, Liis, and Uku Raudvere. 2021. Gprofiler2: Interface to the g:profiler Toolset. https://cran.r-project.org/package=gprofiler2.
* Kucera, Mike, Ruth Isserlin, Arkady Arkhangorodsky, and Gary D Bader. 2016. “AutoAnnotate: A Cytoscape App for Summarizing Networks with Semantic Annotations.” F1000Research 5 (1717): 1717.
* Kumar, Brahma V, Thomas J Connors, and Donna L Farber. 2018. “Human t Cell Development, Localization, and Function Throughout Life.” Immunity 48 (2): 202–13.
* McCarthy, Davis J, Yunshun Chen, and Gordon K Smyth. 2012. “Differential Expression Analysis of Multifactor RNA-Seq Experiments with Respect to Biological Variation.” Nucleic Acids Research 40 (10): 4288–97. https://doi.org/10.1093/nar/gks042.
* Merico, Daniele, Ruth Isserlin, Oliver Stueker, Andrew Emili, and Gary D Bader. 2010. “Enrichment Map: A Network-Based Method for Gene-Set Enrichment Visualization and Interpretation.” PloS One 5 (11): e13984.
* Mootha, Vamsi K, Cecilia M Lindgren, Karl-Fredrik Eriksson, Aravind Subramanian, Smita Sihag, Joseph Lehar, Pere Puigserver, et al. 2003. “PGC-1α
-Responsive Genes Involved in Oxidative Phosphorylation Are Coordinately Downregulated in Human Diabetes.” Nature Genetics 34 (3): 267–73.
* Morgan, Martin. 2022. BiocManager: Access the Bioconductor Project Package Repository. https://cran.r-project.org/package=BiocManager.
* Müller, Kirill, Hadley Wickham, David A. James, and Seth Falcon. 2022. RSQLite: SQLite Interface for r. https://cran.r-project.org/package=RSQLite.
* Plitas, George, Catherine Konopacki, Kenmin Wu, Paula D Bos, Monica Morrow, Ekaterina V Putintseva, Dmitriy M Chudakov, and Alexander Y Rudensky. 2016. “Regulatory t Cells Exhibit Distinct Features in Human Breast Cancer.” Immunity 45 (5): 1122–34.
* R Core Team. 2022. R: A Language and Environment for Statistical Computing. Vienna, Austria: R Foundation for Statistical Computing. https://www.r-project.org/.
* R Special Interest Group on Databases (R-SIG-DB), Hadley Wickham, and Kirill Müller. 2022. DBI: R Database Interface. https://cran.r-project.org/package=DBI.
* Ritchie, Matthew E, Belinda Phipson, Di Wu, Yifang Hu, Charity W Law, Wei Shi, and Gordon K Smyth. 2015. “limma Powers Differential Expression Analyses for RNA-Sequencing and Microarray Studies.” Nucleic Acids Research 43 (7): e47. https://doi.org/10.1093/nar/gkv007.
* Robinson, Mark D, Davis J McCarthy, and Gordon K Smyth. 2010. “edgeR: A Bioconductor Package for Differential Expression Analysis of Digital Gene Expression Data.” Bioinformatics 26 (1): 139–40. https://doi.org/10.1093/bioinformatics/btp616.
* Rowe, Brian Lee Yung. 2016. Futile.logger: A Logging Utility for r. https://cran.r-project.org/package=futile.logger.
* Shannon, Paul, Andrew Markiel, Owen Ozier, Nitin S Baliga, Jonathan T Wang, Daniel Ramage, Nada Amin, Benno Schwikowski, and Trey Ideker. 2003. “Cytoscape: A Software Environment for Integrated Models of Biomolecular Interaction Networks.” Genome Research 13 (11): 2498–2504.
* Smyth, Gordon, Yifang Hu, Matthew Ritchie, Jeremy Silver, James Wettenhall, Davis McCarthy, Di Wu, et al. 2022. Limma: Linear Models for Microarray Data. http://bioinf.wehi.edu.au/limma.
* Subramanian, Aravind, Pablo Tamayo, Vamsi K Mootha, Sayan Mukherjee, Benjamin L Ebert, Michael A Gillette, Amanda Paulovich, et al. 2005. “Gene Set Enrichment Analysis: A Knowledge-Based Approach for Interpreting Genome-Wide Expression Profiles.” Proceedings of the National Academy of Sciences 102 (43): 15545–50.
* Team, The Bioconductor Dev. 2022. BiocGenerics: S4 Generic Functions Used in Bioconductor. https://bioconductor.org/packages/BiocGenerics.
* Temple Lang, Duncan. 2022. RCurl: General Network (HTTP/FTP/...) Client Interface for r. https://cran.r-project.org/package=RCurl.
* Xie, Yihui. 2014. “Knitr: A Comprehensive Tool for Reproducible Research in R.” In Implementing Reproducible Computational Research, edited by Victoria Stodden, Friedrich Leisch, and Roger D. Peng. Chapman; Hall/CRC. http://www.crcpress.com/product/isbn/9781466561595.
* ———. 2015. Dynamic Documents with R and Knitr. 2nd ed. Boca Raton, Florida: Chapman; Hall/CRC. https://yihui.org/knitr/.
* ———. 2022. Knitr: A General-Purpose Package for Dynamic Report Generation in r. https://yihui.org/knitr/.
* Zhu, Hao. 2021. kableExtra: Construct Complex Table with Kable and Pipe Syntax. https://cran.r-project.org/package=kableExtra.
* Zhu, Jack, and Sean Davis. 2022. GEOmetadb: A Compilation of Metadata from NCBI GEO.
* Zhu, Yuelin, Sean Davis, Robert Stephens, Paul S. Meltzer, and Yidong Chen. 2008. “GEOmetadb: Powerful Alternative Search Engine for the Gene Expression Omnibus.” Bioinformatics (Oxford, England) 24 (23): 2798–2800. https://doi.org/10.1093/bioinformatics/btn520.