You will need:
- A USB Stick (or other potential boot medium)
- A chosen distro and the latest ISO file for that distro downloaded to your computer


## Flashing
WARNING: FLASHING AN ISO TO YOUR STORAGE DEVICE WILL WIPE THE DEVICE. BACK UP DATA BEFORE DOING THIS.

You have a few main options for getting that ISO on that USB.

1. Balena Etcher
    - Balena Etcher is the easiest most straightforward program for flashing ISOs to USBs. You can install it on Windows, MacOS, and Linux from https://etcher.balena.io/#download-etcher
2. Rufus (if you're on Windows & a Nerd)
    - Rufus is a bit more complicated of a program but if you really want to specify a lot of technical details (nerd shit) you will have better luck googling how to use Rufus than following my instructions. It only works on Windows and can be found here https://rufus.ie/en/
3. Ventoy
    - Ventoy allows you to set up a USB to store/flash multiple ISOs. You can set up a dedicated ISO USB with this and just drag and drop new ISO files over to it. Works on Windows and Linux, found here https://www.ventoy.net/en/download.html

All of the above options are pretty straightforward to do, so you will be able to have your bootable USB in no time.

## Booting from the USB
### For most computers
Turn off your computer. When you turn it back on, observe the first screen that appears before it boots into your normal OS. It will usually say something like “Press F2 or DEL to enter BIOS”. Look for if this screen shows a keybind for booting into your boot menu directly, and if not find what keybind you need to press to enter your BIOS. You need to press the keybind before it boots into Windows. If it doesn’t show you which keys to press, common BIOS keys are F2, F12, or Delete. Otherwise look up how to boot based on your motherboard OR attempt to boot directly into BIOS from windows by following the little guide I wrote below.

If you booted directly into your boot menu, select your USB, and it will boot into either your Linux ISO or Ventoy menu, in which case you select your ISO.

If you have booted into your BIOS (not your boot menu), you need to find Boot Priority or Boot Menu. Most computers have a different BIOS so you will need to do a little looking yourself for this. 

Once you have your list of devices, either it will allow you to directly boot into the USB, or you will need to adjust its priority to be the highest position. Save and exit your BIOS/Restart, and it should boot you into your Linux ISO or Ventoy menu.

### BIOS from within Windows
Press the Windows key, type “Recovery Options”, click the Restart Now button next to “Advanced Startup”. Wait for it to restart. Click “Troubleshoot”, “Advanced Options”, “UEFI Firmware Settings”, “Restart”. 

### MacOS
If you are on MacOS, you need to hold Alt/Option when the computer is booting to open the boot menu. Select the USB from there. 

Note: You may need to install specific drivers to get certain features working on Apple computers. For example, my old Macbook Air (5,2) needs the `broadcom-wl` driver to have functional WiFi. Newer M1+ series Macs require Asahi linux currently, and the newest Apple Silicone Macs/Macbooks don’t currently work as far as I know. You need to do your own research into this.
