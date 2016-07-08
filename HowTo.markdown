&lt;---[Back Home](home)

# Startup Instructions
* Clone the main Cuckoo repository:    
`git clone https://github.com/cuckoobox/cuckoo.git`    
* Copy the `analyzer/darwin` folder of this repository into the `analyzer` folder of the Cuckoo clone.  
* Copy the 4 files from the `modules/processing` folder of this repository into the `modules/processing` folder of the Cuckoo clone.   
* In the `cuckoo-master` folder, run:    
`python cuckoo.py`

This should start Cuckoo and the virtual machine driver. To submit a file for analysis, run:    
`./utils/submit.py /path/to/file`

When the analysis is done, the results will be in `cuckoo-master/storage/analyses/<task_id>` 

The [Cuckoo documentation](http://cuckoo.readthedocs.org/en/latest/usage/) has more details.
