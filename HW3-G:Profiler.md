# Objectives 
- [x] Run enrichement analysis
- [x] Answer the questions
- [x] Finish assignment and journal by **2023-03-07 23:59**

| Duration |  |
| - | - |
| Time Estimated (hr) | 5 |
| Time Taken (hr) | 2 |
| Date Started | 2023-02-27 |
| Date Completed | 2023-03-07 |

# 1. Questions
**1. What is the top term returned in each data source?**
* **GO:BP**: GO:0002376 immune system process
* **REAC**: REAC:R-HSA-168256 Immune System
* **WP**: WP:WP3945 TYROBP causal network in microglia

**2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)**
* **GO:BP**: GO:0002376 immune system process | **2683**
* **REAC**: REAC:R-HSA-168256 Immune System | **2041**
* **WP**: WP:WP3945 TYROBP causal network in microglia | **88**

**3. How many genes from our query are found in the above genesets?**
* **GO:BP**: GO:0002376 immune system process | **287**
* **REAC**: REAC:R-HSA-168256 Immune System | **217**
* **WP**: WP:WP3945 TYROBP causal network in microglia | **27**

**4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**

Yes, that changed the results of GO:BP and REAC. 

**5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?**
* Mesenchymal (M)
* Immunoreactive (I)
* Differentiated (D)
* Proliferative (P)

**6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?**

Not sure...

# Conclusion
Good exercise for exploring _g:Profiler_.

# References
* Raudvere, U., Kolberg, L., Kuzmin, I., Arak, T., Adler, P., Peterson, H., & Vilo, J. (2019). g:Profiler: a web server for functional enrichment analysis and conversions of gene lists (2019 update). Nucleic Acids Research, 47(W1), W191–W198. https://doi.org/10.1093/nar/gkz369
* Shilpi, A., Kandpal, M., Ji, Y., Seagle, B. L., Shahabi, S., &amp; Davuluri, R. V. (2019). Platform-independent classification system to predict molecular subtypes of high-grade serous ovarian carcinoma. JCO Clinical Cancer Informatics, (3), 1–9. https://doi.org/10.1200/cci.18.00096 