## Introduction
Of course all project parts can be built manually which is explained in the [[Build Instructions|Build Instructions]] page. For a quick setup and easy usage a [SD-Card image]() for BeagleBoard-X15 has been created which includes all project components ready for testing and experimenting.
The git repo with all components is located in ~/git/libdsp-x15 directory of user debian.
A short description of the project components can be found below.
For more details checkout the single wiki pages.

## [[CTAG face2&#124;4 Audio Card Driver|Audio Card Driver Development]]
Before Google Summer of Code the [CTAG face2|4 Audio Card](http://www.creative-technologies.de/linux-based-low-latency-multichannel-audio-system-2/) could be only used with a BeagleBone Black/Green. In my GSoC project I successfully ported the audio card driver to BeagleBoard-X15.
The new (modified) driver can be used with both the BeagleBone Black/Green and BeagleBoard-X15 and supports all features of the [AD1938 audio codec](http://www.analog.com/media/en/technical-documentation/data-sheets/AD1938.pdf). For development the official BeagleBoard Linux kernel has been [forked](https://github.com/henrix/beagle-linux). For more details check out the [[Audio Card Driver Development|Audio Card Driver Development]] page.

## [[DSP Library (libdsp-x15)|DSP Library (libdsp-x15) Development]]
To improve the CTAG face2|4 Audio System a user-space library (libdsp-x15) has been created which offers the following often required signal operations for digital audio applications:
* Fast Fourier Transformation (FFT) - Transforms signal in time domain to frequency domain (spectrum)
* Inverse Fast Fourier Transformation (IFFT) - Transforms signal in frequency domain to time domain
* Biquad Filter - Often used filter type in audio applications (can be high-pass, low-pass, band-pass, notch, ...)

For more details checkout the [[DSP Library (libdsp-x15) Development|DSP Library (libdsp-x15) Development]] page.

## [[Realtime Spectrum Plot Demo|Realtime Spectrum Plot Demo App]]
For demonstration purposes of FFT operation and CTAG face2|4 Audio Card driver a realtime plot app has been created which uses JACK Audio Connection Kit (JACK) for audio input and SDL1 for GUI. Everytime when JACK callback is executed with new audio data, the data is copied to input buffer of FFT and operation is executed on C66x DSPs. When DSP callback is called with resulting data, the data is displayed via SDL1. For more details check out the [[Realtime Spectrum Plot Demo App|Realtime Spectrum Plot Demo App]] page.

## [[Multichannel Crossover Demo|Multichannel Crossover Demo]]
In the end of GSoC an additional idea came up to create a multichannel crossover app which uses a biquad filter operation with different coefficients applied to all audio input channels of CTAG face2|4 Audio Card.
Unfortunately the Multichannel Crossover Demo App couldn't be finished in my Google Summer of Code project due to problems when using realtime audio input via JACK (with a generated sine the biquad filter operation works fine as you can see [here](https://github.com/henrix/libdsp-x15/blob/master/test/filter_biquad_test.pdf)). After GSoC I want to finish the application as you can see on [[Future Work|Future Work]] page.

## Important Sources
* BeagleBoard-X15 on [GitHub](https://github.com/beagleboard/beagleboard-x15)
* BeagleBoard-X15 on [eLinux](http://elinux.org/Beagleboard:BeagleBoard-X15)
* [AM572x Datasheet](http://www.ti.com/lit/ds/symlink/am5728.pdf)
* [AM572x Technical Reference Manual](http://www.ti.com/lit/ug/spruhz6f/spruhz6f.pdf)
* [AM572x General Purpose EVM HW User Guide](http://processors.wiki.ti.com/index.php/AM572x_General_Purpose_EVM_HW_User_Guide)
* [TI DSP Library Programmer's Reference](http://www.ti.com/lit/ug/sprueb8b/sprueb8b.pdf)
* [TI OpenCL](http://downloads.ti.com/mctools/esd/docs/opencl/index.html)