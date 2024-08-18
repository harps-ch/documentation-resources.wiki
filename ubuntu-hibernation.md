# Activate hibernation
Out of the box hibernation might be available after installation, here is the steps to activate it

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
