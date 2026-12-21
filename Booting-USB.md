# Bootable Windows 10 USB from a Mac


A Windows 10 USB stick made with balenaEtcher would not boot on the PC. Etcher writes the ISO to the stick as a raw image with no partition table, and the Windows installer won't boot from that.

- **ISO:** `~/Downloads/Win10_22H2_Slovak_x64v1.iso` (Windows 10 22H2, Slovak, x64)
- **USB:** SanDisk Cruzer Snap, 30.8 GB (`disk4`)

Reformat the stick as FAT32 with an MBR partition table and copy the ISO's files onto it. FAT32 can't hold files over 4 GB, and `sources/install.wim` is about 5 GB, so that file is split into smaller `.swm` parts. Windows Setup reads the split parts natively.

## Steps

### 1. Look at the disks and the ISO

```bash
diskutil list
diskutil info disk4        # confirm it is the external USB
```

### 2. Mount the ISO (read-only)

```bash
hdiutil attach -nobrowse -readonly ~/Downloads/Win10_22H2_Slovak_x64v1.iso
# mounted at "/Volumes/CCCOMA_X64FRE_SK-SK_DV9 1" (disk5)
```

### 3. Install wimlib (needed to split install.wim)

```bash
brew install wimlib
```

### 4. Check for files larger than 4 GB

```bash
find "/Volumes/CCCOMA_X64FRE_SK-SK_DV9 1" -size +3900M
# -> sources/install.wim  (5,021,829,522 bytes)
```

### 5. Erase the USB as FAT32 + MBR

> ⚠️ This wipes the whole stick. Run `diskutil list` first to make sure the disk number is the USB.

```bash
diskutil eraseDisk MS-DOS WIN10 MBR disk4
# -> disk4s1  DOS_FAT_32  WIN10, mounted at /Volumes/WIN10
```

### 6. Copy everything except install.wim, then split install.wim

```bash
SRC="/Volumes/CCCOMA_X64FRE_SK-SK_DV9 1"
DST=/Volumes/WIN10

rsync -rt --exclude=sources/install.wim "$SRC/" "$DST/"
wimlib-imagex split "$SRC/sources/install.wim" "$DST/sources/install.swm" 3800
# -> install.swm + install2.swm (each under 4 GB)
```

On a USB 2.0 stick this takes about 10–20 minutes.

### 7. Verify

```bash
diff -rq "$SRC" "$DST"     # only install.wim vs. .swm should differ
wimlib-imagex verify "$DST/sources/install.swm" --ref="$DST/sources/install*.swm"
ls "$DST/efi/boot/"        # UEFI boot files present
```

Every file matched the ISO and the split image passed the integrity check.

### 8. Clean up and eject

```bash
dot_clean -m /Volumes/WIN10   # remove macOS ._* helper files
sync
diskutil eject disk4
hdiutil detach disk5
```

## Notes

- `dot_clean` stopped early on `.Spotlight-V100` (permission denied), so a few hidden `._*` macOS files may still be on the stick. They don't affect installation.
- `wimlib` was installed with Homebrew. To remove it: `brew uninstall wimlib`.
