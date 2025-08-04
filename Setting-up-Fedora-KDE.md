## Intro, Third Party Repos, Flatpaks
Written Aug 4 2025.

This guide will walk you through setting up RPM Fusion and the proprietary Nvidia driver on Fedora, specifically Fedora KDE. It will also cover ensuring Fedora Flatpaks are not enabled by default, and that Flathub is. Basically, this guide walks you through how I would set up Fedora after installing it. 

The reason you would want RPM Fusion is that that is where most of the proprietary software you can download on Fedora is located, but the developers of Fedora don't include these third party and proprietary packages in the default repositories out of licensing concerns. So essentially, *out of the box the Fedora repositories only ship with open source packages*. This is fine until you need to do something like play games or edit videos. 

There is a similar process for traditional Fedora Workstation, but I will focus this guide on the KDE edition since that's what I have used and am familiar with. If you have a NVIDIA card, this guide is necessary. It also assumes you have sudo privileges. 

Before you do anything, make sure you are updated! Open up Konsole (or your terminal emulator of choice, but for this guide I will use Konsole), and type:
```
sudo dnf update
```
Press Y if prompted, let that update. Or you can update through Discover and then restart to install. Through Konsole is faster.

First things first: Enable third party repositories. If you didn't do that in the welcome center after your first install, open up Welcome Center again and go through it, the final panel should have an option to enable third party repositories.

Now go into Discover and click Settings. This will show you the sources for apps on Discover. If "Fedora Flatpaks" is enabled, disable it, and delete it. Make sure Flathub is enabled, and if it isn't there, press the button that says "Add Flathub" (or something similar to that). You can close out of Discover now.

## Setting up RPM Fusion
Next we are going to set up RPM Fusion. Open up Konsole, and type (or copy paste) the following in order:

```
sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
```

```
sudo dnf config-manager setopt fedora-cisco-openh264.enabled=1
```

```
sudo dnf update @core
```

```
sudo dnf install rpmfusion-\*-appstream-data
```
And with that, you have RPM fusion! It is worth noting that even if rpm fusion shows up in Discover sources, often they wont show up in a Discover search. So for many RPM Fusion packages you will need to search for and install from the command line. That isn't too bad, its just `sudo dnf search <package>` or `sudo dnf install <package>`. You can often find the exact package name for something online if you do a little research beforehand. Basically, I would primarily use Discover to try and find things, and if its not there then I would use Konsole as a backup.

## So you have a NVIDIA card huh?
Assuming you have a modern card, 2014+, the following steps will apply. If it is older, this guide doesn't apply! You will need to research support for those yourself!

If you haven't set up RPM Fusion, **you need to!** Follow the steps above to set that up. From here, run the following in Konsole:

```
sudo dnf install akmod-nvidia
```

```
sudo dnf install xorg-x11-drv-nvidia-cuda
```

```
sudo akmods
```

If the previous commands were successful in installing the NVIDIA drivers, running the following should give an output:
```
modinfo -F version nvidia
```

If you were successful, continue:

```
sudo dnf mark user akmod-nvidia
```

And if you want more extensive CUDA support (which I would highly recommend!!!!), do the following too (if you're far in the future, check the [official guide](https://rpmfusion.org/Howto/CUDA) to see if its updated):

```
sudo dnf config-manager addrepo --from-repofile=https://developer.download.nvidia.com/compute/cuda/repos/fedora41/$(uname -m)/cuda-fedora41.repo
```

```
sudo dnf clean all
```

```
sudo dnf module disable nvidia-driver
```

```
sudo dnf config-manager setopt cuda-fedora41-$(uname -m).exclude=nvidia-driver,nvidia-modprobe,nvidia-persistenced,nvidia-settings,nvidia-libXNVCtrl,nvidia-xconfig
```

```
sudo dnf -y install cuda-toolkit
```

And you should be all set! Now you can install Steam and start gaming and stuff!

Sources (outside of my own trial and error!):

https://rpmfusion.org/Configuration

https://rpmfusion.org/Howto/NVIDIA

https://rpmfusion.org/Howto/CUDA