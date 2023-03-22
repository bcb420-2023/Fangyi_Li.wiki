# Objectives 
- [x] GSEA pre-ranked analysis
- [x] Answer questions
- [x] Finish assignment and journal by **2023-03-21 23:59**

| Duration |  |
| - | - |
| Time Estimated (hr) | 5 |
| Time Taken (hr) | 2 |
| Date Started | 2023-03-16 |
| Date Completed | 2023-03-21 |

# 1. Task
Given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes (mesenchymal genes have positive scores, immunoreactive have negative scores). perform a GSEA pre-ranked analysis using the following parameters:
* [mesenchymal vs immuno rank file](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
* genesets from the [baderlab geneset](http://download.baderlab.org/EM_Genesets/) collection from March 1, 2021 containing _GO biological process_, _no IEA_ and _pathways_.
* maximum geneset size of 200
* minimum geneset size of 15
* gene set permutation

# 2. Procedure

## 2.1 Download Required Files

1. Register and download [GSEA](https://www.gsea-msigdb.org/gsea/index.jsp).
2. Download [`MesenvsImmuno_RNASeq_ranks.rnk`](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk) from GitHub.
3. Go to [baderlab geneset](http://download.baderlab.org/EM_Genesets/).
4. Select `March_01_2023` -> `Human` -> `symbol`.
5. Find `Human_GOBP_AllPathways_no_GO_iea_March_01_2023_symbol.gmt` file and download it ([filepath](http://download.baderlab.org/EM_Genesets/March_01_2023/Human/symbol/Human_GOBP_AllPathways_no_GO_iea_March_01_2023_symbol.gmt)).

Now, we have the following files and software ready before analysis: 
* GSEA software
* `MesenvsImmuno_RNASeq_ranks.rnk`
* `Human_GOBP_AllPathways_no_GO_iea_March_01_2023_symbol.gmt`

## 2.2 GSEA Analysis
1. Drag and drop files (`MesenvsImmuno_RNASeq_ranks.rnk` & `Human_GOBP_AllPathways_no_GO_iea_March_01_2023_symbol.gmt`)

![image](https://user-images.githubusercontent.com/90292683/226761921-73d3468c-c52f-46ea-9021-b86d2cc910af.png)

2. Select `Run GSEAPreranked` in Tools.
3. Fix the parameters:
    * Collapse/Remap to gene symbols: No_Collapse
    * Max size: exclude larger sets: 200
    * Min size: exclude smaller sets: 15

![image](https://user-images.githubusercontent.com/90292683/226762487-a95437ff-a914-4751-9a2f-295f71f111ce.png)


4. Run the analysis
5. Click `Status` field for results.

# 3. Questions

**1. Explain the reasons for using each of the above parameters.**

* **mesenchymal vs immuno rank file**: it's the analysis targeting gene expression
* **genesets from the baderlab geneset collection from March 1, 2021 containing _GO biological process_, _no IEA_ and _pathways_**: it's a regularly updating annotation dataset for analysis
* **maximum geneset size of 200**: it's the maximum bound of significant results from analysis
* **minimum geneset size of 15**: it's the minimum bound of significant results from analysis
* **gene set permutation**: it's set to 1000 (default) because of the pre-ranked gene list

**2. What is the top gene set returned for the Mesenchymal subtype? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets, answer the below questions:**

1. What is its pvalue, ES, NES and FDR associated with it.
2. How many genes in its leading edge?
3. What is the top gene associated with this geneset.

* The top gene set returned for the Mesenchymal subtype is `HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION`.
* The top gene set returned for the Immunoreactive subtype is `HALLMARK_INTERFERON_ALPHA_RESPONSE`.

|                        |                Top gene set                | p-value |   ES  |  NES  |  FDR  | # of genes in leading edge | Top associated gene |
|:----------------------:|:------------------------------------------:|:-------:|:-----:|:-----:|:-----:|:--------------------------:|:-------------------:|
|   **Mesenchymal subtype**  | `HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION` | 0.000   | 0.87  | 2.55  | 0.000 | 147                        | FBN1                |
| **Immunoreactive subtype** | `HALLMARK_INTERFERON_ALPHA_RESPONSE`         | 0.000   | -0.86 | -2.91 | 0.000 | 79                         | PROCR               |

# Conclusion
A nice tryout for GSEA and enrichment analysis.

# References
* Isserlin, Ruth. 2023. “BCB420 Lecture 10 Notes about Recap and GSEA.” https://q.utoronto.ca/courses/294979/files/24035531?module_item_id=4287872.
* Mootha, V., Lindgren, C., Eriksson, KF. et al. PGC-1α-responsive genes involved in oxidative phosphorylation are coordinately downregulated in human diabetes. Nat Genet 34, 267–273 (2003). https://doi.org/10.1038/ng1180
* Subramanian, A., Tamayo, P., Mootha, V. K., Mukherjee, S., Ebert, B. L., Gillette, M. A., Paulovich, A., Pomeroy, S. L., Golub, T. R., Lander, E. S., &amp; Mesirov, J. P. (2005). Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences, 102(43), 15545–15550. https://doi.org/10.1073/pnas.0506580102 