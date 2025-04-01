From LinuxBelow is the procedure for creating a bootable USB flash drive with Windows 11.

The same process should also work with any HDD/SSD connected to your system.

**Download Windows 11 image**

[https://www.microsoft.com/software-download/windows11](https://www.microsoft.com/software-download/windows11?ref=nixaid.com)

**Plug your USB flash drive**

Linux detected `/dev/sda` as the USB stick, in your case it will most likely take a different name.

**Format your USB flash drive**

Work as root account and make sure to replace `/dev/sda` with your USB flash drive ! Use `lsblk` and `dmesg | tail -50` commands to locate your USB flash drive.

```
wipefs -a /dev/sda
```
```
parted /dev/sda
(parted) mklabel gpt                                                      
(parted) mkpart BOOT fat32 0% 1GiB
(parted) mkpart INSTALL ntfs 1GiB 10GiB
(parted) quit
```

**Check the drive layout now**

In my case I've used 100% instead of 10GiB when created the "INSTALL" ntfs partition - mkpart INSTALL ntfs 1GiB 100%. But you can use anything that should be larger than 6 GiB to fit the data from Windows ISO image.


```
parted /dev/sda unit B print
```

should return something like:

```
Model: SanDisk Extreme (scsi)
Disk /dev/sde: 62742792192B
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start        End           Size          File system  Name     Flags
 1      1048576B     1073741823B   1072693248B                BOOT     msftdata
 2      1073741824B  62742593535B  61668851712B               INSTALL  msftdata
```

**Mount Windows ISO somewhere**

I mounted it to /mnt/iso directory:

```
mkdir /mnt/iso
mount /home/<your user>/Downloads/Win11_English_x64v1.iso /mnt/iso/
```

**Format 1st partition of your USB flash drive as FAT32**
```
mkfs.vfat -n BOOT /dev/sda1
mkdir /mnt/vfat
mount /dev/sda1 /mnt/vfat/
```

**Copy everything from Windows ISO image except for the sources directory there**
```
rsync -r --progress --exclude sources --delete-before /mnt/iso/ /mnt/vfat/
```

**Copy only boot.wim file from the sources directory, while keeping the same path layout**
```
mkdir /mnt/vfat/sources
cp /mnt/iso/sources/boot.wim /mnt/vfat/sources/
```

**Format 2nd partition of your USB flash drive as NTFS**
```
mkfs.ntfs --quick -L INSTALL /dev/sda2 
mkdir /mnt/ntfs
mount /dev/sda2 /mnt/ntfs
```

**Copy everything from Windows ISO image there**
```
rsync -r --progress --delete-before /mnt/iso/ /mnt/ntfs/
```

**Unmount the USB flash drive and Windows ISO image**
```
umount /mnt/ntfs
umount /mnt/vfat
umount /mnt/iso
sync
```

**Power off your USB flash drive**
```
udisksctl power-off -b /dev/sda
```