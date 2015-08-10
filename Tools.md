# Profiling

## Reading

* David Flater - Configuration of profiling tools for C/C++ applications under 64-bit Linux (2013); url: http://nvlpubs.nist.gov/nistpubs/TechnicalNotes/NIST.TN.1790.pdf

## General

### Compiler options (gcc)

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



## perf


## oprofile


# Visualization

## gprof2dot

link: https://github.com/jrfonseca/gprof2dot