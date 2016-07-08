&lt;--- [Back Home](home)

# Known Bugs
* If a process quits too fast, dtrace will fail to catch any calls. All processes that are hooked are suspended as soon as possible, but this still happens sometimes, especially if the process crashes. In this case, the file may be empty or it may contain an error message like `dtrace: failed to grab pid 545: (os/kern) failure`.
* Sometimes the API tracing catches much less than normal. Again, a pesky intermittent issue with Dtrace, probably related to thread timing with the probe initialization