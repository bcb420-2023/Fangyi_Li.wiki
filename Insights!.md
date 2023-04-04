# Objectives 
- [x] This is used for storing insights during the course
- [x] Course finished

| Duration |  |
| - | - |
| Time Estimated (hr) | 3 |
| Time Taken (hr) | 5 |
| Date Started | 2023-01-11 |
| Date Completed | 2023-04-04 |

# 1. Command Cheatsheet
```
cd OneDrive\Desktop\bcb420_code
```
```
docker run -e PASSWORD=lifangy6 --rm -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2023
```
username: `rstudio` 

password: `lifangy6`
```
git config --global user.email "fangyi.li@mail.utoronto.ca"
```
```
git config --global user.name "Fangyi Li"
```

# 2. Docker
Docker is a virtual machine on top of our operating system and requires CPU virtualization, a permission that must be granted by entering **BIOS** (in Windows 10 PC).

# 3. `.bib` 
Create a `.bib` file in the same directory as the `.rmd` file. It auto-generates references for HTML.
A template for lecture notes:
```
@misc{lec1,
  author        = {Ruth Isserlin},
  title         = {BCB420 Lecture 1 Notes about Docker},
  month         = {February},
  year          = {2023},
  url           = {https://q.utoronto.ca/courses/294979/files/24086816?module_item_id=4315655}
}
```
Use google scholar to get the BibTex for a published paper!

# 4. GitHub Token
If you want to connect and upload your local files to GitHub, you need to get a GitHub token for access.
* Setting 
* Developer settings 
* Personal access tokens
* Tokens (classic)
* Generate new token 
* Generate new token (classic) 
* *Fill out the form and generate*
* *It will give you a code*
* *When trying to git push, use the original username and the given code as the password*

# 5. Download Files from GitHub
Sometimes we want to download files from the GitHub repository, but there's no `download` button. 

Here's how you could simply download any files you want from a GitHub repository:

1. Click on the file you wish to download from GitHub to open the individual file.
2. Right-click the `Raw` button at the top of the file.
3. Select `Save Link As`.
4. Choose the location on your computer where you want to save the file
5. Select `Save`.

