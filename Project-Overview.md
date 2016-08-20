## Introduction
Of course all project parts can be build manually which is explained in the [[Build Instructions|Build Instructions]] page. For a quick setup and easy usage a [SD-Card image]() for BeagleBoard-X15 has been created which includes all project components ready for testing and experimenting.
The git repo with all components is located in ~/git/libdsp-x15 directory of user debian.
A short description of the project components can be found below.
For more details checkout the single wiki pages.

## [[Audio Card Driver Development|Audio Card Driver Development]]
Before Google Summer of Code the [CTAG face2|4 Audio Card](http://www.creative-technologies.de/linux-based-low-latency-multichannel-audio-system-2/) could be only used with a BeagleBone Black/Green. In my GSoC project I successfully ported the audio card driver to BeagleBoard-X15.
The new (modified) driver can be used with both the BeagleBone Black/Green and BeagleBoard-X15 and supports all features of the [AD1938 audio codec](http://www.analog.com/media/en/technical-documentation/data-sheets/AD1938.pdf). For development the official BeagleBoard Linux kernel has been [forked](https://github.com/henrix/beagle-linux). For more details check out the [[Audio Card Driver Development|Audio Card Driver Development]] page.

## [[DSP Library (libdsp-x15) Development|DSP Library (libdsp-x15) Development]]


## [[Realtime Spectrum Plot Demo using FFT|Realtime Spectrum Plot Demo App]]

## [[Multichannel Crossover Demo|Multichannel Crossover Demo]]