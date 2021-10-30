# VST with SymphonieFx

This is a beta feature for testing only at the moment. It works with 32 and 64 bit vst 2.x instruments on Windows 10.
It is unknown if it works on other os or os versions. Using a 32 bit java runtime you can use 32 bit vst instruments, running the same jar by a 64 bit java runtime you can use 64 bit vst instruments.

You can use vst instruments the same way as you use samples, loading and saving songs using them works.
But rendering does not work at the moment.

Prequisites Windows:

Copy the *.dll from vstsupport libs to c:\windows\system32

To load a vst instrument you just click Load Sample, but select a *.dll instead of a sample.

# VST vs Distribution of Songs

Using (commercial) Vst instruments in songs can be a heavy drawback at the moment if you intend to distribute your song in module format as a lot of Vst components are bound to a certain installation and there often is no free player for that component which can be freely distributed or obtained. It is also pretty much impossible to extract the components actually used inside a song from a specific vst instrument for as to make a distributed song smaller.