# Instructions on building the LOFAR software using a build script
One can create both a docker container running the LOFAR software in a given Linux distribution, or one create a build script for a specific operating system. This page covers the latter. For building docker containers, see [[Instructions on building LOFAR R&D docker containers]].

## Checking out the repository
First, check out the repository using the following command:

`git clone https://github.com/lofar-astron/lofar-deploy`.

## Create the build script
In the base directory of the repository (called *lofar-profiling*, if you checked it out as above) you find several directories. To create a build script for the operating system you want and install the LOFAR software:    
1. Go to the directory that indicate the package management filetype that corresponds to your operating system (currently deb and rpm).     
2. Go to the directory corresponding to the name of the operating system in which you find a directory with the version number. For example, if you would like to create a build script for ubuntu 14.04 (which is the only operating system supported by ASTRON software support) do:

`cd src/deb/ubuntu/14.04`.

In this directory type

`make script`,

which generates an install script called _deploy.sh_ in the directory `build`.   

Note: this system has been designed to create an install script that can be used on a bare system. Thus, the script tries to install packages that are (most probably) already present on the system. It also assumes that you start as root, wants to create a user called *lofar*, and continues the build from there. *Please adapt the script to your needs before executing it!* It may especially be wise to adapt the _INSTALLDIR_ environment variable.     
Also, as we use the same scripts for building Docker containers and to create deploy scripts, you may notice that some things are done several times (like updating the package cache). This causes some overhead, although the install itself is still the most time-consuming process.    
3. Source the script by typing

`source deploy.sh`

Everything will be installed in the folder _${INSTALLDIR}_.     
4. To test whether the install actually went fine, you are advised to execute the integration tests of *casacore* and *lofar* (if you use an rpm-based system, you can also execute the tests in *log4cplus*). To do so, execute the following commands (assuming that _${INSTALLDIR}_ is set to the same directory as in the deploy script)

`cd ${INSTALLDIR}/casacore/build`

`make test`

`cd ${INSTALLDIR}/lofar/build/gnu_opt`

`make test`

(_rpm based systems:_)

`cd ${INSTALLDIR}/log4cplus/build/gnu_opt`

Note: The lofar tests assume that your machine runs an ssh server and that you can log into it using your user name without using a password (i.e. using public/private keys). For casacore tests, you should not be logged in as root or several tests will fail.



