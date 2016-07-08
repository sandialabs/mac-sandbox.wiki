&lt;--- [Back to Analyzer](TheCuckooAnalyzer)

To be efficient, only the system calls of particular interest for tracing were hooked manually - the rest were recorded using Dtruss.

# Capturing File Changes 
* [open()](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man2/open.2.html#//apple_ref/doc/man/2/open) - This is the most important hook, because you have to go through this to modify any file. The hook sends back information to the analyzer about every file handle obtained with this function, and what mode it was opened in (for instance, some are only Read and some are ReadWrite). Created files are of particular interest and are also sent back to the analyzer.
* `creat()` - This is not, strictly speaking, a system call at the lowest level, but it is a possible interface for creating files, so it was hooked for thoroughness. Created files are logged and sent back to the analyzer. The function header can be found in fcntl.h.
* [unlink()](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man2/unlink.2.html) - This is the system call that deletes files. All files that the sample tries to delete will be copied over to analyzer and logged before they are removed.
* [rename()](https://developer.apple.com/library/ios/documentation/System/Conceptual/ManPages_iPhoneOS/man2/rename.2.html) - This command is used to move files. The "old" file (the one being renamed) is logged as "deleted" and sent back to the analyzer, and the "new" name is logged as a created file.
* [write()](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man2/write.2.html) - This is the main file writing function. All modified files are sent to the analyzer. The first 100 bytes written are logged - this can be used to quickly identify file headers (like executable headers) being written somewhere.
* [pwrite()](https://developer.apple.com/library/ios/documentation/System/Conceptual/ManPages_iPhoneOS/man2/pwrite.2.html) - This writing function writes to a specified position in the file without modifying the file pointer. All changes are logged as in write(). 
* [writev()](https://developer.apple.com/library/ios/documentation/System/Conceptual/ManPages_iPhoneOS/man2/writev.2.html) - This can write from several buffers. All changes are logged as in write().

# Anti-Anti Tracing
* [ptrace()](https://developer.apple.com/library/ios/documentation/System/Conceptual/ManPages_iPhoneOS/man2/ptrace.2.html) - This is the system call behind the tracing that Dtrace does. It needs to be hooked because processes calling ptrace with the PT_DENY_ATTACH request can avoid being probed for debugging with Dtrace. Since Dtrace is a nice tool and we want use it, we can't have that. So any PT_DENY_ATTACH request that comes through gets blocked. A more detailed explanation of this can be found [in this blog post](http://dtrace.org/blogs/ahl/2008/01/18/mac-os-x-and-the-missing-probes/).

# Process Tracking
* [vfork()](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man2/vfork.2.html) - This is a more memory-efficient version of the traditional fork(), though it is nowhere near as widely used. Processes spawned through this function are started in a paused state, and their pids are logged with the analyzer, which installs the tracing on them. 
* [fork()](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man2/fork.2.html#//apple_ref/doc/man/2/fork) - Processes spawned through this function are started in a paused state, and their pids are logged with the analyzer, which installs the tracing on them. 
* [posix_spawn()](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man2/posix_spawn.2.html) - This is the most common process creation system call in the samples I've seen, because the Cocoa Library uses it by default. As before, the pid of the new process is reported to the analyzer. The only difference is the syscall hooks are installed directly, rather than through the analyzer.
* [posix_spawnp()](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man2/posix_spawn.2.html) - This varies from posix_spawn() only in the type of file path used. All behavior and tracing is the same as before.

