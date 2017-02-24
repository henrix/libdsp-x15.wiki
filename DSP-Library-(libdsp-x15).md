## Development
The development of DSP library libdsp-x15 took place in [this repo](https://github.com/henrix/libdsp-x15/tree/master/code/libdsp-x15).
The main component of the shared library is the [library class](https://github.com/henrix/libdsp-x15/blob/master/code/libdsp-x15/library.h) which offers functions for preparation and execution of DSP operations. The user space library uses [OpenCL](http://downloads.ti.com/mctools/esd/docs/opencl/index.html) for offloading operations to DSPs and [TI DSPLIB](http://www.ti.com/lit/ug/spru657c/spru657c.pdf) (which implements signal operations on DSPs). For detailed explanation of the build process check out [[Build Instructions|Build Instructions]] page.

## Components
* [API class](https://henrix.github.io/libdsp-x15/html/classAPI.html) - Implements buffer allocation, execution of DSP operations, ...
* [CallbackResponse class](https://henrix.github.io/libdsp-x15/html/classCallbackResponse.html) - Encapsulates result data of DSP operation
* [OpenCL Kernel Code](https://github.com/henrix/libdsp-x15/blob/master/code/libdsp-x15/audiokernel.cl) - Implements DSP operations using [TI DSP Library](http://www.ti.com/lit/ug/spru657c/spru657c.pdf)

## Usage
For a maximum performance the buffers are allocated in a continuous memory area which can be accessed from both host CPU and DSPs thus avoiding an additional copy of data. The resulting data of DSP operations is encapsulated in [CallbackResponse](https://github.com/henrix/libdsp-x15/blob/master/code/libdsp-x15/CallbackResponse.h) object and returned in a callback function which has to be passed to [constructor](https://henrix.github.io/libdsp-x15/html/classAPI.html#ae93802268ffee08b6d347543666e1f35) of API class. Moreover the CallbackResponse object includes type of DSP operation, size of resulting data and pointer to resulting data array. The allocation of buffers (which of course has to be done before a DSP operation is executed) takes place in prepare<DSP_OPERATION> member functions of API class. Depending on DSP operation the buffers are allocated in different ways:

### FFT / IFFT
FFT / IFFT uses complex samples as input / output data represented by two floating point types. Therefore the buffer size is the double of the value of N.
The FFT / IFFT operation expects the following format of input data:

```
-------------------------------------------
|       complex input/output sample       |
|            (double precision)           |
|-----------------------------------------|
|      real part     |   imaginary part   |
| (single precision) | (single precision) |
-------------------------------------------
```
The output data of FFT/IFFT operation has the same format as input data.

### Biquad Filter
The biquad filter operation uses only real numbers thus the input / output buffer size corresponds to the number of input / output samples.

For detailed description of libdsp-x15 checkout the Doxygen generated [API Reference](https://henrix.github.io/libdsp-x15/html/) or the demo applications in this repo.

## Testing
### Fast Fourier Transformation (FFT) / Inverse Fast Fourier Transformation (IFFT)
In theory a Fourier Transformation transforms a signal in time domain to frequency domain. Every signal represented in frequency domain can be reconstructed to time domain using an Inverse Fourier Transformation.
To test both operations in a single test a sine signal has been generated, transformed to frequency domain using FFT and reconstructed using IFFT. For evaluation of the test all signals has been plotted (see [here](https://github.com/henrix/libdsp-x15/blob/master/test/fft_test_sine.pdf)) using [GNU Octave](https://www.gnu.org/software/octave/).

### Biquad Filter
The biquad filter operation has been tested similar like FFT/IFFT. A sine signal with a frequency of 1 kHz has been generated and copied to the input buffer of biquad filter operation. The biquad filter has been configured with a cutoff frequency of 200 Hz. The plot of input / output signal can be found [here](https://github.com/henrix/libdsp-x15/blob/master/test/filter_biquad_test.pdf). For more information check out the [[Multichannel Crossover Demo|Multichannel Crossover Demo]] page.

## Future Improvements
Currently libdsp-x15 only offers FFT, IFFT and biquad filter operation. There are already declarations of real FIR (finite impulse response) filter and IIR (infinite impulse response) filter operation but not implemented yet. In the future I want to implement these operations as well. Moreover I want to improve synchronizing mechanism for DSP tasks (i.e. intelligent deploying of different OpenCL kernels to DSPs).

## References
* [Source Code](https://github.com/henrix/libdsp-x15/tree/master/code/libdsp-x15)
* [API Reference](https://henrix.github.io/libdsp-x15/html/)

## Important Sources
* [TI OpenCL Manual](http://downloads.ti.com/mctools/esd/docs/opencl/index.html)
* [TI DSPLIB](http://www.ti.com/lit/ug/spru657c/spru657c.pdf)