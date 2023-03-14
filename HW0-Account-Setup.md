# Objectives
- [x] Setup GitHub for the course 
- [x] Learn about Docker (recordings, slides, notes)
- [x] Setup Docker on my computer
- [x] Finish **Assignment - Account Set up** by 1pm 2023-01-13
 
| Duration |  |
| - | - |
| Time Estimated (hr) | 1 |
| Time Taken (hr) | 7 |
| Date Started | 2023-01-11 |
| Date Completed | 2023-02-07 |

# 1 GitHub Setup Procedure
1. Submit issue in the Student Wiki repo with GitHub name
1. Set up my Student Wiki Page in the new added repo.
1. Start my course journal on my repo wiki.

# 2 Introduction to Docker

## 2.1 Vocabulary
* _Docker_ is a container platform similar to the virtual machine but better.
* _Container_ is an instance of an image. There can be multiple containers derived from the same image. If you need to update it, simply rebuild the image and relaunch a new container.
* _Image_ is the container blueprint. It contains everything the container needs to run.
* _Dockerfile_ is a description of everything that is needed for the image and a set of commands to create the image.

## 2.2 Pros of Docker for Bioinformatics 
* Allows you to create environments to run bioinformatics pipelines. 
* Create a consistent environment to use for your pipelines.  
* Test modifications to the pipeline **without disrupting your current set** up. 

## 2.3 Dockefile Commands
| Command Name | Usage |
| - | - |
| `FROM` | Which operating system to start from. What is your base. |
| `RUN` | execute a given command |
| `COPY` | copy local files into the new container |
| `CMD` | to specify default parameters for the container |
| `ENTRYPOINT` | specify scripts to be run at image creation |

## 2.4 Docker Basics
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

* Port Forwarding
  * `-p 8787:8787`
  * By default the container is self-contained, with no communication with the host or any other containers.
  * In order to open communication you can map a port in the container to the host.
  * To access the container:
    * Open a browser and go to `localhost:8787`

* Image Association
  * `risserlin/bcb420-base-image:winter2023`
  * The command will first look to see if the image is already in your set of images associated with your docker. It will then look for the image on the docker hub.

