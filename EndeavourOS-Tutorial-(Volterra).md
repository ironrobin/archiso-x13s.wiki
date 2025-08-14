[EndeavourOS](https://endeavouros.com/) is a cool Arch-based distro.

I installed EndeavourOS on an X13s a couple of years ago and like it. I still use it today. Recently I got a Windows Dev Kit 2023 aka Project Volterra, which has the same compute platform as the X13s, so let's put EndeavourOS on it.


1. On another Linux box, download the [archiso installer](https://github.com/ironrobin/archiso-x13s/releases/#latest).
2. Flash a USB Stick with the installer media `dd bs=4M if=archlinuxarm-volterra-YYYY.MM.DD-aarch64.iso of=<DEV-TARGET> conv=fsync oflag=direct status=progress`
3. Jack the USB into the WDK2023 and boot it. This already assumes you know how to change the boot order (see [jglathe's docs](https://github.com/jglathe/linux_ms_dev_kit/wiki/Bringing-up-the-SnapDragon-Dev-Kit-for-Windows-with-Linux-%E2%80%90-*with*-working-display#to-get-it-to-boot-from-the-stick-or-card))
4. At this point you should have an arch linux shell. (PROTIP: You can do all of this over SSH, but for that you need to build your own ISO, see [this commit](https://github.com/ironrobin/archiso-x13s/commit/df9076b948bd69fcdb01db65dc6b8cf89d369418)) 

   1. **If no ethernet** `ip a` should show a wireless adapter. Reboot if it doesn't.

5. **If no ethernet** Connect to the internet: 
    1. `iwctl`
    2. `station wlan0 connect <your-wifi-ssid>`
    3. `exit`
6. Sync datetime `timedatectl set-ntp true`
7. in pacman.conf:
    1. uncomment line: `#ParallelDownloads = 5` -> `ParallelDownloads = 5`
    2. add my repo in above the other repos, e.g., `core`
    ```
    [ironrobin-volterra]
    Server = https://github.com/ironrobin/volterra-alarm/releases/download/packages
    ```
8. Trust my gpg key:
```
pacman-key --recv-keys 6ED02751500A833A
pacman-key --lsign-key 6ED02751500A833A

# Or just run the setup script
ironrobin-setup
```
9. Sync repos `pacman -Sy`
10. Prepare root partition on internal storage device:
    1. `parted /dev/nvme0n1`
    2. here is what mine looks like before (I removed the Windows recovery partition because i have it on another USB drive): 
    ![20230606_144137](https://github.com/ironrobin/archiso-x13s/assets/25991564/2551beec-68a8-43ac-ae46-0fb15370c3c2)
    3. Now make the root partition, e.g., since the last partition ends at 125GB and I want to use 100% of the free space **(YOUR SITUATION MIGHT LOOK DIFFERENT, BE CAREFUL)**:
        1. `parted /dev/nvme0n1`
        2. `mkpart "root partition" ext4 125GB 100%`
        3. `quit`
        4. Create filesystem: `mkfs.ext4 /dev/nvme0n1p4` (this is for ext4. if you want btrfs, follow [these steps](https://github.com/ironrobin/archiso-x13s/wiki/BTRFS-Setup))
11. Mount the new root partition and EFI partition
    1. `mount /dev/nvme0n1p4 /mnt`
    2. `mkdir /mnt/boot`
    3. `mount /dev/nvme0n1p1 /mnt/boot`
12. Bootstrap your mounted system
    1. `pacstrap -K /mnt base linux-volterra volterra-firmware alsa-ucm-conf grub git vim arch-install-scripts efibootmgr networkmanager network-manager-applet dialog os-prober mtools dosfstools base-devel archlinuxarm-keyring`
    2. `cp /etc/pacman.conf /mnt/etc/pacman.conf`
    3. `genfstab -U /mnt >> /mnt/etc/fstab`
12. Hop into the chroot, trust my keys again, and install a bootloader
    1. `arch-chroot /mnt`
    2. Repeat steps in step 8 to trust my gpg key
    3. Give root user a password using `passwd` command. I am choosing `root` so the credentials are `root`/`root`
    4. Install grub: `grub-install --target=arm64-efi --efi-directory=/boot --bootloader-id=GRUB`
    3. `vim /etc/default/grub` Here we use vim to modify the grub default config:
        1. Edit `GRUB_DISTRIBUTOR="EndeavourOS"`
        2. Edit `GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 efi=noruntime clk_ignore_unused pd_ignore_unused arm64.nopauth"`
        3. Add `GRUB_EARLY_INITRD_LINUX_CUSTOM=initramfs-linux-volterra.img` so the config generator can find the initrd image
        3. For dual boot, uncomment `GRUB_DISABLE_OS_PROBER=false`
    4. Add the following line to the end of `/etc/grub.d/40_custom`: `devicetree /sc8280xp-microsoft-blackrock.dtb`
    5. Generate grub config file `grub-mkconfig -o /boot/grub/grub.cfg`
       Output should look like:
       ```
       Generating grub configuration file ...
       Found linux image: /boot/vmlinuz-linux
       Found initrd image: /boot/initramfs-linux-volterra.img
       ```
14. Now take out the USB stick and reboot into your root partition. login is user: `root` password: `root`
    1. `cd /opt`
    2.  Connect to internet `sudo systemctl enable --now NetworkManager` and `nmtui` to choose your Wi-Fi connection
    3.  Sync datetime `timedatectl set-ntp true`
    4. `git clone https://github.com/endeavouros-arm/install-script.git`
    5. `cd install-script`
    6. `./endeavour-ARM-install-V2.X.sh`
    7. Follow the instructions and configure EndeavourOS how you want it! (Since I want this as a server, I chose Headless server environment)
    8. For fun: `sudo pacman -S eos-hooks` to get EndeavorOS fastfetch output