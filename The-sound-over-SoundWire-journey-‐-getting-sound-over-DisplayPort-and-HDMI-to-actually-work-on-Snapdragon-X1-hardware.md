Things that seem easy and normal on Windows can be excessively hard on Linux. For example, sound. On Windows for the last 20 years just a given, it just works. Strange with its settings GUI and controls, a bit quirky with sudden microphone changes nobody can explain, but works out of the box. Also via DisplayPort and HDMI. Except for Samsung displays, but thats's because they traditionally don't have builtin speakers - well, duh. 

Try the same on Linux and you are in a world of hurt very fast. There's lots of components that need to play together. ALSA, PulseAudio, Pipewire, Wireplumber. Soundcard (or SoC) drivers. Speaker protection of digital amplifiers. The topology of all the sources/sinks. The GUI. Usually the distro tries to navigate this minefield, and is quite successful with that, for instance Pop-OS. Still quirky, sometimes. This whole thing seemingly goes into overdrive when you try that on Qualcomm Snapdragon X1/Plus/Elite hardware (x1e80100). There it is a remote processor (Hexagon ADSP) that is crucial for the sound functionality, it does a lot of the processing. And, tbh, after a short while of tinkering with this you wish for a simpler setup, but it is what it is. This has been resolved mostly, but general support on all laptops is still not in sight, because device trees.


<img width="250" height="512" alt="LinuxSound" src="https://github.com/user-attachments/assets/1fc488e6-9266-4cfc-b93b-77b313a5e399" />


It's getting even wilder when you want to utilize the SoundWire component in the display interfaces. When I started tinkering with the Windows Dev Kit 2023, I read up on the DisplayPort interface and read about Soundwire for transmitting digital sound to the display. I thought 'cool, this should be relatively easy'. That was in 2023. Now, with enabling sound via DP / HDMI on the Lenovo T14s, I see a way to pull this off on the WDK, too.

This page describes the components involved, quirks/mitigations and some how-to to set this up on the T14s or related hardware.

# Components Required

The solution to this issue is quite scattered, nothing is in one place. As far as I can tell, you need all components to make it work (like, at all). 

## Audioreach Topology File


The topology file is the key to access the displayport endpoints. Based on the [work](https://github.com/linux-msm/audioreach-topology/pull/56) of @QTI-Quill I derived a version for the T14s audio setup which has 2 speakers, headphone, 2 DMICs and 3 displayport endpoints. Following the example I added the displayport sinks with independent MultiMedia streams and mixers. That setup can be handled by the adsp and reduces conflicts with the headphone/speaker path.

Meanwhile there are topologies for the [T14s](https://github.com/linux-msm/audioreach-topology/pull/59) and [Windows Dev Kit 2023 (SC8280XP)](https://github.com/linux-msm/audioreach-topology/pull/61) available.

## Device Tree patches for your model

To make use of the available topology, we need DisplayPort DAI definitions to connect the mdss_dp ports to the DISPLAY_PORT_RX devices in the topology. They need to be there, otherwise no sound via display. A curiosity I've seen is an Ubuntu 26.04 install on the Ideapad 5 2in1 which simply shows all available dp outputs as devices. Since the dt has no dp DAI links yet, they would never work - quite the letdown, IMO.

<img width="245" height="258" alt="ideapad5_audio_cropped" src="https://github.com/user-attachments/assets/563d2d62-39fe-4fe1-a62d-3e0afee84262" />

So to not end up there we need the DisplayPort DAIs in the device tree.

```
	sound {
		compatible = "qcom,x1e80100-sndcard";
...
		displayport-0-dai-link {
			link-name = "DisplayPort0 Playback";

			codec {
				sound-dai = <&mdss_dp0>;
			};

			cpu {
				sound-dai = <&q6apmbedai DISPLAY_PORT_RX_0>;
			};

			platform {
				sound-dai = <&q6apm>;
			};
		};

		displayport-1-dai-link {
			link-name = "DisplayPort1 Playback";

			codec {
				sound-dai = <&mdss_dp1>;
			};

			cpu {
				sound-dai = <&q6apmbedai DISPLAY_PORT_RX_1>;
			};

			platform {
				sound-dai = <&q6apm>;
			};
		};

		displayport-2-dai-link {
			link-name = "DisplayPort2 Playback";

			codec {
				sound-dai = <&mdss_dp2>;
			};

			cpu {
				sound-dai = <&q6apmbedai DISPLAY_PORT_RX_2>;
			};

			platform {
				sound-dai = <&q6apm>;
			};
		};
...
&mdss_dp0 {
	sound-name-prefix = "DisplayPort0";

	status = "okay";
};
...
&mdss_dp1 {
	sound-name-prefix = "DisplayPort1";

	status = "okay";
};
...
&mdss_dp2 {
	sound-name-prefix = "DisplayPort2";

	status = "okay";
};
```

The structure usually should be the same everywhere, adding this interface to use for the sound driver on all available display ports (except internal panel). For T14s this definition is already upstream.

## alsa-ucm-conf T14s-Hifi.conf

https://github.com/alsa-project/alsa-ucm-conf/pull/754

## adsp patches in the kernel

[Those](https://lore.kernel.org/all/20260402081118.348071-1-srinivas.kandagatla@oss.qualcomm.com/) are already upstream when you are on 7.0, [a mitigating patch for sc8280xp](https://lore.kernel.org/all/20260514090607.2435484-1-srinivas.kandagatla@oss.qualcomm.com/) will be included in 7.1. The patches are required, though, for the bigger topologies that the independent streams generate. I managed to patch a subset of this into my 6.19 tree, working well, too.

## other fun patches for sound in the kernel
 