# 3 Docker Setup Procedure
1. Download and install [Docker](https://www.docker.com/products/docker-desktop/). Follow the [R Refresher - 2.8 Install Docker](https://bcb420-2023.github.io/R_basics/r-install.html#r_docker) procedure.
2. Open a Windows PowerShell and use the `cd` command to navigate to the directory where I plan on keeping all my code
3. Run the following command (for Windows):
  ```
  docker run -e PASSWORD=changeit --rm -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2023
  ```
**It Looks like having errors that the Docker is not running**
```
docker: error during connect: This error may indicate that the docker daemon is not running.: Post "http://%2F%2F.%2Fpipe%2Fdocker_engine/v1.24/containers/create": open //./pipe/docker_engine: The system cannot find the file specified.
See 'docker run --help'.
```
**Realize the problem might be that Docker is stuck on _Engine starting_ mode forever**

**Troubleshooting Tried (Windows 10):**
* Tried OverStackflow's answer [Docker cannot start on Windows](https://stackoverflow.com/questions/40459280/docker-cannot-start-on-windows). Did not work. Docker's mode changed to _Engine running_ and said `Unable to calculate image disk size`. Tried the sample code again, but the error became `docker: Error response from daemon: open \\.\pipe\docker_engine_windows: The system cannot find the file specified.`.
* Tried OverStackflow's answer [Error response from daemon: open \\.\pipe\docker_engine_linux: The system cannot find the file specified](https://stackoverflow.com/questions/63330590/error-response-from-daemon-open-pipe-docker-engine-linux-the-system-cannot) to restart Docker and retried the sample code. Did not work. Still got the same error above.
* Tried OverStackflow's answer [Docker forever in "Docker is starting.." at Windows task](https://stackoverflow.com/questions/43041331/docker-forever-in-docker-is-starting-at-windows-task). Did not work.
* Tried both [Install Linux on Windows with WSL](https://learn.microsoft.com/en-us/windows/wsl/install#step-4---download-the-linux-kernel-update-package) and [Manual installation steps for older versions of WSL](https://learn.microsoft.com/en-us/windows/wsl/install-manual#step-3---enable-virtual-machine-feature). Did not work.
* Tried reinstalling Docker Desktop. Did not work.

**Solution (for Windows 10 & AMD CPU):**
* Download Docker and _uncheck_ the recommended version
* Open Docker and get ["Hardware assisted virtualization and data execution protection must be enabled in the BIOS"](https://stackoverflow.com/questions/39684974/docker-for-windows-error-hardware-assisted-virtualization-and-data-execution-p) message
* Enter UEFI BIOS Utility system setting -> Advanced -> CPU Configuration -> Enable SVM Mode (for virtualization)
* Restart the computer and go on step 3

4. Open a browser and go to `localhost:8787`
5. Enter credentials `username: rstudio` and `password: changeit`
6. Test by creating a test file under the project directory

# Conclusion
Finished installing Docker on my end and ready to start the course.

# Reference
* Craigloewen-Msft. (n.d.). Install WSL. Install WSL | Microsoft Learn. Retrieved January 11, 2023, from https://learn.microsoft.com/en-us/windows/wsl/install#step-4---download-the-linux-kernel-update-package 
* Craigloewen-Msft. (n.d.). Manual installation steps for older versions of WSL. Microsoft Learn. Retrieved January 11, 2023, from https://learn.microsoft.com/en-us/windows/wsl/install-manual#step-3---enable-virtual-machine-feature 
* davidlee, Mohammad Amin, Stokely, Thechickenmoo, Alvi, VonC, ontherocks, Danilo Rodrigues, andicolortoo, Carlos Rafael Ramirez, Grigory Bogush, piatkosia, devendra, navule, Sergei, Isaac Vidrine, Mariusz, A A, Orkhan M., … Karam Eqhash. (1964, March 1). Docker forever in "Docker is starting.." at Windows Task. Stack Overflow. Retrieved January 11, 2023, from https://stackoverflow.com/questions/43041331/docker-forever-in-docker-is-starting-at-windows-task 
* Download Docker Desktop. Docker. (2023, January 23). Retrieved January 11, 2023, from https://www.docker.com/products/docker-desktop/ 
* Jim, veben, Pradeep Sanjeewa, Jdoe, javasenior, Hanamant Jadhav, Thinh Turbo, Manuel Larrota, MayankGaur, RLD, ayunami2000, naveen dahiyanaveen, ivangretsky, RahulG, Prabhat Maurya, mabdullahse, raven404, Prasanth Louis, cela, … Karobwe. (1963, October 1). Docker cannot start on windows. Stack Overflow. Retrieved January 11, 2023, from https://stackoverflow.com/questions/40459280/docker-cannot-start-on-windows 
* Julien, Silverstorm, Lavekush Agrawal, EdwinN1337, Ali Yıldızöz, Marc, Yahya Hussein, Forrest Murray, piyush gautam, Vamshi Krishna, friism, Rizwan, Mounir bkr, aph5, H35am, MGreenfield, steven, Poly Hamza, DINA TAKLIT, … Mushfiqur Rahman. (1963, September 1). Docker for windows error: "hardware assisted virtualization and data execution protection must be enabled in the BIOS". Stack Overflow. Retrieved January 11, 2023, from https://stackoverflow.com/questions/39684974/docker-for-windows-error-hardware-assisted-virtualization-and-data-execution-p 
* Satapathy, S., Sangita Satapathy, JanBrus, Dhruv Mehta, questionto42, Chandrika DS, supernova, Michiel Pater, Tata E, user15751305, khaled abdalmoaty, Gosha Dolganov, Hassan Shamshir, Kartik Malik, Nikita Koksharov, Bill Jameson, Kiran Maharjan, Furki4_4, Pouria Saleh, … duraisaravnan. (1967, July 1). Error response from daemon: Open \\.\pipe\docker_engine_linux: The system cannot find the file specified. Stack Overflow. Retrieved January 11, 2023, from https://stackoverflow.com/questions/63330590/error-response-from-daemon-open-pipe-docker-engine-linux-the-system-cannot 
* Steipe, B. (n.d.). BCB420 - Computational System Biology. R - Basics. Retrieved January 11, 2023, from https://bcb420-2023.github.io/R_basics/ 