# Objectives
- [x] Create my own Docker image
- [x] Add libraries
- [x] Create a container
- [x] Finish 4 tasks provided in Quercus
- [x] Push files to GitHub
- [x] Finish journal
- [x] Finish **Homework 1 - Docker** by 1pm 2023-01-13
 
| Duration |  |
| - | - |
| Time Estimated (hr) | 1 |
| Time Taken (hr) | 3 |
| Date Started | 2023-01-11 |
| Date Completed | 2023-01-13 |

# 1 Docker Procedure
1. Open my `bcb420_code` folder.

2. Create a new folder called `HW1_Docker`.

3. Use `touch Dockerfile` in Windows PowerShell, or create a plain text file and name it `Dockerfile`.

4. Write the `Dockerfile` to specify the base and install packages:
```
# Docker inheritance
FROM risserlin/bcb420-base-image:winter2023

# Install DESeq2 package
RUN R -e 'BiocManager::install(c("DESeq2"))'

# Install pheatmap package
RUN R -e "install.packages(c('pheatmap'), dependencies=TRUE, repos='http://cran.rstudio.com/')"
```
5. Open a Windows PowerShell and use the `cd` command to navigate to the directory:
```
cd OneDrive\Desktop\bcb420_code\HW1_Docker
```

6. Since it is already in the current directory, we can use `.` to represent the current directory. Build the container:
```
docker build .
```

7. The image is built with code `sha256:feabe0155578da85daec24d3fc7a0056e72a8732ffd374d9f5f922b45f53a3f3`. Run the image in Windows PowerShell:
```
docker run -e PASSWORD=lifangy6 --rm -v ${PWD}:/home/rstudio/projects -p 8787:8787 sha256:feabe0155578da85daec24d3fc7a0056e72a8732ffd374d9f5f922b45f53a3f3
```

8. Open a browser and go to `localhost:8787`

9. Enter credentials username: `rstudio` and password: `lifangy6`.

10. Create a new R Markdown file called `hw1_docker.rmd` and finish the tasks. Check the code section for the actual coding.

11. Push to GitHub.

# 2 Cheatsheet for Future
```
cd OneDrive\Desktop\bcb420_code
```
```
docker run -e PASSWORD=lifangy6 --rm -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2023
```
username: `rstudio` and password: `lifangy6`.
```
git config --global user.email "fangyi.li@mail.utoronto.ca"
```
```
git config --global user.name "Fangyi Li"
```

# Conclusion
The homework prepares me to use Docker in future assignments. I also create a command cheatsheet to run Docker in the future. No more need to type them out!

# References
* Download Docker Desktop. Docker. (2023, January 23). Retrieved January 11, 2023, from https://www.docker.com/products/docker-desktop/ 
* Isserlin, Ruth. 2023a. “BCB420 Lecture 1 Notes about Docker.” https://q.utoronto.ca/courses/294979/files/24086816?module_item_id=4315655.
* Steipe, B. (n.d.). BCB420 - Computational System Biology. R - Basics. Retrieved January 11, 2023, from https://bcb420-2023.github.io/R_basics/ 