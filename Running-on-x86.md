# Introduction
After you've built the kernel for x86 successfully, and you have your `kernel.elf` file, head over to the `grub` directory. In there is a `geniso.sh` script. Make sure you have grub-mkrescue installed on your machine, and then run it using `./geniso.sh`. If everything worked correctly (i.e. didn't have an error message), you should have an `alek.iso` sitting in your grub directory. This is where you have options.

# Virtualizing
Virtualization has its advantages because it is relatively easy to do, and thanks to free & open source software, it is not only [free as in "freedom", but free as in "beer" as well](http://www.gnu.org/philosophy/free-sw.en.html). It is a quick and easy way to test the basic functions of a kernel for a specific architecture, which is what I'm trying to accomplish for the duration of this project. The following is just a list of virtual machine software I have *tested* this kernel on, and is by no means a comprehensive list. If you have instructions/experiences with other software, by all means add them!

## Using QEMU
To use QEMU to run this, simply use:
```
qemu-system-i386 -s -m 64M -cdrom alek.iso
```
You may change the `64M` portion to any amount of memory. I've found that ALEK needs at least 4 or 5 MB to run as of commit [3fb8025](https://github.com/alekratz/alek/commit/3fb802563a746bc7cd9c0e8c2a96873de79dbf77). It seems to run OK.

## Using Bochs
Bochs may glitch up from time to time. However, I have included a `bochs.conf` file in the grub directory. You should be able to run `bochs -f bochs.conf` in that directory, and it should run okay. If it panics or something else when it obviously shouldn't, send a pull request and I'll check it out.

## Using VirtualBox
TODO

# Running on a physical machine
To run on a physical machine: really ask yourself, "why am I doing this?". If you still want to proceed, then by all means, proceed.

You should be able to run ALEK on a physical i386-capable PC. Burn the ISO to your CD using your favorite CD burning software. I have not tried this, but I feel like I should, at least for posterity's sake. Maybe that will come in the future.