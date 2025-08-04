Last Verified: Aug 1, 2025
## Intro

Arch is different from most distros in that when you are installing it boots you into a terminal instead of a graphical environment.

There is a new Arch .iso every month, and I highly recommend always using the latest one. You will find the Arch ISO at https://archlinux.org/download/. You can either torrent the Arch ISO by clicking on the Magnet Link under the section titled “BitTorrent Download (recommended)” or you can direct download the ISO from one of the mirrors, preferably one near your physical location (so if you live in the US, a US mirror for example). See [Flashing to and Booting From a USB](https://github.com/katzerax/.dotfiles/wiki/Flashing-to-and-Booting-From-a-USB) for how to put this ISO on a disk and how to get into the live environment. Note: You may want to keep this USB around for later in case you mess up your Arch system and want to recover it.

There are 2 primary methods of installing Arch Linux. The first is completely manually, following the [Arch Installation Guide](https://wiki.archlinux.org/title/Installation_guide). The second is by using the `archinstall` command. I typically use and recommend `archinstall`, and I will recommend to do so in this document as well, but if you do use it, it is highly important to have read the standard manual installation guide and understand how it works so that you understand what `archinstall` does, and know what you need to do before using `archinstall`, as well as troubleshoot `archinstall` if something goes wrong. Arch is NOT beginner friendly and never tries to be, it is up to you (and volunteers who might try to help you if you ask for it) to fix the problems you will run into. 

A couple key things to note about the Arch Live Environment:
- You are automatically root in the ISO environment, so you don’t need to use sudo here
- You may in some instances need to generate a new pacman key after connecting to internet (should be `pacman-key --init` but don’t quote me on it, only do it if things are failing to install)
- You need internet to proceed

## Internet
If you have Ethernet plugged in, congrats, you have internet, you can skip past this next part. If you don't have Ethernet, you can set up Android USB WiFi Tethering, OR you can do the following to connect to WiFi using your hardware:
Enter iwctl mode:
```
iwctl
```
Scan for local WiFi hardware (take note of your WiFi adapter):
```
device list
```
Use your device to scan for stations (replace wlan0 with your device):
```
station wlan0 scan
```
Display a list of the networks that you scanned for:
```
station wlan0 get-networks
```
Connect to your network:
```
station wlan0 connect SSID
```
Enter your password... Then Ctrl+C to exit IWD.

## Installing
Alright so you have Internet. Now to the installing.
First we synchronize the repositories:
```
pacman -Syy
```
Then we check if theres a newer version of `archinstall` (by installing archinstall):
```
pacman -S archinstall
```
Then we run `archinstall`:
```
archinstall
```
You will need to know how you want to set up your Arch system here! So the specifics are really up to you. But, if you want some personal recommendations, I tend to do the following, though one might find ext4 easier to use:

Mirrors And Repositories 
- Select Region
    - Your Region

- Optional Repositories
    - Enable Multilib

Disk Configuration
- Partitioning
    - Use a best effort default partition layout
        - Select device (it will wipe this device when you install)
            - btrfs (or ext4)
                - Yes for subvolumes
                    - Use compression
- Btrfs snapshots
    - Snapper

Swap
- Swap on zram: enabled

Bootloader
- Grub

Hostname
- Device Name

Root Password
- set this

User Account
- Make one with sudo privileges

Profile
- Type
    - Desktop
        - KDE Plasma
- Graphics Driver
    - Nvidia (Open Kernel Module for Newer GPUs) (I use this for my RTX 4070, obviously choose the best driver for your hardware. Don't use the Nouveau driver if you plan on gaming on Nvidia.
- Greeter
    - SDDM

Applications
- Bluetooth
    - Enabled
- Audio
    - Pipewire (always use pipewire)

Network Configuration
- Use NetworkManager

Additional Packages
 - You may want to install at least a web browser from here. Not necessary though, can always install stuff later.

Time Zone
- Set your time zone

Automatic Time Sync (NTP)
- Enabled

In any case, when you have your configuration set up, press "Install", and it'll wipe the drive you put in Disk Configuration and install Arch fresh to it. When that is done, press Reboot, and it will reboot into your Arch installation. 

## SDDM Fix
Note for KDE Users: At first, the SDDM/Login screen will use the fallback theme instead of Breeze. You can fix this by going into System Settings, Colors & Themes, Login Screen (SDDM), click "Breeze", and click Apply.

## Nvidia DRM Modeset
NOTE: According to the [Arch Wiki](https://wiki.archlinux.org/title/NVIDIA#DRM_kernel_mode_setting), "Starting from [nvidia-utils](https://archlinux.org/packages/?name=nvidia-utils) 560.35.03-5, DRM defaults to enabled." If you installed through Archinstall and selected "NVIDIA (Open Kernel Module)", it will have installed `nvidia-open-dkms` on a version *after* 560, so the steps below **are probably completely unecessary.** To check if DRM is currently enabled, run `sudo cat /sys/module/nvidia_drm/parameters/modeset`. If the output is "Y", you **need not proceed**. I would even encourage you NOT TO if the output is Y. _**Messing with kernel parameters is an easy way to brick your system!**_

IF the output is "N", you will need to enable DRM, assuming you don't plan on primarily using the Nouveau driver. The following steps will walk you through doing that.

Set the kernel parameter `nvidia_drm.modeset=1`. To do it with Grub or systemd-boot:
### Grub
Edit /etc/default/grub, find the `GRUB_CMDLINE_LINUX_DEFAULT=""` line, if there isnt any options just put `nvidia_drm.modeset=1` between the quotes, if there are options there append `nvidia_drm.modeset=1` to the other options with a space in between, e.x: 
```
GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet splash nvidia_drm.modeset=1"
```
Save the file, then run:
```
sudo grub-mkconfig -o /boot/grub/grub.cfg
```
And you should be all set.

### systemd-boot
You'll need to look in /boot/loader/entries/ for, well, your systemd-boot entries. By default, the entry should look roughly like so:
```
title   Arch Linux
linux   /vmlinuz-linux
initrd  /initramfs-linux.img
options root=PARTUUID=<your-root-partition-uuid> rw
```
Append nvidia_drm.modeset=1 to your options line, space in between it and the previous options. I.e:
```
title   Arch Linux
linux   /vmlinuz-linux
initrd  /initramfs-linux.img
options root=PARTUUID=<your-root-partition-uuid> rw nvidia-drm.modeset=1
```
And you should be all set.