# Ubuntu Notes

* [How to format a USB drive](#how-to-format-a-usb-drive)


## Links

* [How can I tell Ubuntu to do nothing when I close my laptop lid?](https://askubuntu.com/questions/15520/how-can-i-tell-ubuntu-to-do-nothing-when-i-close-my-laptop-lid)
* [How to format a USB flash drive?](https://askubuntu.com/questions/22381/how-to-format-a-usb-flash-drive)
* [InstallCDCustomization](https://help.ubuntu.com/community/InstallCDCustomization)


## How to format a USB drive {#format}

Insert your USB drive and use `lsblk` to find the USB drive device name. In this
example, the device name is "`sdb`" and there's a partition with the device name
"`sdb1`".

```
CarbonX1$ lsblk | grep "NAME\|disk\|part"
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sdb           8:16   1  28.9G  0 disk
└─sdb1        8:17   1  28.9G  0 part /media/erikstaats/FBC4-B4E5
nvme0n1     259:0    0   477G  0 disk
├─nvme0n1p1 259:1    0   512M  0 part /boot/efi
└─nvme0n1p2 259:2    0 476.4G  0 part /
CarbonX1$
```

Before formatting the drive, all mountpoints must be unmounted.

```
CarbonX1$ df | grep "Filesystem\|sdb"
Filesystem     1K-blocks    Used Available Use% Mounted on
/dev/sdb1       30261808      16  30261792   1% /media/erikstaats/FBC4-B4E5
CarbonX1$ sudo umount /dev/sdb1
CarbonX1$
```

Use `dd` with device `/dev/sdb` to zero out the drive.

```
CarbonX1$ time (sudo dd status=progress if=/dev/zero of=/dev/sdb bs=4k && sync)
30992908288 bytes (31 GB, 29 GiB) copied, 1393 s, 22.2 MB/s
dd: error writing '/dev/sdb': No space left on device
7569409+0 records in
7569408+0 records out
31004295168 bytes (31 GB, 29 GiB) copied, 2415.45 s, 12.8 MB/s

real    40m15.480s
user    0m4.439s
sys     1m2.432s
CarbonX1$
```

Use `fdisk` to create a partition table and add a partition. In this example,
the "`o`" command is used to create a DOS partition table.

The "`n`" command is used to create a new partition. The default partition
options will create a partition filling the entire storage.

Finally, the "`w`" command is used to write the partition table and exit.

```
CarbonX1$ sudo fdisk /dev/sdb
[sudo] password for erikstaats:

Welcome to fdisk (util-linux 2.31.1).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Device does not contain a recognized partition table.
Created a new DOS disklabel with disk identifier 0xa4cb8b64.

Command (m for help): o
Created a new DOS disklabel with disk identifier 0x047e380b.

Command (m for help): n
Partition type
   p   primary (0 primary, 0 extended, 4 free)
   e   extended (container for logical partitions)
Select (default p):

Using default response p.
Partition number (1-4, default 1):
First sector (2048-60555263, default 2048):
Last sector, +sectors or +size{K,M,G,T,P} (2048-60555263, default 60555263):

Created a new partition 1 of type 'Linux' and of size 28.9 GiB.

Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.

CarbonX1$ lsblk | grep "NAME\|disk\|part"
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sdb           8:0    1  28.9G  0 disk
└─sdb1        8:1    1  28.9G  0 part
nvme0n1     259:0    0   477G  0 disk
├─nvme0n1p1 259:1    0   512M  0 part /boot/efi
└─nvme0n1p2 259:2    0 476.4G  0 part /
CarbonX1$
```

Use `mkfs.vfat` to format the partition for FAT format.

```
CarbonX1$ sudo mkfs.vfat /dev/sdb1
mkfs.fat 4.1 (2017-01-24)
CarbonX1$
```

Use `mlabel` to set the drive label.

```
CarbonX1$ sudo mlabel -i /dev/sdb1 ::"Eriks Drive"
CarbonX1$
```

Eject, remove, and reinsert the drive.

```
CarbonX1$ sudo eject /dev/sdb1
CarbonX1$ lsblk | grep "NAME\|disk\|part"
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sda           8:0    1  28.9G  0 disk
└─sda1        8:1    1  28.9G  0 part /media/erikstaats/ERIKS DRIVE
nvme0n1     259:0    0   477G  0 disk
├─nvme0n1p1 259:1    0   512M  0 part /boot/efi
└─nvme0n1p2 259:2    0 476.4G  0 part /
CarbonX1$
```

