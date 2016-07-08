&lt;---[ Back Home](home)
# About the Analyzer  
The analyzer portion of the Cuckoo framework is the part that actually does most of the analysis (minus static), hence the name. Although Cuckoo is open-source and has good instructions for writing most kinds of modules, there are no instructions for writing your own analyzer. Most of the information about how to structure analyzer came from [this mailing list thread](http://public.honeynet.org/pipermail/cuckoo/2013-June/001487.html). 

Long story short:  
1. Cuckoo checks the status of agent.py (running on the guest) until it comes up  
2. Cuckoo sends a zipped file of analyzer/darwin/ to agent.py  
3. The guest agent unzips the files to /ANALYZER_FOLDER/random 5-10 characters/  - ANALYZER_FOLDER is the home folder of the user agent.py runs as  
4. Cuckoo sends the key/value pair options for the analysis.  
5. The agent writes those options to analyzer.conf in the folder with the unzipped files  
6. Cuckoo sends the file sample to the agent  
7. The agent writes the file to /tmp  
8. Cuckoo sends the execute commands  
9. The agent executes analyzer.py  
10. Cuckoo polls the agent until the analyzer has finished  
11. The agent sends the results folder to Cuckoo  
12. Cuckoo stores the results in storage/ on the host  

# Analyzer Components  
The code itself can be found in `cuckoo-master/analyzer/darwin`. The entire folder can be simply dropped into the analyzer folder of any Cuckoo installation and it should work.  

* [Main Script](MainScript) 
* [Function Tracing](FunctionTracing)
* [Packages](Packages)
* [Auxillary Modules](AuxillaryModules)    
* [System Call Hooks](SystemCallHooks)