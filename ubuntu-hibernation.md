# Activate hibernation 
Out of the box hibernation might be available after installation, here is the steps to activate it. This procedure is working for Ubuntu 24.04 with swap.img file as swap (not for swap partition, it's compatible with "erase all disk" option of Ubuntu installation)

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

Then, you need to run one more command to get the physical offset of the Swap file:
```
sudo filefrag -v /swap.img | awk '{ if($1=="0:"){print $4} }'
```

Open the file `/etc/default/grub.` and change the line staring with `GRUB_CMDLINE_LINUX_DEFAULT` from something like : 
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
```
to
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash resume=/dev/partion_name resume_offset=number_for_file_offset"
```

the run : 
```
sudo update-grub
```

And finally reboot your computer

## Correction Ubuntu 24.04 (until [this bug](https://bugs.launchpad.net/ubuntu/+source/systemd/+bug/2057687) is fixed)
after reboot try and run
```
sudo systemctl hibernate
```
if return you and error "Call to Hibernate failed: Invalid argument" you can follow this steps. run 
```
lsblk
```

and copy the last number (in my case 251:1)
![image](https://github.com/user-attachments/assets/b9b8c8d4-abd5-466f-8ec2-085e70d204ee)


Insert this value to the the file `/sys/power/resume`
```
sudo sh -c "echo 252:1 > /sys/power/resume"
```

Copy also the following value into `/etc/tmpfiles.d/hibernation_resume.conf` as the content of `/sys/power/resume` will reset after reboot:
```
#    Path                   Mode UID  GID  Age Argument
w    /sys/power/resume       -    -    -    -   252:1
```

## Enalbe hibernate from UI
first install polkitd-pkla
```
sudo apt install polkitd-pkla
```

then create the file 
```
sudo mkdir -p /etc/polkit-1/localauthority/50-local.d
```

and put the following content into it
```
[Re-enable hibernate by default in upower]
Identity=unix-user:*
Action=org.freedesktop.upower.hibernate
ResultActive=yes

[Re-enable hibernate by default in logind]
Identity=unix-user:*
Action=org.freedesktop.login1.hibernate;org.freedesktop.login1.handle-hibernate-key;org.freedesktop.login1;org.freedesktop.login1.hibernate-multiple-sessions;org.freedesktop.login1.hibernate-ignore-inhibit
ResultActive=yes
```



