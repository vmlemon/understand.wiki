## Introduction
In 2020, Apple released the first Mac-branded systems, based on a proprietary ARM SoC (M1), and iBoot-based firmware, instead of OpenFirmware, or UEFI. Whilst [others](https://asahilinux.org/) are working on porting Linux, to these systems, it could be interesting to see how far the modern MacOS has came, from its roots in the Classic Mac OS, and BSD UNIX (NeXTSTEP, FreeBSD, NetBSD), and how much code, and technology from its predecessors remains, despite marketing proclamations about "all-new" products. 

Stripping away the branding, we consider the [Trigger's Broom Paradox](https://en.wikipedia.org/wiki/Ship_of_Theseus), through reverse-engineering, and public source code analysis, and answer the question of "_Is it still a Mac? Is it still Mac OS?_"

### Materials
* MacOS 11 installation packages, in IPSW capsule (ZIP) format, are available from [IPSW.me](https://ipsw.me/Macmini9,1) (`UniversalMac_11.1_20C69_Restore.ipsw`, and `UniversalMac_11.0.1_20B29_Restore.ipsw` are available, as of writing, and images are identical, for all current M1-based systems)
* The `unar`, or `unzip` utilities can be used, to extract the IPSW capsule, to retrieve the unencrypted disk image containing the OS, on a Linux/UNIX system
* The `dmg2img` utility can be used, to convert the ZLib-compressed disk image, into a raw, uncompressed disk image
* The `unar` utility supports unpacking many Macintosh-specific compression, and archival formats

## Data Structures
### OpenFirmware DeviceTree
The [DeviceTree](www.devicetree.org) data structure was introduced to the Mac, after the switch from Motorola 68k, to PowerPC, as part of the process of making the Macintosh firmware CHRP-compliant, during implementation of OpenFirmware, and the switch from placing the Toolbox ROM code in a fixed, read-only memory chip, to providing it as an upgradable software component, shipped on-disk with the Classic Mac OS. 

It was replaced, entirely by UEFI, during the x86 transition, although vestiges of its style, and syntax have pervaded modern Apple firmware, and software (e.g. the `AppleTV2,1` nomenclature), and makes a return, albeit without the OpenFirmware environment, for the iOS product family, and M1 Macs, as an iBoot payload.

It was also implemented in SPARC-based systems, from Sun Microsystems (now Oracle), as part of the OpenBoot firmware (an implementation of OpenFirmware technology), and is slowly gaining adoption, as a hardware description mechanism, in modern ARM-based embedded systems. 

![Technology inheritance flow, for the DeviceTree data structure](https://raw.githubusercontent.com/wiki/vmlemon/understand/DeviceTreeInheritance.png)

## File Formats, and File Systems
### Apple Partition Map (APM)
This partitioning scheme was introduced to enable support for partitions on SCSI-based drives, connected to the Macintosh II/SE models, and is still used on optical discs, and with disk image files intended for use on Mac OS X. It was the default partitioning scheme, for bootable drives, used for the Mac OS, until the switch from PowerPC, to x86-64, where it was replaced with GPT.

It remains supported by MacOS 11, Linux, and other operating systems, capable of reading Macintosh disks, or booting on Motorola 68k/PowerPC-based Macintosh hardware. It is unknown, if an M1 Mac is capable of booting MacOS, from an APM-based disk.

### iPhone Software Update (IPSW) Capsule
A ZIP archive, with the file name suffix `.ipsw` is used, to deliver OS updates, to iOS-based devices, containing a standardised layout. There seems to be a simplified version, exclusively for M1 Macs, that contains, only a ZLib-compressed disk image (`.dmg`), that can be converted into a raw image, for further inspection, as well as a hybrid version, containing files for both M1, and x86 Macs.

<script src="https://gist.github.com/vmlemon/10a9e946a4f85bfc3987b0e095a67589.js"></script>  

### UEFI GUID Partition Table (GPT)
Standard tools, such as `parted`, and `fdisk` can be used, to manipulate this partition table scheme, that was originally designed for Itanium-based systems, and recycled, with the switch from the legacy, IBM/Lenovo-compatible BIOS, and 32-bit x86, to UEFI, and x86-64, in mass-market Windows-compatible PCs. 

GPT was introduced to the MacOS, with the transition from PowerPC, to x86, as part of the EFI specifications, and remains in use on M1-based Macs (since MacOS 11), even if UEFI was replaced with modified iBoot, for the boot process. 

### Apple File System (APFS)
The new, proprietary file system, that was introduced to MacOS 10.13, and iOS 10.3, to replace HFS+, as the default file system. 

### Hierarchical File System (HFS) Family
The HFS file system family introduced nested directories, to the legacy Macintosh File System, as well as a number of long-lived data structures, and technologies, that are retained, in MacOS, such as Finder Labels, and Comments, Stationary Pads, and Resource Forks. HFS+ added journalling, and case-sensitivity extensions, as well as support for BSD UNIX flags, symbolic links, and hard links, to improve UNIX compatibility, during the transition to Mac OS X. 

## APIs, and Frameworks
### Carbon
The Carbon framework is one of the longest-lived components of MacOS, that provides a direct linkage to the Classic Mac OS, due to being derived from the original Macintosh Toolbox APIs, and codebase, that were gradually ported from Pascal, to procedural C. It was ostensibly deprecated, for new development, and was not supposed to be usable for developing new x86-64 applications, for the Mac - however, it still forms part of MacOS 11, as it is used as a substrate for several legacy technologies, that are still pervasive, throughout the system.

### Open Scripting Architecture (OSA)/AppleEvents/AppleScript
OSA was always aligned closely with Carbon, and various MacOS components (e.g. Finder) still expose AppleEvent dictionaries, for automation, and scripting. 
