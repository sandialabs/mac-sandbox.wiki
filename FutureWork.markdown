&lt;--- [Back Home](home)

You can always have more features. Here is my list of things that I would do if I were to continue to work on this project.

* Add support for more file types (.xls, .dylib, .pages, etc)
* Figure out a better way to track child processes - right now processes forked via a mac_syscall cannot be tracked because hooking OS X's mandatory access control framework would require a lot more than current hooks. It might require straight-up OS modification.
* Incorporate or test Volatility and memory extraction support
* Test the sandbox with older versions of OS X in the VM - up until now I've only used Mavericks
* Anti-anti-sandbox measures, like hiding the dtrace processes
* Automatic static analysis of any dropped binaries