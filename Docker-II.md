## Table of Contents
- [Objectives](#objectives)
  * [Duration](#duration)
- [1 Introduction to Docker](#1-introduction-to-docker)
  * [Vocabulary](#vocabulary)
  * [Pros of Docker for Bioinformatics](#pros-of-docker-for-bioinformatics)
  * [Dockefile Commands](#dockefile-commands)
  * [Volumes](#volumes)
- [References](#references)

# Objectives 
## Duration
Initial estimate: 1 hr <br>
Hours took: <br>
Start date: <br>
Finish date: <br>

# 1 Introduction to Docker
[Link to download and install Docker](https://www.docker.com/products/docker-desktop/)

## 1.1 Vocabulary
* _Docker_ is a container platform similar to the virtual machine but better.
* _Container_ is an instance of an image. There can be multiple containers derived from the same image. If you need to update it, simply rebuild the image and relaunch a new container.
* _Image_ is the container blueprint. It contains everything the container needs to run.
* _Dockerfile_ is a description of everything that is needed for the image and a set of commands to create the image.

## 1.2 Pros of Docker for Bioinformatics 
* Allows you to create environments to run bioinformatics pipelines. 
* Create a consistent environment to use for your pipelines.  
* Test modifications to the pipeline **without disrupting your current set** up. 

## 1.3 Dockefile Commands
| Command Name | Usage |
| --- | ----------- |
| `FROM` | Which operating system to start from. What is your base. |
| `RUN` | execute a given command |
| `COPY` | copy local files into the new container |
| `CMD` | to specify default parameters for the container |
| `ENTRYPOINT` | specify scripts to be run at image creation |

## 1.4 Docker Basics
Example code:
```
docker run -e PASSWORD=changeit
    -v "$(pwd)":/home/rstudio/projects
    -p 8787:8787
    risserlin/bcb420-base-image:winter2023
```
* Environment
  * `-e PASSWORD=changeit`
  * The `-e` parameter specifies an environment variable that is handed to the container when it is created.
  * In this case, it is an environment variable defined in the Rocker base docker that our docker is based on.
  * When logging into Rstudio instance based on Rocker use:
    * `USERNAME`: rstudio
    * `PASSWORD`: whatever you defined in your docker run command. In the example, run command the password would be `changeit`

* Volumes
  * `-v "$(pwd)":/home/rstudio/projects`
  * Files written to a directory on the container will not remain on the container once it has been stopped.
  * But keeping files between runs and sharing information between containers is very useful.
  * Volumes offer a mechanisms to store results from a container. Mapping a drive from the host machine to a drive on the container. Files written to the mapped drive on the container will persist on the host machine.
  * Volumes are defined at runtime when the container is initially created.

* Image Association
  * `risserlin/bcb420-base-image:winter2023`

# References