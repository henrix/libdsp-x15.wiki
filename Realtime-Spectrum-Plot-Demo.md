**Note: The new demo version is based on QT now. Moreover I had to use VNC to do a screen capture, thus the fps is quite low.**

For demonstration purposes a realtime spectrum plot based on [Jack Audio Connection Kit (JACK)](http://www.jackaudio.org/) and [SDL1](https://www.libsdl.org/) has been created.
JACK is configured to use a buffer size of 512 samples and a sample rate of 48 kHz.
Everytime when JACK callback is executed with new input data, audio data is copied to input buffer of FFT. When data is copied successfully, FFT operation is triggered on DSPs.
Afterwards the callback of DSP operations assigned to libdsp-x15 is executed with result data which is displayed with SDL1.

## Components
* [jackclient](https://github.com/henrix/libdsp-x15/blob/master/code/demo-realtime-plot/jackclient.hpp) - Used for realtime audio i/o via JACK 
* [display](https://github.com/henrix/libdsp-x15/blob/master/code/demo-realtime-plot/display.hpp) - Creates window and displays amplitude spectrum

## Short Demo Video
The following video is a screencast which shows the realtime spectrum plot app in action. With a function generator a sine signal is generated (left window) and connected to CTAG face2|4 audio input. The right window shows a VNC connection to BeagleBoard-X15 where the spectrum plot app is running.<br/>

<a href="http://www.youtube.com/watch?feature=player_embedded&v=hUJIS0wPzFk
" target="_blank"><img src="http://img.youtube.com/vi/hUJIS0wPzFk/0.jpg" 
alt="Realtime Spectrum Plot Demo Video" width="240" height="180" border="10" /></a>

## References
* [Source Code](https://github.com/henrix/libdsp-x15/tree/master/code/demo-realtime-plot)

## Important Sources
* [JACK Audio Connection Kit (JACK)](http://www.jackaudio.org/)
* [Simple DirectMedia Layer (SDL)](https://www.libsdl.org/)