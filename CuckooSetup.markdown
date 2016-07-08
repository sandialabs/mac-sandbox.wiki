&lt;---[Back Home](home)

These instructions were written for OS X 10.9.3 (Mavericks), VMWare Fusion 6.0.3, and Cuckoo 1.1. These instructions can also be found in the repo under docs/CuckooInstall.docx.

1. Download Cuckoo and extract it from the archive it comes in. The download page is [here](http://www.cuckoosandbox.org/download.html).    
2. Install pip for easy installation of Python libraries:    
`sudo easy_install pip`    
3. Use pip to install most of the (recommended but optional) libraries.        
    * Run the installation:    
`sudo -E pip install jinja2 pymongo bottle pefile django chardet sqlalchemy`     
4. Optional: Install MAEC Python bindings (XCode and Homebrew must be installed)    
    * Install libxml2:    
`sudo chown -R $USER /usr/local`     
`xcode-select –install`     
`brew install libxml2`    
    * Install Cybox (note that this is not the current version, it needs an older one) from [here](https://github.com/CybOXProject/python-cybox/releases/tag/v2.0.1.4 )     
`cd python-cybox-2.0.1.4/`     
`python setup.py build`     
`sudo python setup.py install`     
    * Install MAEC:     
`sudo -E pip install maec==4.0.1.0`    
5. Install python-dpkt:    
`sudo –E pip install dpkt-fix`    
6. Install python-libvert    
    * Install libvirt:     
`brew install libvirt`    
    * Install pkg-config tool:    
`brew install pkgconfig`      
    * Install libvirt-python:    
`sudo –E pip install libvirt-python`   
7. Install Yara from [here](https://github.com/plusvic/yara/releases/tag/v2.1.0)     
    * Extract the archive    
    * Install dependencies:    
`brew install libtool`    
`brew install automake`    
    * Install Yara:   
`cd yara-2.1.0`
`sudo sh build.sh`
`sudo make install`
    * Install yara-python:
`cd yara-python`
`python setup.py build`
`sudo python setup.py install`
8. Install Pydeep    
    * Download ssdeep from [here](http://ssdeep.sourceforge.net/#download)    
`cd ssdeep-2.10`   
`sudo ./configure`    
`sudo make`   
`sudo make install`    
    * Download pydeep from [here](https://github.com/kbandla/pydeep/archive/master.zip)    
`cd pydeep-master`   
`python setup.py build`    
`sudo python setup.py install`   
9. Install Volatility   
    * Install Distorm3 from [here](https://code.google.com/p/distorm/downloads/list)    
`cd distorm3`   
`python setup.py build`    
`sudo python setup.py install`   
    * Install PyCrypto   
`sudo –E pip install pycrypto`   
    * Install PIL - download it from [here](http://www.pythonware.com/products/pil/) and extract the archive   
`cd Imaging-1.1.7`    
`python setup.py build`    
`sudo python setup.py install`   
    * Install OpenPyxl    
`sudo –E pip install openpyxl`  
    * Download Volatility from [here](https://code.google.com/p/volatility/downloads/list) and extract the archive    
`cd volatility-2.3.1`   
`python setup.py build`    
`sudo python setup.py install`   
10. Configure the files in cuckoo/conf, for example, for VMWare Fusion:   
    * cuckoo.conf: Change the “machinery” option to “vmware” and set “ip” to the IP of your host machine that corresponds to vmnet1   
    * auxiliary.conf: set “interface” to “vmnet1”   
    * vmware.conf: Enter the VM information as specified and change the path to the vmrun utility (Ex. /Applications/VMware Fusion.app/Contents/Library/vmrun)    
11. Go to the Cuckoo directory and run `python cuckoo.py` to check if it's working   