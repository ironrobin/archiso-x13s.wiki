⚠️ BTRFS is currently not supported in the current `linux-x13s` prebuilt kernel. Please provide your own kernel if you want to use BTRFS. ⚠️

1. Create filesystem `mkfs.btrfs /dev/nvme0n1p4`
2. Create subvolumes
```
mount /dev/nvm0n1p4 /mnt
btrfs su cr /mnt/@
btrfs su cr /mnt/@home
btrfs su cr /mnt/@log
btrfs su cr /mnt/@cache
umount /mnt
```
3. Mount Subvolumes
```
FLAGS=defaults,compress=lzo,noatime,commit=120
mount -o $FLAGS,subvolid=256,subvol=@ /dev/nvme0n1p4 /mnt
mkdir -p /mnt/{.btrfsroot,efi,boot,home,var/log,var/cache}
mount -o $FLAGS,subvolid=257,subvol=@home /dev/nvme0n1p4 /mnt/home
mount -o $FLAGS,subvolid=258,subvol=@log /dev/nvme0n1p4 /mnt/var/log
mount -o $FLAGS,subvolid=259,subvol=@cache /dev/nvme0n1p4 /mnt/var/cache
mount -o $FLAGS,subvolid=5,subvol=/ /dev/nvme0n1p4 /mnt/.btrfsroot
# EFI
mount /dev/nvme0n1p1 /mnt/efi

```
