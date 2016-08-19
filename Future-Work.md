In the future I want to extend and improve my DSP library to offer more DSP operations for realtime audio applications. Therefore this repository will be forked on GitHub (Google Summer of Code repos have to be frozen after final deadline).

**Here are the issues I want to fix in the future**:</br>
* [Issue](https://github.com/henrix/libdsp-x15/issues/2) with multichannel crossover demo app based on biquad filter operation
* [Issue](https://github.com/henrix/libdsp-x15/issues/1) with QT in connection with OpenCL (runtime error)

**Here are some ideas I want to realize in the future together with my mentor Robert Manzke based on developed DSP library (libdsp-x15):**

* Eurorack modular synth modul based on BeagleBoard-X15 and CTAG face2|4 Audio Card with LCD for audio hacking
* Convolution reverb via FFT
* Additive synth via IFFT (user can draw spectral lines with graphical editor which a transformed to time domain via IFFT)
  * Currently SDL1 has beed used for GUIs (which is very uncomfortable) because QT in connection with OpenCL leads to a [runtime error](https://e2e.ti.com/support/embedded/linux/f/354/p/532767/1939863). In the future I want to fix this to create fancy GUIs more easily.