
_This is a short instruction how to get llvm. For more information and a more detailed tutorial visit the [llvm page](http://llvm.org/docs/GettingStarted.html)_

### Mac OS X ###
I presume you have installed the following applications: [xcode](https://itunes.apple.com/de/app/xcode/id497799835?mt=12) and [cmake](https://cmake.org/install/).

### Linux ###
_elementaryOS used in this tutorial_

You need following tools:
* [cmake](https://cmake.org/install/)
* [c/c++ compiler](https://gcc.gnu.org/)
* [Apache Subversion](https://subversion.apache.org/)

You can install gcc with apt
`sudo apt-get install build-essential`

Subversion with
`sudo apt-get install subversion`

## LLVM ##
*[what is llvm?](https://en.wikipedia.org/wiki/LLVM)*

Locate a place where you want to clone the llvm sources.

```
cd where-you-want-llvm-to-live
```
Then checkout the sources.

```
svn co http://llvm.org/svn/llvm-project/llvm/trunk llvm
```

Create a new folder and go in it. Then type:

```
cmake ..
make
make install
```
This will install llvm on your system.

*You can additionally install clang if you want on Linux. Check out the [clang documentation](http://clang.llvm.org/get_started.html)*

## gtest ##
I use gtest as unit testing framework. *[What is gtest?](https://code.google.com/p/googletest/)*

[Download gtest 1.7](https://code.google.com/p/googletest/downloads/list) and unzip it. 
Then go in the unzipped folder and create a build folder again. Go in it and then do the same above.
```
cmake ..
make
```
Now we have to install the libraries:

```
cp -r ../include/gtest /usr/local/include
cp lib*.a /usr/local/lib
```
