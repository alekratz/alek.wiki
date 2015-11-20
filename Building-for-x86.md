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
To get an ISO of the kernel, navigate to the `grub` directory. In there is a script; run it using `./geniso.sh`. If everything worked correctly, it will generate the `alek.iso` file you can use in your VM, or if you're genuinely crazy, a physical CD with a physical CD-ROM. (Good luck to you!)