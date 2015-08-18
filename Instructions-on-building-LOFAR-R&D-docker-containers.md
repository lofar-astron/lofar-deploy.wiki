# Instructions on building the LOFAR R&D docker containers
The code in this repository has been written so that one can create both a docker container running the LOFAR software in a given Linux distribution, and to create a build script for a given operating system. This page we cover the building of Docker containers. For build scripts, see [[Instructions on building LOFAR using build scripts]]

## Checking out the repository
The first step is to check out the repository using the following git command:

`git clone https://github.com/lofar-astron/lofar-profiling`.

## Create the build script
In the base directory of the repository (called lofar-profiling if you checked it out as above) you will find several directories. To get to the directory of the operating system you want to create a Docker conainer fort for, first go to the directory that indicate the package management filetype that corresponds to the operating system for which you ant to create the Docker container (currently deb and rpm). Then, go to the directory corresponding to the name of the operating system in which you will find a directory with the version number. So if for example you would like to create a Docker container for ubuntu 14.04 (which is the only operating system supported by ASTRON software support) do:

`cd deb/ubuntu/14.04`.

In this directory type:

`make build`.

A Dockerfile will be created and if Docker is installed correctly on your system, the building of the image will immediately start. The container that will be built will be called _lofar-OS-VERSION_ where OS should be substituted by the name of the Linux distribution in lower case (in our example _ubuntu_) and VERSION should be substituted by the distribution version number (in our case _14.04_).

## Using the container
It goes far beyond the scope of this document to give an extensive overview of the ways you can run a Docker container. For this we refer to the [Docker documentation](https://docs.docker.com/userguide/usingdocker/). Here we will give a few basic examples to get started.

To start a contained using on the image that was just created, type:

`docker run -it lofar-OS-VERSION /bin/bash`
(please see above for the substitutions of the OS and VERSION parameter). 

A terminal will start. The lofar software will be installed in /home/lofar/opt/lofar directory. To run the tools, first source the _lofarinit.sh_ file in this directory. Now you are ready to go.

It may be handy to map a folder of the machine on which you run Docker (the host) to the container so that you don't have to copy data in and out of the container. This can be attained using the -v flag, in the following way

`docker run -v/scratch/mygreatdata:/local -it lofar-OS-VERSION /bin/bash`

In this example, the folder _/scratch/mygreatdata_ on the host will mapped inside the Docker container at _/local_. Please note that since the Docker container shares the Linux kernel with the host operating system, user management is a bit complex and conflicts of ownership may arise because the user id of the user inside the docker container may not correspond to the user id of the user (or any user for that matter) on the host. To partly circumvent this, the user _lofar_ in the Docker container has been created by using the user id of the user who built the container. Any file created in the shared directory will therefore be owned by the user who originally built the container (unless of course, you change the user id by hand later on).