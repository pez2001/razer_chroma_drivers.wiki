**This is a work-in-progress dont use yet!**

Needed packages to build for packaging
* git
* dpkg-dev
* devscripts
Ubuntu 14.04 packages (taken from branch ubuntu_14_04_packaging/debian/control build-depends line)
* debhelper 
* linux-headers-generic
* libdbus-1-dev
* jq
* libsdl2-dev
* libsdl2-image-dev
* libfftw3-3
* libfftw3-dev

Ok, the version of the package directory depends on the latest version in the changelog so that must be edited on all packaging branches before merging to. 

Note to self - Might need to specify a version to allow building of older packages