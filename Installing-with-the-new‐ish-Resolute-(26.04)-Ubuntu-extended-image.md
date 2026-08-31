There are new images that I occasionally [upload](https://drive.google.com/drive/folders/1sc_CpqOMTJNljfvRyLG-xdwB0yduje_O) that are based on the [Ubuntu 26.04 LTS (Resolute Raccoon) Daily Build](https://cdimage.ubuntu.com/daily-live/pending/) arm64 image. If it works, it allows installation on X1-based laptops, the ones already supported upstream, and quite a list of devices that are not yet upstreamed.
This works so well one is inclined to believe the "Installation was succesful" message at the end, even for the models that have a dedicated boot entry. But well, there is some post-installation work necessary, and it is actually easiest to do that before the reboot where you would find out that it doesn't work ootb.

# Why???
The ISO boots with a kernel that is built with [stubble](https://github.com/ubuntu/stubble), a DTB loading kernel stub. It has a list of HWIDs and a list of DTBs built into the kernel image, and can detect the model it is booted on. It selects the appropriate DTB file from the ones linked-in. For unsupported and "special" models, it doesn't know what to do, and just boots with an empty DTB, which invariably fails. The extended ISO adds menu entries and DTB files for the models the kernel can/should support, but doesn't have a DTB or HWIDs for. For this, the grub.cfg is extended with menu entries, and the DTB files are copied into the root directory. The rest of the ISO is not touched, especially not the casper/squashfs part. This lets the ISO boot these extra DTBs and if all goes well, install the OS on the SSD. The general setup with stubble is for grub without additionally specifying the device tree. But for the additional DTBs this line in the grub boot entries is required, or it won't boot.  

## A word on creating the USB medium

This appears to be a little critical, as in how it is created. Normally, the ISO should just get written raw to an USB stick of appropriate size (16GB minimum). On Linux, just using dd (after uncompressing the image) or the disks tool will do nicely. On Windows, however, I would probably instinctively turn to Rufus and avoid Balena Etcher. Which appears to be wrong (as in doesn't work as epected). 

### **Symptom: KERNEL_PKG partition is there but can't be mounted or is empty**
That one makes the post-install work way harder. You don't get the required dtb from the ISO (it is locked out), and you can't really download a kernel to install as you don't have easily accessible disk space. Better to create a working stick and try the install again.

### **My results:**

Rufus: Use dd mode to write the ISO.

Balena Etcher: Works.

# How

**Remember we just installed the OS on the SSD. An optimal moment to make the changes described here. If you say "screw it, I do it later", put at least the devicetree statement into your grub.cfg and copy over the required DTB file from the KERNEL_PKG partition on the ISO to `/boot/`. This way it at least will boot after rebooting, but its not maintenance-safe.**

The way out of it is either installing a stubble-enabled kernel that knows the HWIDs and DTB to handle it, or to set up flash-kernel with explicit machine and desired DTB specification to automate the grub modification. The first case is true with [my kernel builds](https://drive.google.com/drive/folders/1Lps5o3FXroAJFDiKj18vutJbC1uld49s) and some models like Ideapad 5, Vivobook S15 x1p42100 variant, but definitely not for all (and it feels like its accelerating, which is actually a good thing). The second option can work for all models, btw, and also for EL2 setups.

## Where is our newly installed system?

Before rebooting, it is still mounted on `/target/`. We're making use of this.

## Getting the DTB onto our new system

This step is very important for all cases IMO, it ensures a better fallback option. We need the DTB if things go wrong, or we intend not to install a custom kernel.

- mount the KERNEL_PKG partition from the image. Easiest by just klicking the KERNEL_PKG drive icon. It shows up on `/run/media/ubuntu/KERNEL_PKG` (or some guid of the ext4 filesystem). 
- copy over the desired dtb in a shell: `sudo cp /run/media/ubuntu/KERNEL_PKG/<your dtb> /target/boot/`

Even if we're using a new kernel later I would recommend to wire up the copied-over dtb to the boot entry. Since we can't rely on anything else to be installed (or work as we want it), we do this manually on every boot entry in `/target/boot/grub/grub.cfg`.

- add an additional line at the end of all Linux boot entries you find: `devicetree	/boot/<your dtb>`

The normal settings of the kernel installed by the installer will result in falling back to this statement when the hardware cannot be identified by Stubble. This ensures the installation boots, regardless of other things we try.

With that we're ready to install a custom kernel and / or set up flash-kernel for better maintenance behaviour.

## Installing a new kernel

To install a new kernel, we need to chroot into the new system (we're still running on the Live image). This is still mounted sort of ready-to-use on `/target/`. To make the install work, we need a few additional mounts:

`for i in /dev /dev/pts /proc /sys /run; do sudo mount -B $i /target/$i; done`

and chroot into `/target/`: `sudo chroot /target/`

now change to the kernel in KERNEL_PKG or download the one you want to use:

`cd /run/media/ubuntu/KERNEL_PKG/kernel/`

This should contain (sort of) the newest kernel packages. Install all of them:

`dpkg -i *.deb`

We can use "install all" since there's nothing else in this directory. It has proven to be the most reliable way to do it this way.

After install we're ready to reboot if the kernel supports the model you have via stubble. To make sure it works, you can also install flash-kernel.

## Using flash-kernel

flash-kernel needs to be set up after installing it with apt. The best way I found is to:
- set up a local /etc/flash-kernel/db file (which is there but empty after installing it),
- set up a local /etc/flash-kernel/machine file with the model designation from the DTB.

For example, the local db file looks like this:

```
# To override fields include the Machine field and the fields you wish to
# override.
#
# e.g. to override Boot-Device on the Dreamplug to sdb rather than sda
#
#Machine: Globalscale Technologies Dreamplug
#Boot-Device: /dev/sdb1

Machine: Lenovo ThinkPad T14s Gen 6 (OLED) EL2
Kernel-Flavors: any
DTB-Id: qcom/x1e78100-lenovo-thinkpad-t14s-oled-el2.dtb
```
For inspiration you can also take a look into `/usr/share/flash-kernel/db`. X1 models are usually not there, though.

The `/etc/flash-kernel/machine` file looks like this:

```
Lenovo ThinkPad T14s Gen 6 (OLED) EL2
```

As you can see, the name needs not to be the same as in the DTS file (which you normally don't know unless you look into the repo), you can define your own name. With that in place, you can safely update the system or install newer kernels, the flash-kernel hooks will take care of adding the required devicetree line to the grub menu entries.
After setting up, you should run: `sudo flash-kernel`. This should add the devicetree statement to `/boot/grub/grub.cfg`. That's it.