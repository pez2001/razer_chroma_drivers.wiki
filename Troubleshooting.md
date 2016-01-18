## Troubleshooting Guide
Ok before you make an issue saying **Doesn't work** or **Can't compile** or **Install is broken**, make sure you have all the dependencies installed. Running `make install` might fail depending on what Linux distribution you are using (sometimes even just a different version). Run `make` on a clean repository and see if that works, then that means you can't use `make install` and will have to install manually which is totally different than if `make` fails.

Read other issues, and look at the closed ones as they might have answers before you ask again. If you still cant compile then create an issue with a link to the output of `make` on pastebin.

## Resolving Make Error 2
An error may occur similar to this:
<pre>:: COMPILING razer kernel modules
========================================
Makefile:9: recipe for target 'razer_drv' failed
make: *** [razer_drv] Error 2</pre>
This is caused by white space that leads up to the working directory. To resolve this, please store the repository in a directory that doesn't contain any spaces, such as:
 * `/home/user/sources/razer_blackwidow_chroma_driver` instead of `/home/users/Source Code/Razer Drivers`

If you run `make razer_drv_verbose` it will log out the error more specifically (just in case the actual kernel driver is broken)