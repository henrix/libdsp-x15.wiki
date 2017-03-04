## [[CTAG face2&#124;4 Audio Card|https://github.com/henrix/libdsp-x15/wiki/CTAG-face2%7C4-Audio-Card-Driver]]
### Hardware
For connecting the BeagleBoard-X15 and CTAG face2|4 Audio Card an extension cape has been created by my mentor Robert Manzke. All hardware design files (created with [KiCad](http://kicad-pcb.org/)) can be found on [CTAG face2|4 GitHub repo](https://github.com/ctag-fh-kiel/ctag-face-2-4).

### Linux Driver
Note: The drivers has been merged in the official [BeagleBoard kernel](https://github.com/beagleboard/linux) and are included in the SD images.
#### Kernel Compilation
1. Compile kernel according to [Kernel Compilation Guide](https://github.com/ctag-fh-kiel/ctag-face-2-4/blob/master/docs/Kernel_Compilation_Guide.md) in ctag-face-2-4 repo
2. Transfer zImage, dtbs, modules/firmware and config to BeagleBoard-X15 SD-Card
3. Modify/Add uname_r=4.1.18+ to /boot/uEnv.txt
4. Modify/Add dtb=am57xx-beagle-x15-ctag.dtb to /boot/uEnv.txt
5. Reboot
6. Generate initramfs (update-initramfs -c -k $(uname -r)

## [[DSP Library (libdsp-x15)|DSP Library (libdsp-x15)]]
### Prerequisites
Default [Debian Images](https://rcn-ee.com/rootfs/bb.org/testing/) of BeagleBoard already include most of the required build tools (e.g. g++, make, opencl, ...). 
The library can be easily built using CMake (available in Debian repository).
For execution TI DSPLIB is required, which is included in the BeagleBoard images. Simply create a symlink to /usr/share/ti/examples/opencl/dsplib_fft/dsplib.ae66 in code/libdsp-x15.

### Build Process
1. ``` git clone https://github.com/henrix/libdsp-x15.git && cd libdsp-x15 ```
2. ``` cd code/libdsp-x15 ```
3. ``` cmake . ```
4. ``` make ```
5. ``` sudo cp libdsp-x15.so /usr/lib/ ```
6. ``` sudo ldconfig ```

## [[Realtime Spectrum Plot Demo|Realtime Spectrum Plot Demo]]
### Prerequisites
  * libdsp-x15.so (see above)
  * JACK2: ``` sudo apt-get install jackd2 libjack-jackd2-0 libjack-jackd2-dev ```
  * QT: ``` sudo apt-get install qt4-default qt4-qmake ```

### Build Process
1. ``` cd code/demo-realtime-plot ```
2. ``` qmake demo-realtime-plot-qt.pro ```
3. ``` make ```

## [[Realtime Filter Demo|Realtime Filter Demo]]
### Prerequisites
  * libdsp-x15.so (see above)
  * JACK (see above)
  * QT (see above)

### Build Process
1. ``` cd code/demo-filter ```
2. ``` qmake demo-filter.pro ```
3. ``` make ```
