## Intro
Your Linux install most likely has a fstab file located at `/etc/fstab`. This file is responsible for automatic storage mounting at system boot. You may find it annoying to have to authorize mounting a drive every time you want to access it after a reboot, this solves that issue.

First, take a look at your drives and their UUIDs by running:
```
lsblk -f
```
Keep that tab open, we'll come back to it.

In a new tab, using your editor of choice with root privileges, take a look at `/etc/fstab`. There should be an entry or a few already. They likely have entries that look like:
```
UUID=<your-drives-uuid> /(mount point) <filesystem type> <options> <”dump” utility, almost always 0> <filesystem check order on boot (options: 0,1,2. 0 is skipped)>
```

We're gonna make a hypothetical ext4 drive for this guide. It will have the UUID of 12345abcd6789. 

Every drive needs a mount point. When you mount a drive through a file browser instead of through fstab it will usually mount that drive to `/run/media/<username>/<drive UUID>`. I don't really like that, so I tend to mount my drives to subdirectories of /mnt/. You can really mount them wherever though. But say you want to do it how I do it, we need to make a mountpoint folder under /mnt/. So:
```
sudo mkdir -p /mnt/myseconddrive
```
You can name the folder whatever you want but I would advise against putting spaces and special characters in the name because it makes things more complicated.

To add a new drive to your fstab, you need the UUID from earlier when you ran `lsblk -f`. Go back to the other tab and grab the UUID of the drive you want to automatically mount at boot. In our case it is 12345abcd6789.

Switch back to your editor which should currently have /etc/fstab open (with sudo privileges), and add an entry like so:
```
UUID=12345abcd6789 /mnt/myseconddrive ext4 defaults 0 2
```

Save and exit the file! You can test this without restarting by making sure the drive is currently unmounted, and then running:
```
sudo mount -a
```
If there is an error, make sure to fix it! **A Faulty FSTAB can stall your boot!** If you restart and that does happen, it should time out after about 90 seconds or so and then boot normally, but that depends on your distro. 

You don't necessarily have to use UUID, and in some cases you just can't. You can often use the device path instead, such as /dev/sda1. This is ill advised though if you have a UUID on hand, because the device path might change but the UUID won't unless the drive is wiped. For swapfiles, you mount the file location instead of the UUID. You can mount network shares too using their IP. For Swap, see [Swap Shenanigans](https://github.com/katzerax/.dotfiles/wiki/Swap-Shenanigans). If you want to fstab network shares, you'll need to look into how to do that yourself. That is a bit too advanced for this guide.