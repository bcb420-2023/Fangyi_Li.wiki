# Objectives 
- [x] This is used for storing insights during the course
- [ ] Course finished

| Duration |  |
| - | - |
| Time Estimated (hr) | 3 |
| Time Taken (hr) | 1 |
| Date Started | 2023-01-11 |
| Date Completed | 2023-xx-xx |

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

# 7. `.rnk` File
A new data format for GSEA!

> The RNK file contains a single, rank ordered gene list (not gene set) in a tab-delimited text format with each gene on a new line. It is used when you have a pre-ordered ranked list that you want to analyze with GSEA.

![image](https://user-images.githubusercontent.com/90292683/227740254-3b002a62-e362-48e4-afc9-fac5c52b9aef.png)


# Conclusion
It's been a good journey.

# References
* Data formats. GeneSetEnrichmentAnalysisWiki RSS. (n.d.). Retrieved March 25, 2023, from https://software.broadinstitute.org/cancer/software/gsea/wiki/index.php/Data_formats 
* GitKraken. (2022, November 14). GitHub download: How to download from github: Repos, folders, &amp; files. GitKraken. Retrieved March 21, 2023, from https://www.gitkraken.com/learn/git/github-download#:~:text=Click%20on%20the%20file%20you,the%20file%2C%20and%20select%20Save%20. 
* Isserlin, Ruth. 2023. “BCB420 Lecture 7 Notes about RMarkdown.” https://q.utoronto.ca/courses/294979/files/24035549?module_item_id=4448907.
* Tables generator. (n.d.). Retrieved March 21, 2023, from https://www.tablesgenerator.com/ 