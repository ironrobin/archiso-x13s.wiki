1. Create filesystem `mkfs.btrfs /dev/nvme0n1p4`
2. Create subvolumes
```
mount /dev/nvm0n1p4 /mnt
btrfs su cr /mnt/@
btrfs su cr /mnt/@home
btrfs su cr /mnt/@log
btrfs su cr /mnt/@cache
```