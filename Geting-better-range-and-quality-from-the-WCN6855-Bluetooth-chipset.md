# What this is about 
The WCN6855 chipset from Qualcomm is supported on linux with the btqca driver, so you usually get it to run. linux-firmware ships with corresponding firmware. The firmware works, but the available range (and some features regarding audio quality) are varying. With a wide margin. This is due to specific firmware (and probably calibration data) by board revision and SoC type. We try to find these on the Windows partition and provide them to Linux. With the [appropriate patch](https://patchwork.kernel.org/project/bluetooth/patch/20241003-bt-nvm-firmware-v1-1-79028931214f@oldschoolsolutions.biz/) the btqca driver can generate the right firmware name from board id and other parameters and load the "better fitting" firmware. If it's not available, the originally intended firmware is used.

## Where to find the missing firmware
On windows these firmware files are part of the driver package and should be located in `Windows/System32/DriverStore/FileRepository/` on the Windows partition.

![image](https://github.com/user-attachments/assets/f5b0c050-5bf4-4248-bdcb-509b3c4b4648)

As you can see, there's lots of odd named directories in there. The firmware we are looking for is HSP (Headset Profile), and its from Qualcomm, and its Bluetooth, communicating via UART. Depending on the model, not all of these are part of the directory name. So the search might take a few tries to be successful, but looking for qcb* and selecting the newest with at least 10 files in it should do it. 

On Windows Dev Kit 2023 it's this:

![image](https://github.com/user-attachments/assets/1ccef594-428e-45e9-8ca4-10a2024f8e4c)

On HP Omnibook X14 it's this:

![image](https://github.com/user-attachments/assets/d9282da7-9a84-4111-ad11-2b0816394c99)

