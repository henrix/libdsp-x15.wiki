# [CTAG face2|4 Audio Card driver development](https://github.com/henrix/beagle-linux)

For audio card driver development, the [official BeagleBoard Linux kernel](https://github.com/beagleboard/linux) has been forked and extended.<br/>
The main components of the driver are:
* [ASoC Machine Driver](https://github.com/henrix/beagle-linux/blob/4.1/sound/soc/davinci/davinci-ctag-face-2-4.c) (glues together the digital audio interfaces of the CPU and audio codec)
* [Device Tree](https://github.com/henrix/beagle-linux/blob/4.1/arch/arm/boot/dts/am57xx-beagle-x15-ctag.dts) (configures and loads required kernel modules (e.g. SPI, McASP, ...))<br/>

The audio card driver supports all features of the [AD1938 audio codec](http://www.analog.com/media/en/technical-documentation/data-sheets/AD1938.pdf) (e.g. playback de-emphasis, ADC high pass, ...).<br/>
Moreover the driver supports a maximum sampling rate of 96 kHz with all 8 audio channels active both on [BeagleBone Black/Green](http://beagleboard.org/black) and [BeagleBoard-X15](http://beagleboard.org/x15).<br/>

![alt text](http://www.creative-technologies.de/wp-content/uploads/2016/02/IMG_02101.jpg)

# [BeagleBoard-X15 DSP library (libdsp-x15) development](https://github.com/henrix/libdsp-x15/tree/master/code/libdsp-x15)
* References:
  * [TI OpenCL Manual](http://downloads.ti.com/mctools/esd/docs/opencl/index.html)
  * [TI DSPLIB](http://www.google.com/url?q=http%3A%2F%2Fwww.ti.com%2Flit%2Fug%2Fspru657c%2Fspru657c.pdf&sa=D&sntz=1&usg=AFQjCNHrZqjkvaFdKwMdP3GTShZBWhJdzQ)

# [Realtime Spectrum Plot Demo App](https://github.com/henrix/libdsp-x15/tree/master/code/demo-libdsp-x15)

# [Multichannel Crossover Demo App](https://github.com/henrix/libdsp-x15/tree/master/code/demo-multichannel-crossover)