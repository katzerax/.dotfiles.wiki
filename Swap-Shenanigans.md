## Intro
This page is intended to help you set up Swap on your system (or increase it or remove it). Swap is basically like your RAM except its physically located on your storage device. It is then in practice an extension of your RAM. The Linux Kernel handles putting low priority processes into Swap, especially when your RAM is being used up heavily. The degree of aggression to which the kernel does this depends on the "swappiness" level. 

Most Distros will include *some* swap with your install, typically some on ZRAM and maybe an actual swapfile too, it really depends on the distro. Swap on ZRAM means theres a small section of your RAM that is allocated specifically to Swap, its compressed so you can get more data out of it. There is also Swap partitions, where you partition off a part of your disk to act as Swap. This guide will mostly just cover swapfiles and not Swap on ZRAM or Swap Partitions. It also won't cover setting swappiness. I think the default kernel parameter for swappiness is fine for most people but if you need to change that it depends on your distro! For Arch you can see how to do that here: https://wiki.archlinux.org/title/Swap#Swappiness

First you need to know your system's root filesystem. If you're using a modern Linux Distro, it is likely 1 of 2 options; ext4 or btrfs. I will be covering both of these. If you have a different filesystem you may need to look externally for how to set up Swap, but it is likely that it will resemble the ext4 section.

You can see your current memory and Swap usage by running:
```
free -h
```
And you can see the location of existing Swap with:
```
swapon --show
```
You can add additional Swap to existing Swap without issue, you just have to make sure you update your [Fstab](https://github.com/katzerax/.dotfiles/wiki/Fstab) file accordingly. 

## Swap Creation
### EXT4
Ext4 swap creation is pretty straightforward. For organizing/standardizing sake, I will make a swapfile in /swap/ named swapfile. Many distros that come with ext4 have a swapfile located at /swapfile. See the Swap Deletion section at the bottom of this guide if you want to move your existing swap to this directory (just delete and remake it following this section, and don't forget to either delete, comment out, or modify the existing fstab entry).

Make a /swap folder:
```
sudo mkdir -p /swap/
```
Use fallocate to create a 10g swapfile (adjust to your needs):
```
sudo fallocate -l 10G /swap/swapfile
```
Set the permissions so that only the root user can read/write to it:
```
sudo chmod 600 /swap/swapfile
```
Mark the swapfile as swap:
```
sudo mkswap /swap/swapfile
```
Enable the swap file:
```
sudo swapon /swap/swapfile
```
And then add the following entry into /etc/fstab:
```
/swap/swapfile none swap sw 0 0
```
### BTRFS
Btrfs needs to have its own separate section because of its subvolumes. If you try to set up swap in the traditional way (see ext4^) it will fail to create snapshots. If you make a subvolume and then set up a btrfs swapfile inside that subvolume, then you can do snapshots just fine as those snapshots will ignore your swapfile. This guide will set up a subvolume at /swap, which will act as a directory for swapfiles, and for all intensive purposes I will just name the swapfile we create "swapfile".  

To create a swap subvolume /swap (only needs to be done once, or if it already exists skip this):
```
sudo btrfs subvolume create /swap
```
Making a btrfs swapfile at /swap/swapfile (assuming 10g is your wanted size, adjust as needed):
```
sudo btrfs filesystem mkswapfile --size 10g /swap/swapfile
``` 
Turn the Swap on:
```
sudo swapon /swap/swapfile
```
And then add the following entry into /etc/fstab:
```
/swap/swapfile none swap defaults 0 0
```

## Swap Deletion
First turn off the Swapfile:
```
sudo swapoff /swap/swapfile
```
Then delete the file:
```
sudo rm /swap/swapfile
```
Finally, remove or comment out the Fstab entry for the swapfile.
