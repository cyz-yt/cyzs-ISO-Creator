# cyz's ISO Creator

Makes an ISO file from a folder - a plain disc, or a bootable one - and burns it to a CD, DVD or Blu-ray.

Handy when a virtual machine has no VMware Tools, no shared folders and no network yet: put your documents in a folder, make an ISO, and mount it in the VM as a CD/DVD drive. Works with VMware, VirtualBox, Hyper-V and anything else that takes an ISO - even Windows XP reads it. It also makes bootable discs, for example from an unpacked Windows installer, and since 1.2 it burns ISO files to real discs.

![cyz's ISO Creator](screenshots/burning.png)

**[Download the latest version](https://github.com/cyz-yt/cyzs-ISO-Creator/releases/latest)** · [Website](https://cyzs-retroweb.rf.gd/isocreator.php)

Current version: **1.3**

## What it does

- **Burning discs.** Burn an ISO to a CD, DVD or Blu-ray - a file you already have, or the one you just made. Speeds the disc really supports with an estimated time, up to 99 copies (the next one starts by itself when you put in a blank disc), a check of the disc against the image, a full erase for RW discs and a sound at the end. It uses what Windows already has (IMAPI2), no extra drivers.
- **Bootable discs (BIOS and UEFI).** The boot files of Windows and most Linux discs are found in the folder by themselves, or you pick them by hand. A plain `EFI` folder with `BOOTX64.EFI` is enough too - the UEFI image is built for you. Linux boots from such a disc through UEFI.
- **Long file names and Polish letters stay as they are.** No `DOKUME~1.DOC`.
- **Files over 2 GB?** The ISO switches to UDF by itself - the summary tells you before you start.
- **Light or dark.** The same as Windows at first - pick the one you like in Settings. Windows fade in, pages slide in and buttons light up softly - all of it stops when animations are off in Windows.
- **8 languages:** English, Polish, German, Spanish, French, Italian, Portuguese and Ukrainian - Windows language by default.
- **Updates, and nothing else online.** At start it reads a small version file on the website. A new version comes only from this GitHub page, only runs when its SHA-256 matches, installs quietly in the background and starts ISO Creator again (or opens the normal setup, if you untick that in Settings). When other programs of the family on the computer have a new version too, one window updates them all. Turn the check off in Settings. No reports, no accounts. It uses the ISO maker that's built into Windows (IMAPI2), so there's nothing extra inside.
- Cancel any time - the half-made ISO is removed.

## How it works

1. Pick a folder with **Browse...** - or drop one on the window.
2. Check the volume name (that's what the drive is called in the VM) and where the ISO goes. Both are filled in for you. If the folder has boot files, "Bootable disc" gets ticked too.
3. Click **Create**.
4. Want it on a disc? Click the disc button next to the gear, put in a blank disc and click **Burn**.

## Screenshots

| | |
|---|---|
| ![Ready](screenshots/ready.png) | ![Done](screenshots/done.png) |
| Folder picked - files counted, the disc name filled in | Done - one click shows the ISO in Explorer |
| ![Burn to Disc](screenshots/burn.png) | ![Burning](screenshots/burning.png) |
| Burn to Disc: speed, copies, a check of the disc | Burning copy 2 of 3 - time, speed and buffer |
| ![EFI folder](screenshots/ready-efi.png) | ![Boot files](screenshots/boot-files.png) |
| A plain EFI folder makes a UEFI bootable disc | Boot files: BIOS and UEFI |

## Installing

Download `IsoCreator-1.3-setup.exe` from [Releases](https://github.com/cyz-yt/cyzs-ISO-Creator/releases/latest) and run it. It installs for you only, no admin needed (or for everyone, if you pick that). Setup can also install OrkaPlayer, OrkaNote and OrkaPaint for you.

Windows may say "Windows protected your PC" because the installer is not code-signed - click **More info**, then **Run anyway**.

Needs Windows 7 SP1 or newer with .NET Framework 4.7.2 (already there on Windows 10 and 11). Burning needs a CD/DVD burner.

## Privacy

cyz's ISO Creator has no account, no ads and no tracking. The only thing it sends online is the update check - details and how to turn it off are in [PRIVACY.md](PRIVACY.md).

## More from the same author

- [OrkaPlayer](https://github.com/cyz-yt/OrkaPlayer): a media player with lyrics that sing along, karaoke, radio, TV and podcasts.
- [OrkaNote](https://github.com/cyz-yt/OrkaNote): a Notepad for Windows with tabs that come back, colours for code, Run (F9) for scripts and a dark theme.
- [OrkaPaint](https://github.com/cyz-yt/OrkaPaint): a drawing program for Windows - a bit more than plain Paint, with layers, selections and effects.
- [OrkaLinux](https://github.com/cyz-yt/OrkaLinux): a Linux distribution built on Debian 13 with KDE Plasma 6.
