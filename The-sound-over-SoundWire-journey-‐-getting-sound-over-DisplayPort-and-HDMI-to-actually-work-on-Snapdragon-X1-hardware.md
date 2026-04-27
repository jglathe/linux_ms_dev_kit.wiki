Things that seem easy and normal on Windows can be excessively hard on Linux. For example, sound. On Windows for the last 20 years just a given, it just works. Strange with its settings GUI and controls, a bit quirky with sudden microphone changes nobody can explain, but works out of the box. Also via DisplayPort and HDMI. Except for Samsung displays, but thats's because they traditionally don't have builtin speakers - well, duh. 

Try the same on Linux and you are in a world of hurt very fast. There's lots of components that need to play together. ALSA, PulseAudio, Pipewire, Wireplumber. Soundcard (or SoC) drivers. Speaker protection of digital amplifiers. The topology of all the sources/sinks. The GUI. Usually the distro tries to navigate this minefield, and is quite successful with that, for instance Pop-OS. Still quirky, sometimes. This whole thing seemingly goes into overdrive when you try that on Qualcomm Snapdragon X1/Plus/Elite hardware (x1e80100). There it is a remote processor (Hexagon ADSP) that is crucial for the sound functionality, it does a lot of the processing. And, tbh, after a short while of tinkering with this you wish for a simpler setup, but it is what it is. This has been resolved mostly, but general support on all laptops is still not in sight, because device trees.

It's getting even wilder when you want to utilize the SoundWire component in the display interfaces. When I started tinkering with the Windows Dev Kit 2023, I read up on the DisplayPort interface and read about Soundwire for transmitting digital sound to the display. I thought 'cool, this should be relatively easy'. That was in 2023. Now, with enabling sound via DP / HDMI on the Lenovo T14s, I see a way to pull this off on the WDK, too.

This page describes the components involved, quirks/mitigations and some how-to to set this up on the T14s or related hardware.

# Components Required

## Audioreach Topology File

https://github.com/linux-msm/audioreach-topology/pull/59

## alsa-ucm-conf T14s-Hifi.conf

https://github.com/alsa-project/alsa-ucm-conf/pull/754

## adsp patches in the kernel

## Device Tree patches for your model

 
