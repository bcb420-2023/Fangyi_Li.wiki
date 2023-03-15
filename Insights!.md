# Objectives 
This is used for storing insights during the course.

| Duration |  |
| - | - |
| Time Estimated (hr) | 3 |
| Time Taken (hr) | 0.75 |
| Date Started | 2023-01-11 |
| Date Completed | 2023-xx-xx |

# Headers
# Command Cheatsheet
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

# Docker
Docker is a virtual machine on top of our operating system and requires CPU virtualization, a permission that must be granted by entering BIOS.

# `.bib` 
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

# GitHub Token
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

# Conclusion

# References
* Isserlin, Ruth. 2023. “BCB420 Lecture 7 Notes about RMarkdown.” https://q.utoronto.ca/courses/294979/files/24035549?module_item_id=4448907.