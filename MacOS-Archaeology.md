## Introduction
In 2020, Apple released the first Mac-branded systems, based on a proprietary ARM SoC (M1), and iBoot-based firmware, instead of OpenFirmware, or UEFI. Whilst [others](https://asahilinux.org/) are working on porting Linux, to these systems, it could be interesting to see how far the modern MacOS has came, from its roots in the Classic Mac OS, and BSD UNIX (NeXTSTEP, FreeBSD, NetBSD), and how much code, and technology from its predecessors remains, despite marketing proclamations about "all-new" products. 

Stripping away the branding, we consider the [Trigger's Broom Paradox](https://en.wikipedia.org/wiki/Ship_of_Theseus), through reverse-engineering, and public source code analysis, and answer the question of "_Is it still a Mac? Is it still Mac OS?_"

### Materials
* MacOS 11 installation packages, in IPSW capsule (ZIP) format, are available from [IPSW.me](https://ipsw.me/Macmini9,1) (`UniversalMac_11.1_20C69_Restore.ipsw`, and `UniversalMac_11.0.1_20B29_Restore.ipsw` are available, as of writing, and images are identical, for all current M1-based systems)
* The `unar`, or `unzip` utilities can be used, to extract the IPSW capsule, to retrieve the unencrypted disk image containing the OS, on a Linux/UNIX system
* The `dmg2img` utility can be used, to convert the ZLib-compressed disk image, into a raw, uncompressed disk image
* The `unar` utility supports unpacking many Macintosh-specific compression, and archival formats

## File Formats, and File Systems
### UEFI GUID Partition Table (GPT)
Standard tools, such as `parted`, and `fdisk` can be used, to manipulate this partition table scheme, that was originally designed for Itanium-based systems, and was introduced to the Mac, with the transition from PowerPC, to x86.

### Apple File System (APFS)
The new, proprietary file system, that was introduced to MacOS, and iOS, to replace HFS+, as the default file system. 
