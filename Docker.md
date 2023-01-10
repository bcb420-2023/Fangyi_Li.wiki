# Tasks
* Create your own Docker image built from the course base docker image [bcb420-base-imag Links to an external site.](https://q.utoronto.ca/(https//hub.docker.com/repository/docker/risserlin/bcb420-base-image).
* Add additional libraries to the image:
  * [DESeq2Links](https://bioconductor.org/packages/release/bioc/html/DESeq2.html)
  * [pheatmapLinks](https://cran.r-project.org/web/packages/pheatmap/pheatmap.pdf)
* Create a container with your Docker image
* Use your image to create a basic RNotebook that does the following-
  * create a 5 by 10 matrix of random integers
  * define column names as cond1, cond2, cond3, cond4, cond5, ctrl1, ctrl2, ctrl3, ctrl4, ctrl5
  * define row names as gene1, gene2, gene3 ...
  * Compute the fold change for each gene.
* Push your Docker file and your basic RNotebook to your github repo
* Log your progress in your journal


