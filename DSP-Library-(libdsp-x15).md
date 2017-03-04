## Development
The development of libdsp-x15 took place in [this repo](https://github.com/henrix/libdsp-x15/tree/master/code/libdsp-x15).
The architecture provides a consistent interface for creating, managing and executing DSP tasks.
libdsp-x15 uses [OpenCL](http://downloads.ti.com/mctools/esd/docs/opencl/index.html) for offloading operations to DSPs and [TI DSPLIB](http://www.ti.com/lit/ug/spru657c/spru657c.pdf) (which implements signal operations on C66x DSPs). 
All implementations of DSP tasks must inherit from the abstract class [DspTask](https://github.com/henrix/libdsp-x15/blob/master/code/libdsp-x15/DspTask.h) and implement its methods.
The [TaskProcessor](https://github.com/henrix/libdsp-x15/blob/master/code/libdsp-x15/TaskProcessor.h) class is responsible for execution of DSP tasks.
DSP tasks can only be created via [DspTaskFactory](https://github.com/henrix/libdsp-x15/blob/master/code/libdsp-x15/DspTaskFactory.h).
For detailed explanation of the build process check out [[Build Instructions|Build Instructions]] page.

## Components
* [DspTask](https://henrix.github.io/libdsp-x15/html/classDspTask.html) - Abstract class which defines required interfaces for DSP tasks. Newly created DSP tasks must inherit from this class.
* [DspTaskFactory](https://henrix.github.io/libdsp-x15/html/classDspTaskFactory.html) - Creates DSP tasks. Is responsible for correct construction and destruction.
* [TaskProcessor](https://henrix.github.io/libdsp-x15/html/classTaskProcessor.html) - Manages execution of DSP tasks. 
* [FFT_SP](https://henrix.github.io/libdsp-x15/html/classFFT__SP.html) - Implements single precision fast Fourier transform.
* [IFFT_SP](https://henrix.github.io/libdsp-x15/html/classIFFT__SP.html) - Implements single precision inverse fast Fourier transform.
* [FilterBiquadSP](https://henrix.github.io/libdsp-x15/html/classFilterBiquadSP.html) - Implements single precision biquad filter. Offers static helpers for coefficient calculation.
* [OpenCL Kernel Code](https://github.com/henrix/libdsp-x15/blob/master/code/libdsp-x15/audiokernel.cl) - Provides interface for [TI DSP Library](http://www.ti.com/lit/ug/spru657c/spru657c.pdf)

## Usage
For a maximum performance the buffers are allocated in a contiguous memory area, which can be accessed from both host CPU and DSPs, thus avoiding an additional copy of data. 

<!-- 
The resulting data of DSP operations is encapsulated in [CallbackResponse](https://github.com/henrix/libdsp-x15/blob/master/code/libdsp-x15/CallbackResponse.h) object and returned in a callback function which has to be passed to [constructor](https://henrix.github.io/libdsp-x15/html/classAPI.html#ae93802268ffee08b6d347543666e1f35) of API class. Moreover the CallbackResponse object includes type of DSP operation, size of resulting data and pointer to resulting data array. The allocation of buffers (which of course has to be done before a DSP operation is executed) takes place in prepare<DSP_OPERATION> member functions of API class. Depending on DSP operation the buffers are allocated in different ways: 
-->

### FFT / IFFT
FFT / IFFT uses complex samples for input and output data, represented by two floating point types. Therefore the buffer size is the double of the value of N.
When using the raw low level buffers (e.g. [getInputBuffer()](https://henrix.github.io/libdsp-x15/html/classDspTask.html#a4b8aca3cb45ba2e636e549e75a0b8a8d)), the FFT / IFFT operation expects the following format of input data:

```
-------------------------------------------
|       complex input/output sample       |
|            (double aligned)           |
|-----------------------------------------|
|      real part     |   imaginary part   |
| (single precision) | (single precision) |
-------------------------------------------
```
The output data of FFT/IFFT operation has the same format as input data.
Additionally both tasks offer helper methods to access the buffers via C++ std::complex from STL.

### Biquad Filter
The biquad filter operation only uses real numbers, thus the input and output buffer size corresponds to the number of input and output samples.

For detailed description of libdsp-x15 checkout the [API Reference](https://henrix.github.io/libdsp-x15/html/) or the demo applications in this repo.

## Testing
### Fast Fourier Transform (FFT) / Inverse Fast Fourier Transform (IFFT)
In theory a Fourier Transform transforms a signal in time domain to frequency domain. Every signal represented in frequency domain can be reconstructed to time domain using an Inverse Fourier Transforma.
To test both operations in a single test, a sine signal has been generated, transformed to frequency domain using FFT and reconstructed using IFFT. For evaluation of the test, all signals has been plotted (see [here](https://github.com/henrix/libdsp-x15/blob/master/test/fft_test_sine.pdf)) using the GNU Octave.
The test program is located in [code/test-fft-ifft](https://github.com/henrix/libdsp-x15/tree/master/code/test-fft-ifft) and the GNU Octave evaluation script in [test/FFT_Plot.m](https://github.com/henrix/libdsp-x15/blob/master/test/FILTER_BIQUAD_Plot.m).

### Biquad Filter
The biquad filter operation has been tested in a similar way. A sine signal is generated and copied to the input buffer of biquad filter task. The biquad filter is configured as Notch with a cutoff frequency of 10 kHz. The plots of the transfer function and input / output signals can be found [here](https://github.com/henrix/libdsp-x15/blob/master/test/filter_biquad_test.pdf). For more information check out the [[Realtime Filter Demo|Realtime Filter Demo]] page.

<!--
## Future Improvements
Currently libdsp-x15 only offers FFT, IFFT and biquad filter operation. There are already declarations of real FIR (finite impulse response) filter and IIR (infinite impulse response) filter operation but not implemented yet. In the future I want to implement these operations as well. Moreover I want to improve synchronizing mechanism for DSP tasks (i.e. intelligent deploying of different OpenCL kernels to DSPs).
-->

## References
* [Source Code](https://github.com/henrix/libdsp-x15/tree/master/code/libdsp-x15)
* [API Reference](https://henrix.github.io/libdsp-x15/html/)

## Important Sources
* [TI OpenCL Manual](http://downloads.ti.com/mctools/esd/docs/opencl/index.html)
* [TI DSPLIB](http://www.ti.com/lit/ug/spru657c/spru657c.pdf)