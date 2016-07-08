&lt;---[Back to Analyzer](TheCuckooAnalyzer)

All call tracing is done from `darwin/lib/api/process.py`, in the sense that the tracing scripts are started on pids from there whenever a process is created.

# About Dtrace
[OS X's Dtrace](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man1/dtrace.1.html) is a ported version of the Solaris debugging tool by the same name. It inserts software breakpoints on-the-fly into functions to enable dynamic debugging. Scripts for Dtrace are written in the D programming language and run by `/usr/sbin/dtrace`. There are quite a few Dtrace scripts included in with Mavericks in `/usr/bin` and `/usr/sbin`. 

**Note:** To run dtrace without sudo in the analyzer, the dtrace executable in the guest OS must have `sudo chmod +s` run on it. Or put the line:    
`username   ALL=(root) NOPASSWD: /usr/sbin/dtrace`            
in the `/etc/sudoers` file.

# System Call Tracing
The Dtrace script `dtruss` is one of the ones that comes with OS X by default. It mimics the functionality of `truss` using Dtrace. It records every system call, it's first three arguments, and its return value and error code if any.

In this case, I am using `dtruss` as provided, with no modifications

# API Call Tracing
My APi call tracing script, `darwin/lib/api/apitrace`, is based on the `dapptrace` script. The `dapptrace` script was capable of hooking literally every library on the system, but this slowed things down so much that it would take 5-10 minutes just to open Word, and that just wasn't helpful. So I modified it to take a list of libraries instead, as well as various other performance improvements. Some example libraries are provided, but users should add in libraries they want to trace in their environment/use cases. 

This script will give two lines for each function call - one with the arguments and one with the return value. Arrows at the beginning indicate which ones is which. 

# Useful Dtrace Links
[The Solaris Dtrace Guide](http://docs.oracle.com/cd/E18752_01/pdf/817-6223.pdf)    
[Top Ten Dtrace Scripts for Mac](http://dtrace.org/blogs/brendan/2011/10/10/top-10-dtrace-scripts-for-mac-os-x/)    
[Collection of Dtrace Scripts](http://www.brendangregg.com/dtracetoolkit.html)    
[Dtrace Programming Quick Reference](http://www.tablespace.net/quicksheet/dtrace-quickstart.html)    