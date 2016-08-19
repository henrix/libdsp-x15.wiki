For demonstration purposes a realtime spectrum plot based on [Jack Audio Connection Kit (JACK)](http://www.jackaudio.org/) and [SDL1](https://www.libsdl.org/) has been created.<br/> 
JACK is configured to use a buffer size of 512 samples and a sample rate of 48 kHz.
Everytime when JACK callback is executed with new input data, audio data is copied to shared memory between C66x DSPs and host CPU. When data is copied successfully, FFT operation is triggered on DSPs.
Afterwards the callback for DSP operations assigned to libdsp-x15 is executed with result data which is displayed with SDL1.

**Here is a short demo video of realtime spectrum plot demo app:**<br/>
<a href="http://www.youtube.com/watch?feature=player_embedded&v=SrzuvEQXcKM
" target="_blank"><img src="http://img.youtube.com/vi/SrzuvEQXcKM/0.jpg" 
alt="Realtime Spectrum Plot Demo Video" width="240" height="180" border="10" /></a>