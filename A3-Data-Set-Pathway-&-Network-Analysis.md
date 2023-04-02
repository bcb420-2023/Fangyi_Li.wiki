# Objectives 
- [ ] Non-thresholded gene set enrichment analysis
- [ ] Visualize gene set enrichment analysis in Cytoscape
- [ ] Interpretation and detailed view of results
- [ ] 4 bonus code mark
- [ ] Upload A3 files (.rmd, HTML & .bib) to GitHub
- [ ] Submit HTML on Quercus
- [ ] Finish assignment and journal by **2023-04-04 20:00**

| Duration |  |
| - | - |
| Time Estimated (hr) | 20 |
| Time Taken (hr) | x |
| Date Started | 2023-03-21 |
| Date Completed | 2023-xx-xx |

# Setup

## Packages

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

## Docker Image (with GSEA)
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

# Non-thresholded Gene Set Enrichment Analysis

## `fgsea` Bug
During using `fgsea`, I attempted to have this bug:

`Error in preparePathwaysAndStats(pathways, stats, minSize, maxSize, gseaParam, ...): Not all stats values are finite numbers`

So, I have to remove the infinite values in my gene list.

## Questions
1. What method did you use? What genesets did you use? Make sure to specify versions and cite your methods.
2. Summarize your enrichment results.
3. How do these results compare to the results from the thresholded analysis in Assignment #2. Compare qualitatively. Is this a straight forward comparison? Why or why not?

# Visualize your Gene set Enrichment Analysis in Cytoscape

## Questions
1. Create an enrichment map - how many nodes and how many edges in the resulting map? What thresholds were used to create this map? Make sure to record all thresholds. Include a screenshot of your network prior to manual layout.
2. Annotate your network - what parameters did you use to annotate the network. If you are using the default parameters make sure to list them as well.
3. Make a publication ready figure - include this figure with proper legends in your notebook.
4. Collapse your network to a theme network. What are the major themes present in this analysis? Do they fit with the model? Are there any novel pathways or themes?
- [ ] Present your results with the use of tables and screenshots. All figures should have appropriate figure legends.
- [ ] If using figures create a figures directory in your repo and make sure all references to the figures are relative in your Rmarkdown notebook.

# Bonus Code Mark
(bonus) Code - limited code in this assignment.

- [ ] If GSEA and Cytoscape and EM performed on the fly then you can get up to 4 bonus marks on the assignment.

# Conclusion

# References