## Resolving Make Error 2
An error may occur similar to this:
<pre>:: COMPILING razer kernel modules
========================================
Makefile:9: recipe for target 'razer_drv' failed
make: *** [razer_drv] Error 2</pre>
This is caused by white space that leads up to the working directory. To resolve this, please store the repository in a directory that doesn't contain any spaces, such as:
 * `/home/user/sources/razer_blackwidow_chroma_driver` instead of `/home/users/Source Code/Razer Drivers`

If you run `make razer_drv_verbose` it will log out the error more specifically (just in case the actual kernel driver is broken)