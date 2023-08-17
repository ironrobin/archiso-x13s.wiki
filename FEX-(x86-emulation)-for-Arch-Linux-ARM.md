For FEX to work on Arch Linux ARM you need an x86 system.

On x13s:

0. Install FEX from the AUR

On x86:
1. Install FEX from the AUR
2. Run FEXRootFSFetcher, select Arch Linux SquashFS option, and unzip it.
3. Go into the chroot: `cd ~/.fex-emu/RootFS/ArchLinux && ./unbreak_chroot.sh`
4. Do not update packages here, because that will break everything.
5. Install N64 emulator `pacman -S mupen64plus`
6. Exit the chroot.
7. Sync your RootFS to the x13s over SSH: `rsync -rav ~/.fex-emu/RootFS/ArchLinux x13s:.fex-emu/RootFS/` (you'll need to set up the SSH config first of course)

Back on x13s:

8. Run FEXBash `FEXBash`
9. Run the N64 emulator `mupen64plus --version`
10. That's it!