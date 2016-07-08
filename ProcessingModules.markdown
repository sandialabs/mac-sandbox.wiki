&lt;--- [Back Home](home)

The processing modules are located in `cuckoo-master/modules/processing/`. Most of what you see in there comes with Cuckoo, but I added three of them. Cuckoo's instructions for writing processing modules are [here](http://cuckoo.readthedocs.org/en/latest/customization/processing/).

# Installation
In addition to just dropping the files in the folder mentioned above, you also need to enable the modules in `cuckoo-master/conf/processing.conf`. The lines to add for the current files would be:   
 
    [behavior_osx]   
    enabled = yes    
   
    [filter_syscall]
    enabled = yes
   
    [static_macho]
    enabled = yes

# behavior_osx.py  
This module is really just there to keep the signature modules in line with Cuckoo's structure. The signature modules are only given access to the giant JSON dictionary of results - they are not passed the path to the results directory like the processing modules are. So in order for the signatures to examine the file activity and imports, I needed to get those files into the JSON object. 

All this does in read in the API trace, process list, and file activity logs and return them as dictionaries and lists, with one list item per log file line.

# filter_syscall.py  
Within the hooked system calls in Cuckoo, there are functions that communicate with the analyzer via a pipe when functions of interest are called. Since there is no way to tell Dtrace which system calls are from the hooks, the system call trace included all those writes in its log. This seemed like it was cluttering up the log to me, so this module removes all system calls having to do with the pipe writes. It also converts the call list to a Python object that can be used by the signature modules.

There are still probably some hook artifacts in the filtered log, because I was careful to only remove what I could always be sure was 100% a hook byproduct and not a malware call. (Unless malware starts writing to the Cuckoo pipe, but then we would have a bigger problem anyway)

# static_macho.py  
This module is more substantial than the first two - it does all the static analysis on Mach-O and FAT files. Because FAT files are basically just several Mach-O files stuck together, this module will parse out all the features for all the Mach-O structures in the FAT file.

Dependencies:  

* [Macholib](https://pypi.python.org/pypi/macholib/) - Partial Mach-O parsing capabilities, with a few bugs  
* [python-magic](https://github.com/ahupp/python-magic) - for identifying file types  
* [libmagic](http://www.brambraakman.com/blog/comments/installing_libmagic_in_mac_os_x_for_python-magic/) - dependency of python-libmagic  

Complete list of structures parsed:  

* Code signature, if any
* FAT header, if any
* Mach-O header(s)
* Imported symbols (called UndefExtSymbols)
* Imported libraries
* Exported symbols (called DefExtSymbols)
* all load commands (each type will have different attributes)
* all section headers

**Important Note: ** If you submit a .app file as a .zip file, this module will look inside (if it is not password protected) and attempt to run on the main executable of that app. It does this by reading out the Info.plist file. The executable itself is read out into the host's temp directory, which could potentially be a security hazard, although I was careful to make sure the file has no execute permissions when it is exported. The file is deleted as soon as the module finishes running.

I add this in case anyone can see a bigger security hazard than I can - the code that does this is in the handleZip() function at the bottom of the file if it needs to be taken out or changed.