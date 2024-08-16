
# Preparation
## Create a live usb
For Ubuntu, you can choose your favourtie [flavour](https://ubuntu.com/desktop/flavours) and follow the link to dowload an iso file.

From it your can create a live usb. if you create your live usb  from windows you can you use [rufus](https://rufus.ie/en/) otherwise [UNetbootin](https://unetbootin.github.io/) is a good alternative.

Follwing the recomended settings on both software should work like a charm.


## Bios
check the bios to ensure that the booting from a usb drive is enabled.


# Installation
Boot on the live usb you juste created and start by selecting your keybord layout and follow the differents instruction to connect to Wi-Fi


## Full disk

when ask choose : 
* install third party sowtware for graphics and Wi-Fi hardware
* download and install support for addition media formats

Choose "Erase disk and install Ubunutu Budgie" in "Advanced features" (or options) tick the box "Use LVM and encryption" then you will be asked for a passpharse that will be asked every time you boot your PC.

You can then follow the installer with account name and passwaord, Timezone and others.

### activate hibernation

first increase the swapfile, first use `sudo swapon -s`

the type the foilloing commands with the filename 
```
# Turn swap off
sudo swapoff -a

# Together, they define the size. In this case 32GiB.
sudo dd if=/dev/zero of=/swapfile bs=1G count=32

sudo mkswap /swapfile  # Set up a Linux swap area
sudo swapon /swapfile  # Turn the swap on
```

here is the recomended space for swap hibernation

| Amount of RAM in the system | Recommended swap space | Recommended swap space if allowing for hibernation |
| --- | --- | --- |
| ⩽ 2 GB | 2 times the amount of RAM | 3 times the amount of RAM |
| > 2 GB – 8 GB | Equal to the amount of RAM | 2 times the amount of RAM |
| > 8 GB – 64 GB | At least 4 GB | 1.5 times the amount of RAM |
| > 64 GB | At least 4 GB | Hibernation not recommended |


Toconfigure GRUB you wil need to get the system partition name, run the command below, and check the one mounted on “/”:
```
df -h
```

Then, you need to run one more command to get the offset of the Swap file (replace ‘/swapfile’ in command according to the filename. It’s ‘/swap.img’ in my case in 24.04) and copy the start number under physical_offset:
```
sudo filefrag -v /swap.img
```

Open the file `/etc/default/grub.` and change the line staring with `GRUB_CMDLINE_LINUX_DEFAULT` from something like : 
```
quiet splash
```
to
```
quiet splash resume=/dev/partion_name resume_offset=number_for_file_offset
```

the run : 
```
sudo update-grub
```


## Dual Boot OR Manual install
TODO but keep in mind that encryption is mandatory

