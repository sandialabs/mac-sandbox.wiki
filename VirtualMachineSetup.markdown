&lt;---[Back Home](home)

These instructions used OS X 10.9.3, VMWare Fusion 6.0.3, and Cuckoo 1.1. They can also be found in docs/CuckooInstall.docx.

1. Install VMWare Fusion
2. Create a VM of your choice
3. Set up network capture
    * Option 1 (for non-VMWare): Install Tcpdump – comes with Wireshark, so install that if it’s not already there
        * Normally, setcap would be used to allow tcpdump to run under a non-root user. But setcap doesn’t exist for OS X. So we have to run: `sudo chmod +s /usr/sbin/tcpdump` (not recommended, but necessary)
    * Option 2: tcpdump cannot be used with VMWare Fusion at this time because Fusion does not provide support for BPF interfaces. Vmnet-sniffer (comes with Fusion) is used instead. 
        * Run `sudo chmod +s` on vmnet-sniffer, usually found in /Applications/VMWare Fusion.app/Contents/Library
        * You will also have to put an inherited ACL on the Cuckoo folder, because otherwise vmnet-sniffer insists on making its pcaps accessible to root-only.
`chmod -R +a "user:<cuckoo user> allow file_inherit,directory_inherit,chown,read,write" <cuckoo folder>`
4. Prepare the guest OS
    * Install PIL on the VM - instructions can be found in the [host setup](CuckooSetup)
    * Install psutil on the VM from pip or from [source](https://github.com/giampaolo/psutil)
    * Set the VM to host-only networking and manually set the IP to something in the subnet of the router of vmnet1
    * Copy in `cuckoo/agent/agent.py`
    * Set agent.py to run automatically on startup with Automator:
        * Start Automator and choose a new Workflow
        * Add a “Run Shell Script” action from the left menu
        * In the text box that comes up, type: `/usr/bin/python <path to file>/agent.py -d` 
        * Change the shell type to `/usr/bin/python`
        * Save the workflow (File > Save) as an Application wherever you want
        * Go to System Preferences > Accounts > User > Login Items
        * Add the application you just created
        * Restart the VM and make sure the script runs
    * Run “chmod a+s” on the dtrace utility, usually located in /usr/sbin
    * Install software malware might target
        * [Old Flash Versions](http://helpx.adobe.com/flash-player/kb/archived-flash-player-versions.html#main_Archived_Flash_Player_versions_for_developers)
        * [Old Safari Versions](http://www.oldapps.com/mac/safari.php)
        * [Java](http://www.java.com/en/download/mac_download.jsp?locale=en)
        * Microsoft Office
