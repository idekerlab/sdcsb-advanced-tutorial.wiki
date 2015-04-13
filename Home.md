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

#### Required Software
__Important: before the tutorial session, please install the following software__
 
* [Latest version of Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* [Cytoscape 3.2.1](http://www.cytoscape.org/download.php)

These are easy to install.  Simply double-click the installers and follow instructions.

* Cytoscape Apps:
    * [cyREST](http://apps.cytoscape.org/apps/cyrest)

##### How to Install cyREST
1. Start Cytoscape 3.2.1
1. Open web browser
1. Visit [this page](http://apps.cytoscape.org/apps/cyrest)
1. Click ___Install___ button

![](http://cl.ly/aHfT/cyrest_install.png)

Note: Currently, we have an issue to install latest version of cyREST from __App Manager__.  To install the latest one, please use the _Install_ button on the App Store page. 

#### Command Line Tools
* Docker
* Git

__Please read the [Homework section in this page](https://github.com/idekerlab/cyREST/wiki/VIZBI-2015-Tutorial) to install these software packages__.

## Docker FAQ
### Cannot Start Docker (for Mac users)
* Make sure you have installed Docker/boot2docker
* Have you exported required environment variables?
  * Type ```boot2docker shellinit``` to display those

* Follow this instruction to make sure you have not skipped any important steps:
  * [Install Docker](Install-Docker)
