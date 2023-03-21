# Objectives 
- [ ] GSEA pre-ranked analysis
- [ ] Answer questions
- [ ] Finish assignment and journal by **2023-03-21 23:59**

| Duration |  |
| - | - |
| Time Estimated (hr) | 5 |
| Time Taken (hr) | 0 |
| Date Started | 2023-03-16 |
| Date Completed | 2023-03-xx |

# Task
Given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes(mesenchymal genes have positive scores, immunoreactive have negative scores). perform a GSEA pre-ranked analysis using the following parameters:
* [mesenchymal vs immuno rank file](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
* genesets from the [baderlab geneset](http://download.baderlab.org/EM_Genesets/) collection from March 1, 2021 containing GO * biological process, no IEA and pathways.
* maximum geneset size of 200
* minimum geneset size of 15
* gene set permutation

# Procedure

1. Register and download [GSEA](https://www.gsea-msigdb.org/gsea/index.jsp).
2. Download [`MesenvsImmuno_RNASeq_ranks.rnk`](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk) from GitHub.

# Questions

1. Explain the reasons for using each of the above parameters.
2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:
    1. What is its pvalue, ES, NES and FDR associated with it.
    2. How many genes in its leading edge?
    3. What is the top gene associated with this geneset.

# Conclusion

# References