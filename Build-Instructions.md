## [[CTAG face2&#124;4 Audio Card|https://github.com/henrix/libdsp-x15/wiki/CTAG-face2%7C4-Audio-Card-Driver]]
### Hardware
For connecting the BeagleBoard-X15 and CTAG face2|4 Audio Card an extension cape has been created by my mentor Robert Manzke. All hardware design files (created with [KiCad](http://kicad-pcb.org/)) can be found on [CTAG face2|4 GitHub repo](https://github.com/ctag-fh-kiel/ctag-face-2-4).
![BeagleBoard-X15-Adaptor](http://www.creative-technologies.de/wp-content/uploads/2016/08/x15_adaptor_a.png)

### Linux Driver
1. Compile kernel according to [Kernel_Compilation_Guide in ctag-face-2-4 repo](https://github.com/ctag-fh-kiel/ctag-face-2-4/blob/master/docs/Kernel_Compilation_Guide.md)
2. Transfer zImage, dtbs, modules/firmware and config to BeagleBoard-X15 SD-Card
3. Modify/Add uname_r=4.1.18+ to /boot/uEnv.txt
4. Modify/Add dtb=am57xx-beagle-x15-ctag.dtb to /boot/uEnv.txt
5. Reboot
6. Generate initramfs (update-initramfs -c -k $(uname -r)

## [[DSP Library (libdsp-x15)|DSP Library (libdsp-x15)]]
### Prerequisites
Default [Debian Images](https://rcn-ee.com/rootfs/bb.org/testing/) of BeagleBoard already include all required build tools (e.g. g++, make, opencl, ...).
Make sure you get an image before June 2016 (e.g. [2016-05-13 LXQT 4GB](https://rcn-ee.com/rootfs/bb.org/testing/2016-05-13/lxqt-4gb/bbx15-debian-8.4-lxqt-4gb-armhf-2016-05-13-4gb.img.xz)) which is based on Linux 4.1 (OpenCL is not ported to 4.4 yet, thus libdsp-x15 can not be used).
For execution TI DSPLIB is required which is included in the BeagleBoard-X15 Debian image as well. Simply create a symlink to /usr/share/ti/examples/opencl/dsplib_fft/dsplib.ae66 in code/libdsp-x15.

### Build Process
1. ``` git clone https://github.com/henrix/libdsp-x15.git && cd libdsp-x15 ```
2. ``` cd code/libdsp-x15 ```
3. ``` make ```

## [[Realtime Spectrum Plot Demo|Realtime Spectrum Plot Demo]]
### Prerequisites
  * libdsp-x15.so (see above)
  * JACK (without d-bus):
    1. ``` git clone git://github.com/jackaudio/jack2.git --depth 1 ```
    2. ``` cd jack2 ```
    3. ``` ./waf configure --alsa ```
    4. ``` ./waf build ```
    5. ``` sudo ./waf install ```
    6. ``` sudo ldconfig ```
    7. ``` sudo nano /etc/security/limits.conf ``` and add the following two lines at the end
      * ``` @audio - memlock 256000 ```
      * ``` @audio - rtprio 75 ```
    8. ``` sudo nano /etc/ssh/sshd_config ``` at the bottom change to UsePAM yes
    9. ``` sudo reboot ```
  * SDL1 (libsdl1-dev (available in official Debian repo))

### Build Process
1. ``` git clone https://github.com/henrix/libdsp-x15.git && cd libdsp-x15 ```
2. ``` cd code/demo-libdsp-x15 ```
3. ``` make ```

## [[Multichannel Crossover Demo|Multichannel Crossover Demo]]
### Prerequisites
  * libdsp-x15.so (see above)
  * JACK (see above)

### Build Process
1. ``` git clone https://github.com/henrix/libdsp-x15.git && cd libdsp-x15 ```
2. ``` cd code/demo-multichannel-crossover ```
3. ``` make ```
