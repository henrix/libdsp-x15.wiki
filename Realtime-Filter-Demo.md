## Description
For demonstration purposes of biquad filter operation, a multichannel crossover has been created (but not finished yet).<br/>
Biquad filter coefficients (b0, b1, b2, a1, a2) has beed generated with [Biquad Calculator v2](http://www.earlevel.com/main/2013/10/13/biquad-calculator-v2/) by EarLevel Engineering.<br/>
Here are the biquad filter characteristics:
* 200 Hz cutoff frequency
* 0.707 Q factor
* 6 dB gain

As a test input signal a generated sine with a frequency of 1000 Hz has been used.<br/>
A plot of the test can be found [here](https://github.com/henrix/libdsp-x15/blob/master/test/filter_biquad_test.pdf).

## Components
* [jackclient](https://github.com/henrix/libdsp-x15/blob/master/code/demo-multichannel-crossover/jackclient.hpp) - Used for realtime audio i/o via JACK

## Problem with realtime audio input
Currently the demo app works with a generated input signal only. If JACK is used for realtime audio input, the output of the biquad filter is wrong. This is one [issue](https://github.com/henrix/libdsp-x15/issues/2) I want to fix in the future.

## References
* [Source Code](https://github.com/henrix/libdsp-x15/tree/master/code/demo-multichannel-crossover)

## Important Sources
* [Biquad calculator v2](http://www.earlevel.com/main/2013/10/13/biquad-calculator-v2/)