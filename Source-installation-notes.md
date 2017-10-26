This documentation describes some of the more illusive dependencies to build the code on various platforms. 

## Common build dependencies

The following tools are required to build the code. 

* [CMake](https://cmake.org/)
* [Python](https://www.python.org/) for the platform you want to build
* [Sphinx](http://www.sphinx-doc.org/en/stable/) a Python based documentation generator
* [doxygen](http://www.stack.nl/~dimitri/doxygen/) to extract the API documentation from the source tree

Optionally you may also want to install 

* [Conan](https://www.conan.io/) for automatic dependency resolution 

Furthermore you need the following libraries installed (and their dependencies)

* [HDF5](https://support.hdfgroup.org/HDF5/) - from which only the C-API is required
* [Boost](http://www.boost.org/) libraries 
* [GoogleTest](https://github.com/google/googletest) to build the unit tests

## Some comments on conan

We use the community remote repository for a reasonable conan package. Thus one has to add 

```{bash}
conan remote add conan-community https://api.bintray.com/conan/conan-community/conan
```

## Windows

On Windows Conan is most probably the best choice to satisfy library dependencies. So you 
definitely should think about using it. 
 

## Debian
Debian requires some extra packages to build the code. The reason is that the `googletest` package does not ship binaries but rather the sources of the testing framework. 

### Debian 8 (Jessie)

To build with `googletest` on *Jessie* you need to install `libgtest-dev`. 

### Debian 9 (Stretch)

For `googletest` on  *stretch* the package `googletest` is required. It should pull in all additional requirements. 



