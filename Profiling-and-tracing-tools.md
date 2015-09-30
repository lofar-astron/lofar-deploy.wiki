# Reading

* David Flater - Configuration of profiling tools for C/C++ applications under 64-bit Linux (2013); url: http://nvlpubs.nist.gov/nistpubs/TechnicalNotes/NIST.TN.1790.pdf    
Update: oprofile spurious recusion bug has been solved; gcc 4.8 uses DWARF-4 by default and I am not sure if this has any consequences. 

* Jeff Layton - Profiling Is the Key to Survival; url: http://www.admin-magazine.com/HPC/Articles/Profiling-Is-the-Key-to-Survival

* Problems profiling OpenMP code: http://www.compunity.org/futures/omp-api.html and http://www.cs.rice.edu/~johnmc/papers/HPCToolkit-OpenMP-ICS-2013.pdf

# General

## Compiler options 

### gcc

See https://github.com/jrfonseca/gprof2dot: 
Use 
* -g : produce debugging information
* -fno-omit-frame-pointer : use the frame pointer (frame pointer usage is disabled by default in some architectures like x86_64 and for some optimization levels; it is impossible to walk the call stack without it)

Additionally, use pass these options to disable those particular optimizations:
* -fno-inline-functions : do not inline functions into their parents (otherwise the time spent on these functions will be attributed to the caller)
* -fno-inline-functions-called-once : similar to above
* -fno-optimize-sibling-calls : do not optimize sibling and tail recursive calls (otherwise tail calls may be attributed to the parent function)

If the granularity is still too low, you may pass these options to achieve finer granularity:

* -fno-default-inline : do not make member functions inline by default merely because they are defined inside the class scope
* -fno-inline : do not pay attention to the inline keyword Note however that with these last options the timings of functions called many times will be distorted due to the function call overhead. This is particularly true for typical C++ code which expects that these optimizations to be done for decent performance.

### intel
https://software.intel.com/en-us/articles/compiler-switches-for-intel-vtune-amplifier-xe-for-linux

# Miscellaneous 

## Test suite:    
http://www.nist.gov/itl/ssd/cs/software-performance.cfm

## Settings:    
'$ echo 0 > /proc/sys/kernel/kptr_restrict'   
'$ echo -1 > /proc/sys/kernel/perf_event_paranoid' for rights for perf_events.    
'$ echo 0 > /proc/sys/kernel/perf_cpu_time_max_percent' for throttling problem. See README of test suite http://www.nist.gov/itl/ssd/cs/software-performance.cfm.  

## Debug symbols 



# perf

## Installation 
### CentOS 7:   
$ yum -y install perf

# pmu-utils

"Collection of tools for profile collection and performance analysis on Intel CPUs on top of Linux perf."

## Installation 
$ git clone https://github.com/andikleen/pmu-tools.git


## Installation 
$ git clone https://github.com/andikleen/pmu-tools.git

(1) Run "event_download.py"
(2) $ export PATH=path/to/pmu-tools:$PATH

## Usage

$ ocperf.py list    
(list all events: perf events and architecture specific)

## Usage examples

### Track event over time: 
$ [perf|ocperf.py] stat [-e eventlist] -I<interval in ms> -x, -o outfile ./main.x [args]    
$ interval-plot.py outfile

### Top-down analysis using toplev.py

...    

# oprofile

## Installation 

### CentOS 7:

Install version 0.9.9:    
$ yum -y install oprofile    

Alternatively:    
$ yum -y install make gcc gcc-c++ popt-devel binutils-devel wget   
$ wget http://downloads.sourceforge.net/project/oprofile/oprofile/oprofile-1.1.0/oprofile-1.1.0.tar.gz    
$ tar xf oprofile-1.1.0.tar.gz    
$ cd oprofile-1.1.0    
$ ./configure [--prefix=${INSTALLDIR}/oprofile-1.1.0]    
$ make; make install    
If used --prefix option, $ export PATH=$PATH:${INSTALLDIR}/oprofile-1.1.0/bin/

# hpctoolkit

See: http://hpctoolkit.org/ and http://hpctoolkit.org/software-instructions.html

## Installation 

### CentOS 7:     
$ yum -y install make gcc gcc-c++ svn cmake autoconf patch openmpi-devel binutils-devel papi-devel      
Note: PAPI is desirable for performance counters; however, I could not make it run with PAPI support yet. (Likely a permissions problem.)

$ svn co http://hpctoolkit.googlecode.com/svn/externals hpctoolkit-externals    
cd hpctoolkit-externals    
$ mkdir BUILD && cd BUILD    
../configure --prefix=\<hpctoolkit-externals-install\>    
$ make install; make clean    

$ svn co http://hpctoolkit.googlecode.com/svn/trunk hpctoolkit    
$ cd hpctoolkit    
$ mkdir BUILD && cd BUILD     
$ ../configure --with-mpi=/usr/lib64/openmpi MPICXX=/usr/lib64/openmpi/bin/mpic++ --prefix=\<hpctoolkit-install\> --with-externals=\<hpctoolkit-externals-install\> [--with-papi=/usr]     
$ make install    
Note: When I used PAPI, it compiled, but 'hpcrun' did *not* work! So I build it without PAPI support for now.

$ export PATH=$PATH:\<hpctoolkit-install\>/bin

## Usage:     
To see support events: $ hpcrun -L   
Without PAPI those are only: REALTIME, CPUTIME, WALLCLOCK, GA, IO, MEMLEAK, PTHREAD_WAIT, RETCNT, SYNC. (See '$hpcrun -L' for information.)    

$ hpcrun -e WALLCLOCK \<program\> \<program-agrs\>    


# Likwid: https://code.google.com/p/likwid/

## likwid-perfscope: https://github.com/rrze-likwid/likwid/wiki/likwid-perfscope

Needs feedGnuplot:     
http://search.cpan.org/~dkogan/feedgnuplot-1.34/bin/feedgnuplot    
https://github.com/dkogan/feedgnuplot     



# Scalasca: http://www.scalasca.org




# TAU: http://tau.uoregon.edu

Bright Cluster Manager: http://www.brightcomputing.com/HPC-Cluster-Debuggers-Profilers


# ompP: http://www.ompp-tool.com/


# Visualization

## gprof2dot

link: https://github.com/jrfonseca/gprof2dot

### CentOS 7:    
$ yum -y install python graphviz    
$ rpm -iUvh http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-5.noarch.rpm     
$ yum -y install python-pip    
$ pip install gprof2dot     

### Usage:    
$ perf script | gprof2dot -f perf -s | dot -Tpdf -o output.pdf      
$ opreport -cgf | gprof2dot -f oprofile -s | dot -Tpdf -o output.pdf       




## hpcviewer  

To present the result from 'hpctoolkit'. See http://hpctoolkit.org/software.html for binary packages. 
