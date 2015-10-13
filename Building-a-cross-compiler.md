The first thing you must do before building ALEK is to build a cross compiler. Because ALEK is supported on both the Raspberry Pi (`arm-none-eabi`) and x86 (`i686-elf`), you have the option of building one for ARM or x86. **Even if you are building on an x86 host for an x86 target, it is still wise to use a cross compiler to build this project.** Although it should be possible to do so, using your native compiler may land you in some trouble.

The resources for this page all come from http://kunen.org/uC/gnu_tool.html, as it is a great guide for getting started. However, the steps detailed on this page are more up to date, and specific for building this project.

# Get the sources
The first thing you must do is download the sources for the compiler, binutils, and newlib. These are all of the versions that I use to build the project:
Compiler: ftp://ftp.gnu.org/gnu/gcc/gcc-4.9.2/gcc-4.9.2.tar.bz2
Binutils: ftp://ftp.gnu.org/gnu/binutils/binutils-2.25.tar.gz
Newlib: ftp://sources.redhat.com/pub/newlib/newlib-2.2.0.tar.gz

**Do not use GCC 5.1+. It introduces a completely new ABI for C++, which can (and probably will) cause build errors.**

# Choose where you want your cross compiler to live, and prepare directories
I just have two directories hanging out in my home directory, one for `arm-none-eabi` and one for `i686-elf`. Inside of your cross-compiler's directory, you should make a `src` directory to hold the sources, and a `build` directory to hold the built code. It is very important to keep those two separate.

Extract each of the archives into the `src` directory. Head over to the `build` directory and make new directories that reflect what you're building. For example:
```
$ mkdir src build
$ cd build
$ mkdir gcc binutils newlib
```
# Configuring
Next, you want to configure each of the parts of the compiler. So descend into the appropriate directory, and run the following commands:
binutils:
```
# note: 
# $PREFIX is the directory where you wish your compiler to live. ~/$TARGET is fine, just make sure they exist
# $TARGET is the target compiler that you wish to build, either i686-elf or arm-none-eabi
$ cd build/binutils
$ ../../src/binutils-2.25/configure --prefix=$PREFIX --target=$TARGET --enable-interwork --enable-multilib
```
newlib:
```
$ cd build/newlib
$ ../../src/newlib-2.2.0/configure --prefix=$PREFIX --target=$TARGET --enable-interwork --enable-multilib
```
gcc:
```
$ cd build/gcc
$ ../../src/gcc-4.9.2/configure --prefix=$PREFIX --target=$TARGET --enable-interwork --enable-multilib --enable-languages="c,c++" --with-newlib --with-headers="../../src/newlib-2.2.0/newlib/include"
```
With some luck and a little pinch of black magic, these should all configure without a problem.
# Compiling
Now for the fun part. Cross your fingers and take a deep breath.
**Important note: Although it may be tempting to use the -jN flag to speed up compilation, don't use it for any of these projects. Basically put, the order of execution of these jobs *does* matter, and if it messes up, you will likely have to start completely over.**

Descend into your `build/binutils` directory. Run a `make all && make install`.
Next, enter your `build/gcc` directory. You won't be building the entirety of GCC quite yet. Run `make all-gcc && make install-gcc`. This will just build the compiler.
Next, enter your `build/newlib` directory. Run `make all && make install`. This will build/install newlib with/for your fancy new cross compiler.
Finally, enter your `build/gcc` directory again, and finish up with `make all && make install`.

Assuming you followed the steps correctly (and the planets were aligned), you should have a fancy new cross compiler! Repeat the process with a different target to build a new cross compiler for a different architecture.