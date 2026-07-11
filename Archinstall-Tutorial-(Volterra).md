We now have experimental [Archinstall](https://wiki.archlinux.org/title/Archinstall) support!

It's easier than ever to use archinstall and install any Arch Linux profile you want on your X13s: desktop environment, minimal server, you name it.

0. Make sure "Linux" option is enabled in the BIOS
1. On another Linux box, download the [archinstall-alpha-v1 archiso installer](https://github.com/ironrobin/archiso-x13s/releases/tag/archinstall-alpha-v1).
2. Flash a USB Stick with the installer media `dd bs=4M if=archlinux-*--YYYY.MM.DD-aarch64.iso of=<DEV-TARGET> conv=fsync oflag=direct status=progress`
3. Jack the USB into the X13s and boot it. Press F12 when you see the Lenovo logo appear and select your USB device to start.
4. Let it copy to ram. At this point you should have an Arch Linux shell. `ip a` should show a wireless adapter.
5. Connect to the internet: 
    1. `iwctl station wlan0 connect <your-wifi-ssid>`
9. Sync repos `pacman -Syy`
10. Run `archinstall`, configuring it how you like. Here is my configuration:
<img width="1000" height="750" alt="9476" src="https://github.com/user-attachments/assets/17895334-e5c4-4173-aa73-adc34748b242" />

Inspect it closely. Make sure you choose `linux-dtbs` `linux-firmware-qcom` and `alsa-ucm-conf` as extra packages. YMMV if you diverge from this configuration. This tutorial will only support grub bootloader for example.

11. Once the script is done running, choose the option **"chroot into installation for post-installation configuration"**

12. BIOS expects a dtb the root of the EFI partition. Find dtb path: `find /usr/lib/modules -path "*/dtb/qcom/sc8280xp-microsoft-blackrock.dtb"`
13. Copy dtb to the root of your EFI partition: **for me** it was `cp /usr/lib/modules/7.1.3-arch1-1/dtb/qcom/sc8280xp-microsoft-blackrock.dtb /boot`
14. Add the following line to the end of `/etc/grub.d/40_custom`: `devicetree /sc8280xp-microsoft-blackrock.dtb`
    
15. `vim /etc/default/grub` Here we use vim to modify the grub default config:
        

        1. Edit `GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet efi=noruntime clk_ignore_unused pd_ignore_unused arm64.nopauth systemd.mask=tpm2.target"`
        2. For dual boot, uncomment `GRUB_DISABLE_OS_PROBER=false`
    
16. Generate grub config file `grub-mkconfig -o /boot/grub/grub.cfg`
       Output should look like:
       ```
       Generating grub configuration file ...
       Found linux image: /boot/vmlinuz-linux
       Found initrd image: /boot/initramfs-linux.img
17. Add Arch Ports public signing key (**protip**: you can do this after booting into your system for copy/paste)
```
wget -O - https://arch-linux-repo.drzee.net/arch/extra/os/aarch64/public.key | sudo pacman-key --add -
sudo pacman-key --lsign-key 0CF25682E6BA0751
pacman -Syy
```
18. exit the chroot and reboot into your fresh new system