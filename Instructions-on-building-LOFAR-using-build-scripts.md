# Instructions on building the LOFAR software using a build script
The code in this repository has been written so that one can create both a docker container running the LOFAR software in a given Linux distribution, and to create a build script for a given operating system. This page we cover the building of the software using a build script. For build scripts, see [[Instructions on building LOFAR R&D docker containers]]

## Checking out the repository
The first step is to check out the repository using the following git command:

`git clone https://github.com/lofar-astron/lofar-profiling`.

## Create the build script
In the base directory of the repository (called lofar-profiling if you checked it out as above) you find several directories. To get to the directory of the operating system you want a build script for:    
1. Go to the directory that indicate the package management filetype that corresponds to your operating system (currently deb and rpm).     
2. Go to the directory corresponding to the name of the operating system in which you will find a directory with the version number. So if, for example, you would like to create a build script for ubuntu 14.04 (which is the only operating system supported by ASTRON software support) do:

`cd deb/ubuntu/14.04`.

In this directory type

`make script`,

which will generate an install script called _deploy.sh_. Please note that this system has been designed to create an install script that can be used on a bare system. This means that first of all the script will try to install a lot of packages that most probably are already present on the system. It will also assume that you start as root, want to create a user called lofar and continue the build from there. *Please adapt the script to your needs before executing it.* It may especially be wise to check and adapt the _INSTALLDIR_ environment variable. Also you may notice that some things are done several times (like updating the package cache). This has to do with the fact that we use the same scripts for building Docker containers and to create deploy scripts. This causes some overhead, although the install itself is still the most time-consuming process If you are ready, just source the script by typing

`source deploy.sh`

Everything will be installed in the folder _${INSTALLDIR}_. To test whether the install actually went fine you are advised to execute the integrationtests of casacore and lofar (if you use an rpm-based system, you can also execute the tests in log4cplus). To do so, execute the following commands (assuming that _${INSTALLDIR}_ is set to the same directory as in the deploy script

`cd ${INSTALLDIR}/casacore/build`

`make test`

`cd ${INSTALLDIR}/lofar/build/gnu_opt`

`make test`

(_rpm based systems:_)

`cd ${INSTALLDIR}/log4cplus/build/gnu_opt`

Please be aware that for the lofar tests it is assumed that your machine runs an ssh server and that you can log in to it using your user name without using a password (i.e. using public/private keys). For the tests for casacore, you should not be logged in as root or several tests will fail.



