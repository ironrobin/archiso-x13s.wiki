1. Create filesystem `mkfs.btrfs /dev/nvme0n1p4`
2. Create subvolumes
```
mount /dev/nvm0n1p4 /mnt
btrfs su cr /mnt/@
btrfs su cr /mnt/@home
btrfs su cr /mnt/@log
btrfs su cr /mnt/@cache
btrfs su cr /mnt/@snapshots
umount /mnt
```
3. Mount Subvolumes
```
FLAGS=defaults,compress=lzo,noatime,commit=120
mount -o $FLAGS,subvol=@ /dev/nvme0n1p4 /mnt
mkdir -p /mnt/{.btrfsroot,.snapshots,efi,boot,home,var/log,var/cache}
mount -o $FLAGS,subvol=@home /dev/nvme0n1p4 /mnt/home
mount -o $FLAGS,subvol=@log /dev/nvme0n1p4 /mnt/var/log
mount -o $FLAGS,subvol=@cache /dev/nvme0n1p4 /mnt/var/cache
# Needed for https://github.com/jrabinow/snapper-rollback
mount -o $FLAGS,subvol=@snapshots /dev/nvme0n1p4 /mnt/.snapshots
mount -o $FLAGS,subvolid=5,subvol=/ /dev/nvme0n1p4 /mnt/.btrfsroot
# EFI
mount /dev/nvme0n1p1 /mnt/efi

```

Helpful BTRFS packages for snapshots: 
```
pacman -S grub-btrfs inotify-tools snapper snap-pac
yay -S snapper-rollback
```
Nice video tutorials on snapper and BTRFS: https://youtu.be/FiK1cGbyaxs?si=ytLWv4Y2Xso95m-n