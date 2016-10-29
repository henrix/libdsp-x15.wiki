## Development
For audio card driver development, the [official BeagleBoard Linux kernel](https://github.com/beagleboard/linux) has been [forked](https://github.com/henrix/beagle-linux) and extended.<br/>
The main components of the driver are:
* [ASoC Machine Driver](https://github.com/henrix/beagle-linux/blob/4.1/sound/soc/davinci/davinci-ctag-face-2-4.c) (glues together digital audio interface (DAI) of CPU and audio codec)
* [Device Tree](https://github.com/henrix/beagle-linux/blob/4.1/arch/arm/boot/dts/am57xx-beagle-x15-ctag.dts) (configures and loads required kernel modules (e.g. SPI, McASP, ...))<br/>

The clocks are configured differently on BeagleBone Black/Green and BeagleBoard-X15. For this reason the probe() function (which configures CPU / codec clocks) of ASoC Machine Driver had to be modified. Based on the device tree property "bb-device" of node "sound2" the clocks are configured according to hardware device. To be still backwards compatible with the old driver version the BeagleBone Black/Green is selected by default if the device tree property "bb-device" is not set.

The audio card driver supports all features of the [AD1938 audio codec](http://www.analog.com/media/en/technical-documentation/data-sheets/AD1938.pdf) (e.g. playback de-emphasis, ADC high pass, ...).<br/>
Moreover the driver supports a maximum sampling rate of 96 kHz with all 8 audio channels active both on [BeagleBone Black/Green](http://beagleboard.org/black) and [BeagleBoard-X15](http://beagleboard.org/x15).

The (3) new commits I have made to the forked kernel in my Google Summer of Code project can be found [here](https://github.com/henrix/beagle-linux/commits/4.1?author=henrix). 
Moreover a [pull request](https://github.com/beagleboard/linux/pull/104) for the official BeagleBoard Kernel has been created and accepted.

The pin connections diagram between BeagleBoard-X15 and CTAG face2|4 Audio Card can be found [here](https://github.com/henrix/libdsp-x15/blob/master/docs/pins.md).

For a detailed explanation of the build process checkout [[Build Instructions|Build Instructions]] page.

![CTAG face2|4 Audio Card Image](http://www.creative-technologies.de/wp-content/uploads/2016/02/IMG_02101.jpg)

## Issues
A big problem during my GSoC project was a kernel crash which occurred when sound card is triggered (i.e. sound is played / recorded). The kernel crash is caused due to DSP firmware (dra7-dsp1-fw.xe66) crash and recovery from [remoteproc](https://www.kernel.org/doc/Documentation/remoteproc.txt). It turned out that the kernel crash can be avoided by disabling recovery of remoteproc2 and remoteproc3:<br&>
``` nano /sys/kernel/debug/remoteproc/remoteproc2/recovery ``` and set to "disabled"

## References
* [Forked Linux Kernel](https://github.com/henrix/beagle-linux)
* [BeagleBoard Pull Request](https://github.com/beagleboard/linux/pull/104)
* [Pin Connections](https://github.com/henrix/libdsp-x15/blob/master/docs/pins.md)
* CTAG face2|4 Audio Card hardware and documentation files on [GitHub](https://github.com/ctag-fh-kiel/ctag-face-2-4)

## Important Sources
* [ALSA System on Chip (ASoC)](https://www.kernel.org/doc/Documentation/sound/alsa/soc/overview.txt)
* [AD1938 Audio Codec](http://www.analog.com/media/en/technical-documentation/data-sheets/AD1938.pdf)
* BeagleBoard-X15 on [GitHub](https://github.com/beagleboard/beagleboard-x15)
* BeagleBoard-X15 on [eLinux](http://elinux.org/Beagleboard:BeagleBoard-X15)
* [AM572x Datasheet](http://www.ti.com/lit/ds/symlink/am5728.pdf)
* [AM572x Technical Reference Manual](http://www.ti.com/lit/ug/spruhz6f/spruhz6f.pdf)
* [AM572x General Purpose EVM HW User Guide](http://processors.wiki.ti.com/index.php/AM572x_General_Purpose_EVM_HW_User_Guide)