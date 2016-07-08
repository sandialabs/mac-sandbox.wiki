&lt;--- [Back to Analyzer](TheCuckooAnalyzer)

The analysis packages are found in `darwin/modules/packages`. Their names should be fairly self-explanatory. Cuckoo's instructions for writing analysis packages can be found [here](http://cuckoo.readthedocs.org/en/latest/customization/packages/). The package used is determined by the logic in `darwin/lib/common/core/packages.py` when none is specified. 

# Types Currently Supported

* Mach-O and FAT  - run by `macho.py`, executed on their own
* Word files - run by `doc.py`, opened in Word. If Word is not installed, it will try to open them with Pages or TextEdit
* HTML - run by `html.py`, opened in Safari. 
* URLs - run by `safari.py`, opened in Safari
* PDFs - run by `pdf.py`, opened in Preview
* RTF and plist - run by `rtf.py`, opened in TextEdit
* Python scripts - run by `python.py`, run with `/usr/bin/python` (OS X comes with Python installed)
* .app and .zip - run by `zip.py`, which chooses a file to run as an executable
* Java .jar files - run by `jar.py`, fails if Java is not installed
* Generic (`generic.py`) - when no other package can be used, this one just runs OS X's `open` command line tool on it. See the next section for why this is a last resort.

# OS X Sandbox and `open` Woes 
`open` is a great tool. It can automatically select an application to run almost any file. Unfortunately...it is absolutely horrible for Cuckoo process tracing.

The reason for this is that open does not return anything - you cannot get the pid of the started process from it at all. Even with system hooks in the open process, it doesn't work. This is because when open spawns the new process, it goes through the mac_syscall interface. MAC here is BSD's mandatory access control framework - these particular functions cannot be hooked without (as far as I know), modifying the OS itself. If you try and hook it in memory, it is supposed to be checked by the OS and rejected. But we need the pid in order to do function call tracing, so we cannot use `open` without a lot more work.

Unfortunately, sometimes open is necessary, because of Apple's application sandbox, starting in OS X Mavericks. For instance, if you download a PDF and, without clicking it, try to script opening it in Preview, it will give you a permissions error, even if the file permissions are 777. This is because scripting the opening of the PDF in the logical way (`path-to-Preview path-to-file`) bypasses Apple's sandbox controls. Because Preview is a sandboxed application, it rejects it out of hand until the file has been opened at least once in a trusted manner. `open` works with Apple's sandbox, so it can open the file where a script can't.

*But we still need the pid!* 

I have solved this problem in some of the analysis packages by making use of OS X's PyObjC and application events framework. First, I start the application I want by itself, so I can get the pid. Then, when the Apple event tells me the application has finished starting, I run `open` on the file I want. This will open the file in the application that we have the pid of, providing we tell `open` which one it is. If you try and run `open` before the application has finished starting, it will open a new instance of that application, making your pid useless.

Analysis packages that use this method:

* `safari.py`
* `pdf.py`
* `doc.py`
* `rtf.py`