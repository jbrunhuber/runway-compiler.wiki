# OSX #
_This is a short instruction how to get llvm on mac. For more information and a more detailed tutorial visit the [llvm page](http://llvm.org/docs/GettingStarted.html)_

I presume you have installed the following applications: [xcode](https://itunes.apple.com/de/app/xcode/id497799835?mt=12) and [cmake](http://www.cmake.org/).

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
*You don't need clang because clang is already installed on osx*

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
