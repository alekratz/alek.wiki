# NOTICE: Development for the Raspberry Pi has been put on the backburner for now.

You must have an arm-none-eabi compiler at your disposal - this is bare metal, after all.

After you have your toolchain built, the following steps will build the kernel and generate an image ready for the SD card:
```
make TARGET=rpi
./fetchfirmware.sh
./genimage.sh
```

* `make TARGET=rpi` will make an ARM image of the kernel which then can be loaded by the raspberry pi.

* `./fetchfirmware.sh` will fetch all of the necessary firmware for loading up the GPU in the RPI. This is also vital, because this kernel doesn't contain code for initializing the CPU, which the firmware does do. **You only need to do this one time.**

* `./genimage.sh` will generate a bootable disk image for the raspberry pi. Stick your SDcard writer, `dd` the kernel onto the raspberry pi, and you're good to go.