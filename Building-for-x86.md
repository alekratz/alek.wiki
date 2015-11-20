#Building for x86
You must have an [i686-elf compiler](Building-a-cross-compiler) at your disposal.

After you have your toolchain built, the following steps will build the kernel:
```
make TARGET=x86
```
Optionally, you may add the `O_LEVEL=N` to this to change the optimization level. You may want to do this for debugging purposes.
```
make TARGET=x86 O_LEVEL=0
```