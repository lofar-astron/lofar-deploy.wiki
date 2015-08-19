# node506 / node507

## Request to have available (global or local)

* (local) pmu-utils: https://github.com/andikleen/pmu-tools


## Installed packages 


## Changed settings


# Tools 


## perf

### Example run for call graph:
     
$ perf record -e cpu-cycles -c 10000000 -o filename.data --call-graph dwarf <./executable>    
$ perf script -i filename.data | gprof2dot.py -w -f perf -s --total=callstacks -o outputfile.dot     
$ dot -Tpdf outputfile.dot -o outputfile.pdf     
Notes:    
* increase 10000000 to higher value for less samples
* use a dot viewer like 