The procedure comes from the website [GitHub Download](https://www.gitkraken.com/learn/git/github-download#:~:text=Click%20on%20the%20file%20you,the%20file%2C%20and%20select%20Save%20).

# 6. Markdown Table Generator

Trying to make a nicer answer with tables?

Feeling painful while making tables in Markdown?

Check [Tables Generator](https://www.tablesgenerator.com/markdown_tables)!

# 7. `.rnk`
A new data format for GSEA!

> The RNK file contains a single, rank ordered gene list (not gene set) in a tab-delimited text format with each gene on a new line. It is used when you have a pre-ordered ranked list that you want to analyze with GSEA.

![image](https://user-images.githubusercontent.com/90292683/227740254-3b002a62-e362-48e4-afc9-fac5c52b9aef.png)

# 8. Simple `RCy3` Tutorial

The tutorial comes from [Cytoscape Automation in R using RCy3](https://cytoscape.org/cytoscape-tutorials/presentations/bioc2018_Rcy3_intro.html#/).

For tutorial's explanation as video, check [lecture12_cytoscape_automation.mp4](https://q.utoronto.ca/courses/294979/files/24035561?module_item_id=4287898).

```{r}
BiocManager::install("RCy3")
library(Rcy3)

# List of cytoscape apps to install
installation_responses <- c()

# List of app to install
cyto_app_toinstall <- c("clustermaker2", "enrichmentmap", "autoannotate", "wordcloud", "stringapp", "aMatReader")

cytoscape_version <- unlist(strsplit( cytoscapeVersionInfo()['cytoscapeVersion'],split = "\\."))
if(length(cytoscape_version) == 3 && as.numeric(cytoscape_version[1]>=3) 
   && as.numeric(cytoscape_version[2]>=7)) {
  for(i in 1:length(cyto_app_toinstall)) {
    # Check to see if the app is installed.  Only install it if it hasn't been installed
    if(!grep(commandsGET(paste("apps status app=\"", cyto_app_toinstall[i],"\"", sep="")), 
             pattern = "status: Installed")) {
      installation_response <-commandsGET(paste("apps install app=\"", 
                                                cyto_app_toinstall[i],"\"", sep=""))
      installation_responses <- c(installation_responses,installation_response)
    } else {
      installation_responses <- c(installation_responses,"already installed")
  }
}
installation_summary <- data.frame(name = cyto_app_toinstall, 
                                     status = installation_responses)
```

```
# Make sure you are connected
RCy3::cytoscapePing()

# Confirm that Cytoscape is installed and opened
RCy3::cytoscapeVersionInfo()

# Browsing
help(package=RCy3)
RCy3::cyrestAPI() # CyREST API
RCy3::commandsAPI() # Commands API
commandsHelp("help") # Help on specific cytoscape command
```

```
# Network construction
nodes <- data.frame(id=c("node 0","node 1","node 2","node 3"),
                                   group=c("A","A","B","B"), # categorical strings
                                   score=as.integer(c(20,10,15,5)), # integers
                                   stringsAsFactors=FALSE)
edges <- data.frame(source=c("node 0","node 0","node 0","node 2"),
                                   target=c("node 1","node 2","node 3","node 3"),
                                   interaction=c("inhibits","interacts","activates","interacts"),  # optional
                                   weight=c(5.1,3.0,5.2,9.9), # numeric
                                   stringsAsFactors=FALSE)
```
<img src="https://user-images.githubusercontent.com/90292683/227820289-77b1dc7f-3f57-4be6-8bed-59e6d620f3ab.png" width="50%" height="60%">

```
# Create the network
RCy3::createNetworkFromDataFrames(nodes,edges, title="my first network", collection="DataFrame Example")
```

```
# Export an image of the network
initial_network_png_file_name <- file.path(getwd(),"230_Isserlin_RCy3_intro", "images","initial_example_network.png")

if(file.exists(initial_network_png_file_name)) {
  # Cytoscape hangs waiting for user response if file already exists.  Remove it first
  file.remove(initial_network_png_file_name)
} 

exportImage(initial_network_png_file_name, type = "png")
```
<img src="https://user-images.githubusercontent.com/90292683/227820663-318f6ea0-0e9a-4890-bddd-15ac452134c1.png" width="50%" height="60%">

# 9. ~Strikeout~

Use `~text~` to express strikeout in Markdown!

# 10. Gene Editing in Breast Cancer

Paper 1: [CRISPR/Cas9 system in breast cancer therapy: advancement, limitations and future scope](https://cancerci.biomedcentral.com/articles/10.1186/s12935-022-02654-3)

* CRISPR/Cas9 is a powerful gene editing technology that has the potential to revolutionize cancer therapy.
* The CRISPR/Cas9 system can be used to selectively target and disable genes that promote tumor growth in breast cancer cells.
* One of the main limitations of the CRISPR/Cas9 system is off-target effects, which can cause unintended mutations in non-targeted genes.
* The authors suggest that one way to minimize off-target effects is to use alternative CRISPR/Cas9 variants, such as the CRISPR/Cpf1 system, which has been shown to have lower off-target effects.
* Another limitation of the CRISPR/Cas9 system is delivery, as the system requires efficient delivery to the target cells to be effective.
* The authors suggest that viral vectors and nanoparticle-based delivery systems may be useful for delivering CRISPR/Cas9 to breast cancer cells.
* The paper also discusses some of the challenges associated with using CRISPR/Cas9 in a clinical setting, such as potential immune responses to the CRISPR/Cas9 system and the need for more rigorous safety testing.
* Despite these challenges, the authors suggest that the CRISPR/Cas9 system holds great promise for breast cancer therapy, and that further research is needed to fully understand the potential of this technology.

Paper 2: [New insights on CRISPR/Cas9-based therapy for breast Cancer](https://genesenvironment.biomedcentral.com/articles/10.1186/s41021-021-00188-0)

* The CRISPR/Cas9 system can be used to specifically target and edit genes involved in breast cancer development, such as oncogenes and tumor suppressor genes.
* The paper discusses different methods of delivering the CRISPR/Cas9 system to breast cancer cells, including viral vectors, nanoparticles, and electroporation.
* One of the challenges of using the CRISPR/Cas9 system for breast cancer therapy is off-target effects, which can cause unintended mutations in non-targeted genes. The authors suggest using improved Cas9 enzymes and optimizing guide RNA design to reduce off-target effects.
* The paper also discusses the potential of using CRISPR/Cas9 to sensitize breast cancer cells to chemotherapy and radiation therapy, as well as the potential of combining CRISPR/Cas9 with other gene therapy approaches.
* The authors highlight the need for further research on the safety and efficacy of CRISPR/Cas9-based therapy for breast cancer, as well as the importance of developing efficient delivery systems and minimizing off-target effects.
* The paper also discusses the potential ethical and societal implications of using gene editing technologies like CRISPR/Cas9 for cancer therapy.
* Overall, the authors conclude that CRISPR/Cas9-based therapy holds great promise for breast cancer treatment and could potentially lead to more targeted and effective therapies in the future.

# 11. Breast Cancer Statistics

[Website for Breast Cancer Statistics](https://www.cdc.gov/cancer/breast/statistics/index.htm)

Rate of New Cancers in the United States, 2019:

<img src="https://user-images.githubusercontent.com/90292683/229926229-0c19e651-e9de-4876-b0cc-41565232ea35.png" width="50%" height="60%">

Annual Rates of New Cancers, 1999-2019: 

<img src="https://user-images.githubusercontent.com/90292683/229926662-3f91fccb-8352-4690-bd11-dc6ecc704ad5.png" width="50%" height="60%">

# Conclusion
It's been a good journey.

# References
* Centers for Disease Control and Prevention. (2022, June 6). Breast cancer statistics. Centers for Disease Control and Prevention. Retrieved April 4, 2023, from https://www.cdc.gov/cancer/breast/statistics/index.htm 
* Data formats. GeneSetEnrichmentAnalysisWiki RSS. (n.d.). Retrieved March 25, 2023, from https://software.broadinstitute.org/cancer/software/gsea/wiki/index.php/Data_formats 
* GitKraken. (2022, November 14). GitHub download: How to download from github: Repos, folders, &amp; files. GitKraken. Retrieved March 21, 2023, from https://www.gitkraken.com/learn/git/github-download#:~:text=Click%20on%20the%20file%20you,the%20file%2C%20and%20select%20Save%20. 
* Isserlin, Ruth. 2023. “BCB420 Lecture 7 Notes about RMarkdown.” https://q.utoronto.ca/courses/294979/files/24035549?module_item_id=4448907.
* Isserlin, Ruth. 2023. “BCB420 Lecture 12 Notes about Cytoscape Automation.” https://q.utoronto.ca/courses/294979/files/24035561?module_item_id=4287898.
* Karn, V., Sandhya, S., Hsu, W. et al. CRISPR/Cas9 system in breast cancer therapy: advancement, limitations and future scope. Cancer Cell Int 22, 234 (2022). https://doi.org/10.1186/s12935-022-02654-3
* Sabit, H., Abdel-Ghany, S., Tombuloglu, H. et al. New insights on CRISPR/Cas9-based therapy for breast Cancer. Genes and Environ 43, 15 (2021). https://doi.org/10.1186/s41021-021-00188-0
* Tables generator. (n.d.). Retrieved March 21, 2023, from https://www.tablesgenerator.com/ 