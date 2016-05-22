## Troubleshooting Guide
Before opening an issue stating it *doesn't work*, *can't compile* or it's *broken*, please check all dependencies have been installed.

Running `make install` might fail depending on what Linux distribution you are using (sometimes even just a different version). Run `make` on a clean repository and see if that works, then that means you can't use `make install` and will have to install manually which is totally different than if `make` fails.

Read other issues, and look at the **closed** ones as they might have answers before you ask again. If you still can't compile then create an issue with a link to the output of `make` on **[Pastebin](http://pastebin.com)**.

----------------

## Logs
* Service Log (Upstart/Ubuntu 14.04): `/var/log/upstart/razer_bcd.log`
* System Log: `/var/log/syslog`

-------------

## Python errors
> `**ImportError: No module named 'razer'**`

The Python modules are not installed. Please copy them to: `/usr/lib/python3/dist-packages/razer`.

-------------
## Resolving Make Error 2
An error may occur similar to this:
<pre>:: COMPILING razer kernel modules
========================================
Makefile:9: recipe for target 'razer_drv' failed
make: *** [razer_drv] Error 2</pre>
This is caused by white space that leads up to the working directory. To resolve this, please store the repository in a directory that doesn't contain any spaces, such as:
 * `/home/user/sources/razer_blackwidow_chroma_driver` instead of `/home/users/Source Code/Razer Drivers`

If you run `make razer_drv_verbose` it will log out the error more specifically (just in case the actual kernel driver is broken)
