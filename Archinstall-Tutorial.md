We now have [Archinstall](https://wiki.archlinux.org/title/Archinstall) support!

Since Arch Ports AArch64 comes with `linux` package, it's easier than ever to use archinstall and install any Arch Linux profile you want on your X13s: desktop environment, minimal server, you name it.


1. On another Linux box, download the [archiso installer](https://github.com/ironrobin/archiso-x13s/releases/#latest).
2. Flash a USB Stick with the installer media `dd bs=4M if=archlinux-*--YYYY.MM.DD-aarch64.iso of=<DEV-TARGET> conv=fsync oflag=direct status=progress`
3. Jack the USB into the X13s and boot it. Press F12 when you see the Lenovo logo appear and select your USB device to start.
4. Let it copy to ram. At this point you should have an Arch Linux shell. `ip a` should show a wireless adapter.
5. Connect to the internet: 
    1. `iwctl station wlan0 connect <your-wifi-ssid>`
9. Sync repos `pacman -Syy`
10. Run `archinstall`, configuring it how you like. I will upload my configuration:
<img width="1000" height="750" alt="image" src="https://github.com/user-attachments/assets/cededa69-383a-4f8f-9891-d125cf0bdd64" />

Inspect it closely. Make sure you choose `linux-dtbs` `linux-firmware-qcom` and `alsa-ucm-conf` as extra packages. YMMV if you diverge from this configuration. This tutorial will only support grub bootloader for example.

11. Once the script is done running, choose the option **"chroot into installation for post-installation configuration"**
    
12. `vim /etc/default/grub` Here we use vim to modify the grub default config:
        
        1. Edit `GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 efi=noruntime clk_ignore_unused pd_ignore_unused arm64.nopauth systemd.mask=tpm2.target"`
        2. For dual boot, uncomment `GRUB_DISABLE_OS_PROBER=false`
