Debian requires some extra packages to build the code. The reason is that the `googletest` package does not ship binaries but rather the sources of the testing framework. 

## Debian 8 (Jessie)

To build with `googletest` on *Jessie* you need to install `libgtest-dev`. 

## Debian 9 (Stretch)

For `googletest` on  *stretch* the package `googletest` is required. It should pull in all additional requirements. 



