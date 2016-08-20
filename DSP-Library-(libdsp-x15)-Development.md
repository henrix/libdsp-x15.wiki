Development of DSP library libdsp-x15 took place in [this repo](https://github.com/henrix/libdsp-x15/tree/master/code/libdsp-x15).<br/>
* References:
  * [TI OpenCL Manual](http://downloads.ti.com/mctools/esd/docs/opencl/index.html)
  * [TI DSPLIB](http://www.google.com/url?q=http%3A%2F%2Fwww.ti.com%2Flit%2Fug%2Fspru657c%2Fspru657c.pdf&sa=D&sntz=1&usg=AFQjCNHrZqjkvaFdKwMdP3GTShZBWhJdzQ)

## Testing
### Fast Fourier Transformation (FFT) / Inverse Fast Fourier Transformation (IFFT)
In theory a Fourier Transformation transforms a signal in time domain to frequency domain. Every signal represented in frequency domain can be reconstructed to time domain using a Inverse Fourier Transformation.
To test both operations in a single test a sine signal has been generated, transformed to frequency domain using FFT and reconstructed using IFFT. For evaluation of the test all signals has been plotted (see [here](https://github.com/henrix/libdsp-x15/blob/master/test/fft_test_sine.pdf)) using [GNU Octave](https://www.gnu.org/software/octave/).

### Biquad Filter
The biquad filter operation has been tested similar like FFT/IFFT. A sine signal with a frequency of 1 kHz has been generated and copied to the input buffer of biquad filter operation. The biquad filter has been configured with a cutoff frequency of 200 Hz. The plot of input / output signal can be found [here](https://github.com/henrix/libdsp-x15/blob/master/test/FILTER_BIQUAD_Plot.m). For more information check out the [[Multichannel Crossover Demo|Multichannel Crossover Demo]] page.