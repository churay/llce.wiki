## Summary ##

In order to achieve the effect of loading game logic in-place (i.e. without reloading the code), the `llce` application utilizes the features of dynamically linked libraries (i.e. shared libraries in Unix parlance).  In particular, `llce` capitalizes on the fact that these libraries can be loaded while the code is running to reload and replace library symbols/functions as needed.

In order to understand how this process can occur without file handle contention, it's important to outline how `llce` (and all other applications that use [the Unix `dl` functions](https://linux.die.net/man/3/dlopen)) interfaces with the dynamic library files and system memory as this process takes place:

1. **Process Calls `dlopen`**: Immediately after this occurs, the running process gains control of the library's file handle and begins loading its contents into system memory.  Once the file has been fully read and stored, its symbols are registered appropriately within the process and its handle is released.
If the process loaded this library previously, it will simply return a pointer to the address of the library in system memory (see [this post](https://stackoverflow.com/a/42472148) for details).
1. **Process Runs Library Functions**: Since these functions are loaded into system memory, the process simply looks up the requested functions in its address space and returns the appropriate addresses.
1. **Process Calls `dlclose`**: Decrements the number of process references to this dynamic library. If this count reaches zero after this call, then the library is unloaded from system memory and can be fully reloaded from disk memory.

With these interactions in mind, it's easy to see that file contention at the system level is a minor concern; the only opportunity for this to occur is immediately after `dlopen` is called, which will not cause issues unless a different process holds the library's file handle during this brief time window. The main cause for concern is the internal reference counter; the process needs to be careful to call `dlclose` an appropriate number of times so that the library code is unloaded from system memory and can be cleanly reloaded.  As long as the application is careful about only calling `dlopen` once per library and this application is the only one to use these libraries (which is the case for `llce`), then complications are unlikely.

*NOTE*: This needs to be updated a bit since apparently `dlopen` creates a memory-mapped file, which can lead to the library file being subsequently opened if the `RTD_LAZY` flag was used.

## References ##

1. [What are File Descriptors?](https://stackoverflow.com/a/5256705)
1. [`lsof` Manual](https://www.freebsd.org/cgi/man.cgi?query=lsof&sektion=8&manpath=freebsd-release-ports)