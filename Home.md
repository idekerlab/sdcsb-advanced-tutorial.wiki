![](http://sdcsb.ucsd.edu/wp-content/themes/sdcsb_theme/images/sdcsb_logo.png)

# Welcome to SDCSB Cytoscape Advanced Tutorial
### 4/17/2015 (Friday) 1:30PM - 3:00PM

This is an introduction page for the [SDCSB Cytoscape Advanced Tutorial](http://sdcsb.ucsd.edu/cytoscape-and-network-analysis-workshop/).

### [Please visit here to register](https://www.eventbrite.com/e/cytoscape-and-network-analysis-workshop-tickets-16257260905)

----

![](http://cl.ly/aPle/jupyter-sample1.png)

## Target Audience
This tutorial is a shorter version of [advanced Cytoscape workshop at VIZBI 2015](https://github.com/idekerlab/vizbi-2015).  __The goal of this course is learning how to use Cytoscape from external tool such as [IPython Notebook](http://ipython.org/notebook.html) to make your data visualization workflow reproducible__.  If you have some experience with Cytoscape, and are interested in driving Cytoscape from external tools or scripts, this is the right course for you.

### Topics

![](http://cl.ly/XohP/logo300.png)

![](http://ipython.org/_static/IPy_header.png)

* Learn how to use _snapshot_ of data visualization workspace with [Docker](https://www.docker.com/)
* Understand fundamentals of language-agnostic RESTful API for Cytoscape ([cyREST](http://apps.cytoscape.org/apps/cyrest))
* Drive Cytoscape from [IPython Notebook](http://ipython.org/notebook.html)

### Prerequisites
* Some experience with Cytoscape
* Basic Python
    * Just basics, such as built-in data types, conditional statements and loops.
    * __We will use Python as an example programming language to control Cytoscape, but most of the concepts are universal, i.e. language-agnostic__.

### System Requirements
### IMPORTANT: You should install all of the required software BEFORE the meeting.  If you have any problem to install those, please send me an email (kono ucsd edu).  

* Mac OS X Mavericks or newer
* Windows 7 or 8 (64 bit version ONLY)
* Ubuntu (14.x highly recommended)

### Required Software
__Please install ALL of the following before the session__
 
#### Installing Cytoscape (5 minutes)
Installing Cytoscape is very straightforward.  You just need to install Java and then Cytoscape.
 
* [Latest version of Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* [Cytoscape 3.2.1](http://www.cytoscape.org/download.php)

Simply double-click the installers and follow the instructions.

#### Cytoscape Apps (1 minute)
There is only one required ___App___ (formerly called Plugins) for this tutorial:

    * [cyREST](http://apps.cytoscape.org/apps/cyrest)

##### How to Install cyREST
1. Start Cytoscape 3.2.1
1. Open web browser
1. Visit [this page](http://apps.cytoscape.org/apps/cyrest)
1. Click ___Install___ button

![](http://cl.ly/aHfT/cyrest_install.png)

Note: Currently, we have an issue to install latest version of cyREST from __App Manager__.  To install the latest one, please use the _Install_ button on the App Store page. 

#### Create GitHub Account (10 minutes)
(__You can skip this section if you already have one__.)

The entire course materials will be uploaded to this repository.  This means you need a GitHub account to ___fork___ it.

* [Signing up for a new GitHub account](https://help.github.com/articles/signing-up-for-a-new-github-account/)

GitHub has a great collection of documents for users.  Please visit their help page if you have problems.

* [GitHub help](https://help.github.com/categories/setup/)
 
#### Installing Git (3 minutes)
You need git to clone the forked repository.

* [Installing Git](http://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

#### Installing Docker (10 minutes)

## Important: If you cannot run the following command on your machine after installing Docker, please contact me as soon as possible:

```
docker run -d -p 80:8888 -v $PWD:/notebooks -e "PASSWORD=you_can_use_your_own_pw" -e "USE_HTTP=1" idekerlab/vizbi-2015
```

(You can use your own password)

__Please read the [Homework section in this page](https://github.com/idekerlab/cyREST/wiki/VIZBI-2015-Tutorial) to install Docker__.  For Mac users, here is a step-by-step instruction:

* [Installing Docker (for Mac users)](Install-Docker)

For Windows and Linux, installation should be straightforward (I think...)

## Docker FAQ

### 0. First of all, why do I need to install Docker?
__We use Docker for this tutorial to use identical data analysis/visualization environment for everyone__.  This means you can build your own environment if you are an experienced Python user.  You can create same IPython Notebook server using __virtualenv__.  If you prefer building data analysis environment directly on your machine, you can install the software one by one manually by reading contents of this file (and its parent):

* [Dockerfile for this tutorial](https://github.com/idekerlab/vizbi-2015/blob/master/Dockerfile)

You need to install about 20 python packages though...

### 1. Cannot Start Docker (for Mac users)
* Make sure you have installed Docker/boot2docker
* Have you exported required environment variables?
  * Type ```boot2docker shellinit``` to display those

* Follow this instruction to make sure you have not skipped any important steps:
  * [Install Docker](Install-Docker)

### 2. Re-create boot2docker VM
If you get some random errors related to boot2docker, try the following to create new VM

```bash
~/prog/git/sdcsb-advanced-tutorial (master ✔) ᐅ boot2docker stop
~/prog/git/sdcsb-advanced-tutorial (master ✔) ᐅ boot2docker delete
~/prog/git/sdcsb-advanced-tutorial (master ✔) ᐅ boot2docker init
~/prog/git/sdcsb-advanced-tutorial (master ✔) ᐅ boot2docker up
Waiting for VM and Docker daemon to start...
......................ooooooooooooooooooo
Started.
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/ca.pem
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/cert.pem
Writing /Users/kono/.boot2docker/certs/boot2docker-vm/key.pem

To connect the Docker client to the Docker daemon, please set:
    export DOCKER_HOST=tcp://192.168.59.103:2376
    export DOCKER_CERT_PATH=/Users/kono/.boot2docker/certs/boot2docker-vm
    export DOCKER_TLS_VERIFY=1

~/prog/git/sdcsb-advanced-tutorial (master ✔) ᐅ boot2docker status
running
```

### 3. My machine is running the notebook server on Docker, but I cannot access it

If you are a Mac or Windows user, you are running Docker on boot2docker virtual machine.  To access it, you need to use the VM's IP address.  You can get it by typing the following command:

```bash
~  ᐅ boot2docker ip
192.168.59.103
``` 


## Fork and Clone Repository
If you know how to fork and clone repositories, please do so!  (but don't worry if you don't know how to do it.  I'll show you how in the workshop.)