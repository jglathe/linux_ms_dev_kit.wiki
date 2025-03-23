Having a laptop with Linux is way more fun with working audio. Can confirm. After a lot of hesitation I finally managed to enable audio via internal speakers on the HP Omnibook X14. which is nice :notes:

# Components required
- new-ish Linux kernel, anything from 6.13 on should do. I did my bringup with 6.14-rc7
- a topology file from the [audioreach repository](https://github.com/jglathe/audioreach-topology/tree/jg/hp-omnibook-x14)
- updated [alsa ucm config files](https://github.com/jglathe/alsa-ucm-conf/tree/jg/hp-omnibook-x14)
- some setup symlinks
The files required are not yet upstream, I hope they will eventually be there.

## Obtaining and setup of the topology file
