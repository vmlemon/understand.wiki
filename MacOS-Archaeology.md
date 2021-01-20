_This page is a living document, and portions may be incomplete, or incorrect. Contributions are welcomed._

## Introduction
In 2020, Apple released the first Mac-branded systems, based on a proprietary ARM SoC (M1), and iBoot-based firmware, instead of OpenFirmware, or UEFI. Whilst [others](https://asahilinux.org/) are working on porting Linux, to these systems, it could be interesting to see how far the modern MacOS has came, from its roots in the Classic Mac OS, and BSD UNIX (NeXTSTEP, FreeBSD, NetBSD), and how much code, and technology from its predecessors remains, despite marketing proclamations about "all-new" products. 

Stripping away the branding, we consider the [Trigger's Broom Paradox](https://en.wikipedia.org/wiki/Ship_of_Theseus), through reverse-engineering, and public source code analysis, and answer the question of "_Is it still a Mac? Is it still Mac OS?_"

## Family Tree
![A tree of ancestor, and descendent operating systems, related to MacOS](https://raw.githubusercontent.com/wiki/vmlemon/understand/MacOS%20Family%20Tree.png)

### Materials
* MacOS 11 installation packages, in IPSW capsule (ZIP) format, are available from [IPSW.me](https://ipsw.me/Macmini9,1) (`UniversalMac_11.1_20C69_Restore.ipsw`, and `UniversalMac_11.0.1_20B29_Restore.ipsw` are available, as of writing, and images are identical, for all current M1-based systems)
* Apple Rhapsody installation ISOs, are available from [WinWorldPC](https://winworldpc.com/product/mac-os-x/rhapsody)
* NeXTSTEP 0.8/0.9 hard disk images are available from [WinWorldPC](https://winworldpc.com/product/nextstep/0x)
* The `unzip` utility can be used, to extract the IPSW capsule, to retrieve the unencrypted disk image containing the OS, on a Linux/UNIX system - presently, `unar` will not extract all of the contents, due to a bug
* The `dmg2img` utility can be used, to convert the ZLib-compressed `AppleDiagnostics.dmg` disk image, into a raw, uncompressed disk image - a [modified version](https://github.com/Lekensteyn/dmg2img) is necessary, to convert the LZFSE/LZVN-compressed `038-90474-033.dmg` images
* The `unar` utility supports unpacking many Macintosh-specific compression, and archival formats, including XAR (used for `EmbeddedOSFirmware.pkg`)
* [NetBSD 1.4.1](http://archive.netbsd.org/pub/NetBSD-archive/NetBSD-1.4.1/) release archives are available, for analysis, as components of MacOS were imported, from NetBSD releases, of around this time 
* [Solaris 10 11/06 ISOs](https://archive.org/details/sunsolaris10operatingsystem1106x86sparc), for x86, and SPARC are available, for analysis, from Archive.org
* An [A/UX 3.0](https://winworldpc.com/download/01c59309-6a3f-c388-11c3-a5c290c2a8ef) ISO is available, from WinWorldPC
* An [AIX for Apple Network Servers v4.1.4.1](https://macintoshgarden.org/apps/aix-apple-network-servers-v4141]) ISO is available, from WinWorldPC
* DEC [OSF/1 Release 1.0](https://vetusware.com/download/OSF1%20Source%20Code%201.0/?id=13476) source code is available, from VetusWare
* [SunOS 4.1.3](https://winworldpc.com/product/sunos/4x) source code is available, from WinWorldPC
* [FreeBSD 1.0](http://ftp-archive.freebsd.org/pub/FreeBSD-Archive/old-releases/i386/ISO-IMAGES/FreeBSD-1.0-RELEASE/cd1.iso) ISO is available
* [OSF Mach 3](https://www.funet.fi/index/mach/osfmach3/) source, and binaries are available - this seems to correspond to ` OSF Research Institute MK6.1 (unencumbered)`
* [Tru64 UNIX](https://winworldpc.com/product/tru64/50) is a cousin, of MacOS, also based on OSF Mach

### Darwin Releases
Whilst the main focus is on high-level "excavation", of published binary release packages, Apple occasionally release parts of the MacOS codebase, under the Darwin initiative, as Open Source packages. 

* [MacOS 11.0.1](https://opensource.apple.com/release/macos-1101.html) Open Source archives, corresponding to [build 20B29](https://github.com/vmlemon/understand/wiki/Darwin-Releases#macos-1101---b20b29).

* [MacOS 10.15.6](https://opensource.apple.com/release/macos-10156.html) Open Source archives, corresponding to [build G19G73](https://github.com/vmlemon/understand/wiki/Darwin-Releases#macos-10156---g19G73).
	
* [Mac OS X 10.5](https://opensource.apple.com/release/mac-os-x-105.html) Open Source archives, corresponding to [build 9A581](https://github.com/vmlemon/understand/wiki/Darwin-Releases#mac-os-x-105---9a581).
	
* [Mac OS X 10.2](https://opensource.apple.com/release/mac-os-x-102.html) Open Source archives, corresponding to [build 6C115](https://github.com/vmlemon/understand/wiki/Darwin-Releases#mac-os-x-102---6c115).

## Data Structures
### OpenFirmware DeviceTree
The [DeviceTree](www.devicetree.org) data structure was introduced to the Mac, after the switch from Motorola 68k, to PowerPC, as part of the process of making the Macintosh firmware CHRP-compliant, during implementation of OpenFirmware, and the switch from placing the Toolbox ROM code in a fixed, read-only memory chip, to providing it as an upgradable software component, shipped on-disk with the Classic Mac OS. 

It was replaced, entirely by UEFI, during the x86 transition, although vestiges of its style, and syntax have pervaded modern Apple firmware, and software (e.g. the `AppleTV2,1` nomenclature), and makes a return, albeit without the OpenFirmware environment, for the iOS product family, and M1 Macs, as an iBoot payload.

It was also implemented in SPARC-based systems, from Sun Microsystems (now Oracle), as part of the OpenBoot firmware (an implementation of OpenFirmware technology), an x86-based system (OLPC), and was carried forward, from OpenFirmware, to [LoPAPR](https://github.com/OpenPOWERFoundation/Linux-Architecture-Reference) (on POWER systems), and is slowly gaining adoption, as a hardware description mechanism, in modern ARM-based embedded systems. 

![Technology inheritance flow, for the DeviceTree data structure](https://raw.githubusercontent.com/wiki/vmlemon/understand/DeviceTreeInheritance.png)

## File Formats, and File Systems
### Apple Partition Map (APM)
This partitioning scheme was introduced to enable support for partitions on SCSI-based drives, connected to the Macintosh II/SE models, and is still used on optical discs, and with disk image files intended for use on Mac OS X. It was the default partitioning scheme, for bootable drives, used for the Mac OS, until the switch from PowerPC, to x86-64, where it was replaced with GPT.

It remains supported by MacOS 11, Linux, and other operating systems, capable of reading Macintosh disks, or booting on Motorola 68k/PowerPC-based Macintosh hardware. It is unknown, if an M1 Mac is capable of booting MacOS, from an APM-based disk.

### iPhone Software Update (IPSW) Capsule
A ZIP archive, with the file name suffix `.ipsw` is used, to deliver OS updates, to iOS-based devices, containing a standardised layout. As of MacOS 11.x, these contain firmware, and OS files for both M1, and x86 Macs. 

### UEFI GUID Partition Table (GPT)
Standard tools, such as `parted`, and `fdisk` can be used, to manipulate this partition table scheme, that was originally designed for Itanium-based systems, and recycled, with the switch from the legacy, IBM/Lenovo-compatible BIOS, and 32-bit x86, to UEFI, and x86-64, in mass-market Windows-compatible PCs. 

GPT was introduced to the MacOS, with the transition from PowerPC, to x86, as part of the EFI specifications, and remains in use on M1-based Macs (since MacOS 11), even if UEFI was replaced with modified iBoot, for the boot process. 

The [`gpt-19`](https://opensource.apple.com/source/gpt/gpt-19/) package provides part of the implementation, in Mac OS 11.0.1, and is likely derived from FreeBSD 7.3, given the 10/02/2010 reference, in the header of the MakeFile. 

### XML Property Lists
The [Document Type Definition 1.0](http://www.apple.com/DTDs/PropertyList-1.0.dtd) XML serialisation, of property lists has been in long-standing use, in Mac OS X. 

### Apple File System (APFS)
The new, proprietary file system, that was introduced to MacOS 10.13, and iOS 10.3, to replace HFS+, as the default file system. 

### Microsoft File Allocation Table (FAT) Family
The [`msdosfs-435.40.5`](https://opensource.apple.com/source/msdosfs/msdosfs-435.40.5/) package is included with MacOS 11.0.1, as an implementation of the FAT file system family (excluding ExFAT). Portions of the test suite are written in Swift, and Python, instead of C++, or Objective-C, as is customary, for some Apple projects. 

The `fsck_msdos` utility is derived from NetBSD 1.4-1.4.1's `base` package:
```
tyson@LAPTOP-DLKF0EOO:~/MacOS/NetBSD141/Base/base$ ls sbin/*msdos*
sbin/fsck_msdos  sbin/mount_msdos  sbin/newfs_msdos

tyson@LAPTOP-DLKF0EOO:~/MacOS/NetBSD141/Base/base/sbin$ strings fsck_msdos | grep BSD
$NetBSD: crt0.c,v 1.31 1999/01/22 11:29:16 mycroft Exp $
$NetBSD: main.c,v 1.11 1997/10/17 11:20:03 ws Exp $
$NetBSD: check.c,v 1.9 1998/08/25 19:18:15 ross Exp $
$NetBSD: boot.c,v 1.6 1998/10/06 14:31:58 ws Exp $
$NetBSD: fat.c,v 1.9 1998/01/22 18:48:44 ws Exp $
$NetBSD: dir.c,v 1.14 1998/08/25 19:18:15 ross Exp $
$NetBSD: fsutil.c,v 1.7 1998/07/30 17:41:03 thorpej Exp $
$NetBSD: getopt.c,v 1.13 1999/01/09 20:31:07 kleink Exp $
$NetBSD: atexit.c,v 1.10 1998/10/18 14:36:30 kleink Exp $
$NetBSD: vprintf.c,v 1.7 1997/07/13 20:15:36 christos Exp $
$NetBSD: fstab.c,v 1.19 1999/02/23 17:00:53 mrg Exp $
$NetBSD: warn.c,v 1.3 1997/07/17 21:33:28 thorpej Exp $
$NetBSD: strsep.c,v 1.8 1998/10/13 20:32:09 kleink Exp $
$NetBSD: rindex.S,v 1.9 1995/04/28 22:58:07 jtc Exp $
$NetBSD: vsnprintf.c,v 1.9 1998/10/13 14:19:21 kleink Exp $
$NetBSD: rewind.c,v 1.8 1998/11/18 21:13:46 kleink Exp $
$NetBSD: fseek.c,v 1.16 1998/11/15 17:19:53 christos Exp $
$NetBSD: clrerr.c,v 1.6 1998/01/19 07:38:41 jtc Exp $
$NetBSD: vwarn.c,v 1.3 1997/07/17 21:33:25 thorpej Exp $
$NetBSD: strcpy.S,v 1.8 1995/04/28 22:58:12 jtc Exp $
$NetBSD: strpbrk.c,v 1.8 1998/11/15 17:21:49 christos Exp $
$NetBSD: atoi.c,v 1.8 1998/01/30 23:37:48 perry Exp $
$NetBSD: fgets.c,v 1.10 1998/11/15 17:15:18 christos Exp $
$NetBSD: strtol.c,v 1.13 1998/11/15 17:13:52 christos Exp $
$NetBSD: warnx.c,v 1.3 1997/07/17 21:33:30 thorpej Exp $
$NetBSD: vwarnx.c,v 1.3 1997/07/17 21:33:27 thorpej Exp $
$NetBSD: err.c,v 1.15 1997/07/17 21:33:21 thorpej Exp $
$NetBSD: printf.c,v 1.6 1997/07/13 20:15:18 christos Exp $
$NetBSD: fopen.c,v 1.6 1998/02/03 18:41:11 perry Exp $
$NetBSD: verr.c,v 1.3 1997/07/17 21:33:23 thorpej Exp $
$NetBSD: strerror.c,v 1.11 1998/11/15 17:21:49 christos Exp $
$NetBSD: strdup.c,v 1.9 1998/10/13 20:27:55 kleink Exp $
$NetBSD: exit.c,v 1.8 1998/10/18 14:36:30 kleink Exp $
$NetBSD: __strerror.c,v 1.14 1998/11/15 17:21:49 christos Exp $
$NetBSD: __errlist14.c,v 1.2 1999/03/22 19:03:39 kleink Exp $
$NetBSD: mmap.c,v 1.10 1998/11/15 17:23:00 christos Exp $
$NetBSD: strncpy.c,v 1.9 1998/03/26 23:53:37 cgd Exp $
$NetBSD: index.S,v 1.8 1995/04/28 22:58:01 jtc Exp $
$NetBSD: strcmp.S,v 1.11 1995/04/28 22:58:10 jtc Exp $
$NetBSD: flags.c,v 1.9 1999/03/19 12:55:52 christos Exp $
$NetBSD: fclose.c,v 1.10 1998/10/18 23:48:18 dbj Exp $
$NetBSD: rget.c,v 1.7 1998/02/03 18:41:20 perry Exp $
$NetBSD: refill.c,v 1.9 1998/02/03 18:41:19 perry Exp $
$NetBSD: getenv.c,v 1.12 1998/11/15 17:13:51 christos Exp $
$NetBSD: snprintf.c,v 1.8 1998/10/13 14:19:21 kleink Exp $
$NetBSD: strncmp.S,v 1.11 1995/04/28 22:58:14 jtc Exp $
$NetBSD: fprintf.c,v 1.6 1997/07/13 20:15:00 christos Exp $
$NetBSD: memset.S,v 1.8 1995/04/28 22:58:05 jtc Exp $
$NetBSD: vfprintf.c,v 1.30 1998/11/15 17:19:05 christos Exp $
$NetBSD: fvwrite.c,v 1.11 1998/11/15 17:19:53 christos Exp $
$NetBSD: umoddi3.c,v 1.3 1997/07/13 20:01:58 christos Exp $
$NetBSD: udivdi3.c,v 1.3 1997/07/13 20:01:56 christos Exp $
$NetBSD: qdivrem.c,v 1.6 1998/02/03 18:31:40 perry Exp $
$NetBSD: isinf.c,v 1.5 1998/11/14 19:31:01 christos Exp $
$NetBSD: memchr.S,v 1.8 1995/04/28 22:58:03 jtc Exp $
$NetBSD: strtod.c,v 1.32 1999/02/06 16:01:22 kleink Exp $
$NetBSD: multibyte.c,v 1.6 1997/07/13 20:16:48 christos Exp $
$NetBSD: wsetup.c,v 1.7 1998/02/03 18:41:25 perry Exp $
$NetBSD: makebuf.c,v 1.10 1998/11/15 17:16:27 christos Exp $
$NetBSD: findfp.c,v 1.12 1998/11/15 17:19:53 christos Exp $
$NetBSD: fflush.c,v 1.11 1998/02/03 18:41:07 perry Exp $
$NetBSD: localeconv.c,v 1.9 1998/11/13 15:49:03 christos Exp $
$NetBSD: infinity.c,v 1.4 1998/11/14 19:31:01 christos Exp $
$NetBSD: sysconf.c,v 1.9 1998/08/03 14:41:21 kleink Exp $
$NetBSD: isatty.c,v 1.7 1998/10/13 15:05:02 kleink Exp $
$NetBSD: ctype_.c,v 1.14 1997/07/13 19:45:45 christos Exp $
$NetBSD: tcgetattr.c,v 1.4 1997/07/21 14:09:16 jtc Exp $
$NetBSD: bcopy.S,v 1.6 1996/11/12 00:50:06 jtc Exp $
$NetBSD: malloc.c,v 1.16 1999/01/29 08:11:36 kleink Exp $
$NetBSD: stdio.c,v 1.9 1998/11/15 17:19:53 christos Exp $
$NetBSD: fwalk.c,v 1.7 1998/02/03 18:41:16 perry Exp $
$NetBSD: getpagesize.c,v 1.7 1997/07/21 14:07:11 jtc Exp $
$NetBSD: lseek.c,v 1.6 1998/10/14 11:25:19 kleink Exp $
$NetBSD: sbrk.S,v 1.10 1999/02/08 18:56:48 christos Exp $
$NetBSD: sysctl.c,v 1.8 1998/11/18 20:51:51 kleink Exp $
$NetBSD: cerror.S,v 1.10 1999/02/07 17:22:25 christos Exp $
$NetBSD: bcopy.S,v 1.6 1996/11/12 00:50:06 jtc Exp $

```

Presented as a [Unified Diff](https://raw.githubusercontent.com/wiki/vmlemon/understand/Resources/NBSD141-Darwin-435.40.5_fsck_msdos-main.patch), the MacOS implementation is a clear derivative, of the NetBSD one.

### Microsoft New Technology File System (NTFS)
The [`ntfs-105.40.1`](https://opensource.apple.com/source/ntfs/ntfs-105.40.1/) package is included with MacOS 11.0.1, as a bespoke implementation of NTFS, developed by an engineer at Tuxera, for Apple. It does not contain source code from Microsoft, but is dual-licensed, under the BSD License, and the GPLv2.

### Hierarchical File System (HFS) Family
The HFS file system family introduced nested directories, to the legacy Macintosh File System, as well as a number of long-lived data structures, and technologies, that are retained, in MacOS, such as Finder Labels, and Comments, Stationary Pads, and Resource Forks. HFS+ added journalling, and case-sensitivity extensions, as well as support for BSD UNIX flags, symbolic links, and hard links, to improve UNIX compatibility, during the transition to Mac OS X. 

Version [556.41.1](https://opensource.apple.com/source/hfs/hfs-556.41.1/) of the HFS component is supplied, with MacOS Build 20B29. Icons from the Rhapsody Developer Release 2 (creation date 02/05/1999) are still present, in the `hfs_util` subdirectory of the unpacked release archive, and `hfsutil_main.c` was ported from Objective-C (`hfs.util.m`), to ANSI C, as a derivative of the NeXTSTEP/OPENSTEP `macfs.util`, `cdrom.util` and WorkSpace components. Journalling functionality was added, in 2002, coincidental with the release of Mac OS X 10.2.

The core B-Tree implementation is part of `HFS Plus 1.0`, which was originally developed, around 1992-1999, for Mac OS 8.1, and the file history of `BTree.c` explicitly mentions harmonisation of the implementation with Mac OS 8.6. The implementation inside `hfs_chash.c` is marked as `derived from @(#)ufs_ihash.c	8.7 (Berkeley) 5/17/95` (most likely to correspond to [4.4BSD-Lite Release 2](https://archive.org/details/cdrom-4.4-bsdlite-2.0)). Some code from FreeBSD 3.1 is also used.

Version [116](https://opensource.apple.com/source/hfs/hfs-116/) of the HFS component is supplied, with Mac OS X Build 6C115. The repository only contains the `hfs_util` component, and build system. The Rhapsody DR2 icons are present, in this version.

### Application Bundles (`.app`)
These were introduced into MacOS, via NeXTSTEP, although an implementation was previewed, in Mac OS 9, where it saw limited use, by certain applications.

### DECMPFS File System Compression
Many of the files supplied in the installation, and recovery image are compressed, using this technique, that stores data in an extended attribute (`com.apple.decmpfs`).

### Mach-O 
The Mach-O executable format was introduced into MacOS, via NeXTSTEP, and Rhapsody, and has been extended, several times to add support for new features, and architectures.

### Adobe Extensible Metadata Platform (XMP)
This is an XML-based system, for embedding arbitary metadata into graphics files, similar in concept to EXIF. Many of the JPEG, and PNG image files, shipped with MacOS include XMP metadata, that was retained during their creation. 

## APIs, and Frameworks
### Carbon
The Carbon framework is one of the longest-lived components of MacOS, that provides a direct linkage to the Classic Mac OS, due to being derived from the original Macintosh Toolbox APIs, and codebase, that were gradually ported from Pascal, to procedural C. It was ostensibly deprecated, for new development, and was not supposed to be usable for developing new x86-64 applications, for the Mac - however, it still forms part of MacOS 11, as it is used as a substrate for several legacy technologies, that are still pervasive, throughout the system.

The [Human Interface Toolbox](http://mirror.informatimago.com/next/developer.apple.com/carbon/HIToolbox_feature.html) (`HIToolbox.framework`) component of Carbon, was introduced in Mac OS 10.0, as a descendent of the legacy Macintosh Toolbox, via CarbonLib, in Mac OS 9. 

The `HIView`, and `HIObject` classes have been present, since Mac OS 10.2, and remain, in MacOS 11.x, and at least the following files have been discovered, in the strings of a recovery image: 

* `/System/Library/Frameworks/CoreServices.framework/Frameworks/CarbonCore.framework/Support/coreservicesd`
* `/System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/ImageCapture.framework/Versions/A/ImageCapture`
* `/System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/Print.framework/Versions/A/Print`
* `/System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/CommonPanels.framework/Versions/A/CommonPanels`
* `/System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/Help.framework/Versions/A/Help`
* `/System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/HIToolbox.framework/Versions/A/HIToolbox`
* `/System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/SpeechRecognition.framework/Versions/A/SpeechRecognition`
* `/System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/SecurityHI.framework/Versions/A/SecurityHI`
* `/System/Library/Frameworks/CoreServices.framework/Versions/A/Frameworks/CarbonCore.framework/Versions/A/CarbonCore`
* `/System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/OpenScripting.framework/Versions/A/OpenScripting`
* `/System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/Ink.framework/Versions/A/Ink`
* `/System/Library/Frameworks/Carbon.framework/Versions/A/Carbon`
* `/System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/HIToolbox.framework/HIToolbox`

Mac OS 9.2.2 - HD:SRC:MacOSX.proj:CarbonLib.admin:CarbonLib.src:CarbonLib:Source:Printing:PMDictionary.cp
`CarbonLib` 1.0.4-1.3.1, 
https://github.com/phracker/MacOSX-SDKs/blob/master/MacOSX10.5.sdk/System/Library/Frameworks/CoreServices.framework/Versions/A/Frameworks/CarbonCore.framework/Versions/A/Headers/Threads.h

### Open Scripting Architecture (OSA)/AppleEvents/AppleScript
OSA was always aligned closely with Carbon, and various MacOS components (e.g. Finder) still expose AppleEvent dictionaries, for automation, and scripting. Parts of this are implemented, in `OpenScripting.framework`.

### Objective-C
The [`objc4-818.2`](https://opensource.apple.com/source/objc4/objc4-818.2/) package is supplied with MacOS 11.0.1, and can be built for Windows, and MacOS, and some vestigial iOS support exists. Portions of the implementation bear NeXT Software, Inc. copyright headers, or are modified from files provided by `llvmCore-3425.0.31`/`clang-1100.247.11.10.9`. 32-bit/64-bit ARM, and x86 platforms are also supported, in this version.

### Cocoa
Cocoa includes several components, such as Foundation, CoreFoundation, CFNet, CoreServices, and CoreGraphics.

### ColorSync
ColourSync is a technology for ensuring accurate colour reproduction, that has been present, since the Classic Mac OS. The MacOS 11 images include at least:
* `/System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/ColorSyncLegacy.framework/Versions/A/ColorSyncLegacy`
* `/System/Library/Frameworks/ColorSync.framework/Versions/A/ColorSync`
* `/System/Library/Frameworks/ColorSync.framework/Versions/A/XPCServices/com.apple.ColorSyncXPCAgent.xpc/Contents/MacOS/com.apple.ColorSyncXPCAgent`

### DiskArbitration

### Ink.framework
The Ink Framework (AKA, InkWell) 
S/System/Library/Frameworks/Carbon.framework/Versions/A/Frameworks/Ink.framework/Ink_
### IOKit
### OpenDirectory
### OpenCL
### OpenGL
### Quartz
### QuickTime

## DiskArbitration
Version [342.40.5](https://opensource.apple.com/source/DiskArbitration/DiskArbitration-342.40.5/) of the `DiskArbitation is included with MacOS 11.0.1. It uses the XPC IPC framework, and includes a portion of code, released by The University of California, Berkeley.
 
## `mDNSResponder`
Version [1310.40.42](https://opensource.apple.com/source/mDNSResponder/mDNSResponder-1310.40.42/) of the `mDNSResponder` daemon is supplied with Mac OS 11.0.1. Despite the claims of the ReadMe file, ports for VxWorks, Mac OS 9, and Windows have been removed, in this release.

## XNU Kernel
Version [7195.50.7.100.1](https://opensource.apple.com/source/xnu/xnu-7195.50.7.100.1/) of XNU is included with MacOS 11.0.1. It lacks support for PowerPC, but includes most of the source code, for the ports to 32-bit/64-bit ARM, and x86 CPUs. It includes Mach Operating System components, developed through 1987-1991, at Carnegie Mellon University, and OSF, likely corresponding to Mach 2.5-3, and OSF/1 Revision 1.3. Support for the IMG4 capsule format is implemented, for ARM-based systems, in this version.

Version [344](https://opensource.apple.com/source/xnu/xnu-344/) of XNU is included with Mac OS X 10.2. It includes support for 32-bit PowerPC, and x86 systems, and is "64-bit clean". The Mach subsystem is derived from OSF/1 Revision 1.3, and a Token Ring driver is present in the network stack, although some Mach 3.x code is not present. The HFS implementation is part of the XNU project, in this release, as is the UNIX File System/Fast File System implementation. Portions of the PowerPC baseport were derived from Mac OS 9. Portions of code from FreeBSD 2.2.5, 3.1, and 4.4 are also present, in this version.

Rhapsody DR2 was also derived from OSF/1 Revision 1.3, according to [Gunkies](http://gunkies.org/wiki/Darwin), and both [`boolean.h`](https://unix.superglobalmegacorp.com/cgi-bin/cvsweb.cgi/kernel/mach/boolean.h?rev=1.1.1.1;cvsroot=Darwin0), from Darwin 0.1, and running `strings` on the Rhapsody DR2 PowerPC installation ISO, reveals a claim that OSF/1 R1.3 is based on the "`OSF Research Institute MK6.1 (unencumbered) 1/31/1995`" kernel revision.

NeXTSTEP 0.9 is based on an early, proprietary version of CMU Mach (version string is "`NeXT Mach/4.3 0.9: Mon May  1 22:51:48 PDT 1989; /sources/projects/mk-0.9.49i0.83/RELEASE (kodak)`"), and 4.3BSD. It is not directly-based on XNU, although XNU is a descendent. 

OSF/1 contains some support for Mach-O binaries, and contributions from BSD4.3, DEC Ultrix, and UNIX SVR4. The NFS implementation, and SunRPC are seemingly from [SunOS](https://winworldpc.com/product/sunos/4x) 2.0-4.1. 
 
## `bootstrap_cmds`
Version [35](https://opensource.apple.com/source/bootstrap_cmds/bootstrap_cmds-35/) is included with Mac OS X 10.2. It seems to be derived from CMU Mach 2.5, and contains an OSF copyright string. This version contains support for 32-bit x86, and PowerPC systems.

Version [121](https://opensource.apple.com/source/bootstrap_cmds/bootstrap_cmds-121/) is included with MacOS 11.01. It seems to be derived from CMU Mach 2.5, and contains an OSF copyright string.

## AppleTalk Stack 
Version [79](https://opensource.apple.com/source/AppleTalk/AppleTalk-79/) is included with Mac OS X 10.2. The MakeFiles preambles bear NeXT Software, Inc. copyright headers, and part of the AppleTalk Transaction Protocol (ATP) implementation is derived from A/UX 3.0. This feature does not exist, in MacOS 11.0.1. 

## LibC
Version [262](https://opensource.apple.com/source/Libc/Libc-262/) is included with Mac OS X 10.2. Some files have OSF, Sun Microsystems, and NeXT copyright headers, and some are derived from a mixture of 4.4BSD, NetBSD, OpenBSD, and FreeBSD code:
```
.\" $FreeBSD: src/lib/libc/compat-43/creat.2,v 1.6.2.3 2001/12/14 18:33:49 ru Exp $
.\" $FreeBSD: src/lib/libc/compat-43/gethostid.3,v 1.5.2.5 2001/12/14 18:33:49 ru Exp $
.\" $FreeBSD: src/lib/libc/compat-43/killpg.2,v 1.6.2.3 2001/12/14 18:33:49 ru Exp $
# $FreeBSD: src/lib/libc/compat-43/Makefile.inc,v 1.11 2001/03/27 17:26:46 ru Exp $
.\" $FreeBSD: src/lib/libc/compat-43/setruid.3,v 1.5.2.5 2001/12/14 18:33:49 ru Exp $
.\" $FreeBSD: src/lib/libc/compat-43/sigblock.2,v 1.5.2.2 2001/12/21 10:07:08 ru Exp $
.\" $FreeBSD: src/lib/libc/compat-43/sigpause.2,v 1.5.2.5 2001/12/14 18:33:49 ru Exp $
.\" $FreeBSD: src/lib/libc/compat-43/sigsetmask.2,v 1.7.2.4 2001/12/14 18:33:49 ru Exp $
.\" $FreeBSD: src/lib/libc/compat-43/sigvec.2,v 1.9.2.7 2001/12/14 18:33:49 ru Exp $
 * Implementation of btree access method for 4.4BSD.
# $FreeBSD: src/lib/libc/db/btree/Makefile.inc,v 1.3 1999/08/27 23:58:16 peter Exp $
# $FreeBSD: src/lib/libc/db/db/Makefile.inc,v 1.3 1999/08/27 23:58:17 peter Exp $
# $FreeBSD: src/lib/libc/db/hash/Makefile.inc,v 1.4 2001/05/15 07:08:17 ru Exp $
# $FreeBSD: src/ldb/Makefile.inc,v 1.3 1999/08/27 23:58:15 peter Exp $
.\" $FreeBSD: src/lib/libc/db/man/btree.3,v 1.5 2001/10/01 16:08:50 ru Exp $
.\" $FreeBSD: src/lib/libc/db/man/dbm.3,v 1.5 2001/10/01 16:08:50 ru Exp $
.\" $FreeBSD: src/lib/libc/db/man/dbopen.3,v 1.5 2001/10/01 16:08:50 ru Exp $
.\" $FreeBSD: src/lib/libc/db/man/hash.3,v 1.6 2001/10/01 16:08:50 ru Exp $
# $FreeBSD: src/lib/libc/db/man/Makefile.inc,v 1.10 2001/03/27 17:26:46 ru Exp $
.\" $FreeBSD: src/lib/libc/db/man/mpool.3,v 1.9 2001/10/01 16:08:50 ru Exp $
.\" $FreeBSD: src/lib/libc/db/man/recno.3,v 1.6 2001/10/01 16:08:50 ru Exp $
# $FreeBSD: src/lib/libc/db/mpool/Makefile.inc,v 1.3 1999/08/27 23:58:23 peter Exp $
	 * We should only set st_size to 0 for pipes -- 4.4BSD has the fix so
# $FreeBSD: src/lib/libc/db/recno/Makefile.inc,v 1.3 1999/08/27 23:58:25 peter Exp $
		 * In 4.4BSD, stat(2) returns true for ISSOCK on pipes.
.\" $FreeBSD: src/lib/libc/gen/alarm.3,v 1.15 2001/10/01 16:08:50 ru Exp $
.\" $OpenBSD: arc4random.3,v 1.2 1997/04/27 22:40:25 angelos Exp $
.\" $FreeBSD: src/lib/libc/gen/arc4random.3,v 1.12 2001/10/01 16:08:50 ru Exp $
/* $FreeBSD: src/lib/libc/gen/arc4random.c,v 1.4 2000/01/27 23:06:13 jasone Exp $ */
 * Arc4 random number generator for OpenBSD.
 * OpenBSD project (for instance by leaving this copyright notice
.\" $OpenBSD: basename.3,v 1.12 2000/04/18 03:01:25 aaron Exp $
.\" $FreeBSD: src/lib/libc/gen/basename.3,v 1.4 2001/10/01 16:08:50 ru Exp $
/*	$OpenBSD: basename.c,v 1.4 1999/05/30 17:10:30 espie Exp $	*/
/*	$FreeBSD: src/lib/libc/gen/basename.c,v 1.1.2.2 2001/07/23 10:13:04 dd Exp $	*/
static char rcsid[] = "$OpenBSD: basename.c,v 1.4 1999/05/30 17:10:30 espie Exp $";
.\" $FreeBSD: src/lib/libc/gen/clock.3,v 1.10 2001/11/05 21:30:43 dwmalone Exp $
.\" $FreeBSD: src/lib/libc/gen/confstr.3,v 1.11 2001/10/01 16:08:50 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/ctermid.3,v 1.8 2001/10/01 16:08:50 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/daemon.3,v 1.10 2001/10/01 16:08:50 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/devname.3,v 1.11 2001/10/01 16:08:50 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/directory.3,v 1.12 2001/10/01 16:08:50 ru Exp $
.\" $OpenBSD: dirname.3,v 1.9 2000/04/18 03:01:25 aaron Exp $
.\" $FreeBSD: src/lib/libc/gen/dirname.3,v 1.4 2001/10/01 16:08:50 ru Exp $
/*	$OpenBSD: dirname.c,v 1.4 1999/05/30 17:10:30 espie Exp $	*/
/*	$FreeBSD: src/lib/libc/gen/dirname.c,v 1.1.2.2 2001/07/23 10:13:04 dd Exp $	*/
static char rcsid[] = "$OpenBSD: dirname.c,v 1.4 1999/05/30 17:10:30 espie Exp $";
.\" $FreeBSD: src/lib/libc/gen/err.3,v 1.18 2001/10/01 16:08:50 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/exec.3,v 1.16 2001/10/01 16:08:50 ru Exp $
.\" Copyright (c) 2000 The NetBSD Foundation, Inc.
.\" This file was contributed to The NetBSD Foundation by Allen Briggs.
.\"        This product includes software developed by the NetBSD
.\" 4. Neither the name of The NetBSD Foundation nor the names of its
.\" THIS SOFTWARE IS PROVIDED BY THE NETBSD FOUNDATION, INC. AND CONTRIBUTORS
.\" $FreeBSD: src/lib/libc/gen/fmtcheck.3,v 1.4 2001/10/01 16:08:50 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/fnmatch.3,v 1.9.2.3 2001/12/14 18:33:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/frexp.3,v 1.9 2001/10/01 16:08:50 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/ftok.3,v 1.14 2001/10/01 16:08:50 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/fts.3,v 1.13 2001/09/20 12:32:45 ru Exp $
 * we can do things quickly.  First, if it's a 4.4BSD file system, the type
.\" $FreeBSD: src/lib/libc/gen/getbootfile.3,v 1.9 2001/10/01 16:08:50 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/getbsize.3,v 1.8 2001/10/01 16:08:50 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/getcap.3,v 1.20 2001/10/01 16:08:50 ru Exp $
static char rcsid[] = "$OpenBSD: getcap.c,v 1.4 1997/02/01 04:35:33 deraadt Exp $";
.\" $FreeBSD: src/lib/libc/gen/getcwd.3,v 1.15 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/getdomainname.3,v 1.14 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/getfsent.3,v 1.9 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/getgrent.3,v 1.16 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/getgrouplist.3,v 1.7 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/gethostname.3,v 1.11 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/getloadavg.3,v 1.8 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/getmntinfo.3,v 1.11 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/getnetgrent.3,v 1.10 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/getobjformat.3,v 1.8 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/getpagesize.3,v 1.9 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/getpass.3,v 1.9 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/getpeereid.3,v 1.2 2001/08/21 19:32:47 dd Exp $
.\" $FreeBSD: src/lib/libc/gen/getpwent.3,v 1.18 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/getttyent.3,v 1.12 2001/10/01 16:08:51 ru Exp $
.\"	$NetBSD: getusershell.3,v 1.6 1999/03/22 19:44:42 garbled Exp $
.\"	$FreeBSD: src/lib/libc/gen/getusershell.3,v 1.10 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/getvfsbyname.3,v 1.12 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/getvfsent.3,v 1.24 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/glob.3,v 1.20 2001/10/01 16:08:51 ru Exp $
 * This assumes the BSD realloc, which only copies the block when its size
.\" $FreeBSD: src/lib/libc/gen/initgroups.3,v 1.10 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/isinf.3,v 1.7 2000/10/30 13:23:18 asmodai Exp $
static char rcsid[] = "$NetBSD: s_isnan.c,v 1.8 1995/05/10 20:47:36 jtc Exp $";
.\" $FreeBSD: src/lib/libc/gen/ldexp.3,v 1.8 2001/10/01 16:08:51 ru Exp $
.\" $NetBSD: lockf.3,v 1.2 1998/02/05 18:47:28 perry Exp $
.\" Copyright (c) 1997 The NetBSD Foundation, Inc.
.\" This code is derived from software contributed to The NetBSD Foundation
.\"        This product includes software developed by the NetBSD
.\" 4. Neither the name of The NetBSD Foundation nor the names of its
.\" THIS SOFTWARE IS PROVIDED BY THE NETBSD FOUNDATION, INC. AND CONTRIBUTORS
.\" $FreeBSD: src/lib/libc/gen/lockf.3,v 1.10 2001/10/01 16:08:51 ru Exp $
/*	$NetBSD: lockf.c,v 1.1 1997/12/20 20:23:18 kleink Exp $	*/
 * Copyright (c) 1997 The NetBSD Foundation, Inc.
 * This code is derived from software contributed to The NetBSD Foundation
 *        This product includes software developed by the NetBSD
 * 4. Neither the name of The NetBSD Foundation nor the names of its
 * THIS SOFTWARE IS PROVIDED BY THE NETBSD FOUNDATION, INC. AND CONTRIBUTORS
 * $FreeBSD: src/lib/libc/gen/lockf.c,v 1.5 2000/01/27 23:06:17 jasone Exp $
  "$FreeBSD: src/lib/libc/gen/lockf.c,v 1.5 2000/01/27 23:06:17 jasone Exp $";
# $FreeBSD: src/lib/libc/gen/Makefile.inc,v 1.80 2001/08/17 22:09:15 dd Exp $
.\" $FreeBSD: src/lib/libc/gen/modf.3,v 1.7 2001/10/01 16:08:51 ru Exp $
.\"	$NetBSD: msgctl.2,v 1.1 1995/10/16 23:49:15 jtc Exp $
.\"      This product includes software developed for the NetBSD Project
.\" $FreeBSD: src/lib/libc/gen/msgctl.3,v 1.16 2001/10/01 16:08:51 ru Exp $
.\"	$NetBSD: msgget.2,v 1.1 1995/10/16 23:49:19 jtc Exp $
.\"      This product includes software developed for the NetBSD Project
.\" $FreeBSD: src/lib/libc/gen/msgget.3,v 1.12 2001/10/01 16:08:51 ru Exp $
.\"	$NetBSD: msgrcv.2,v 1.1 1995/10/16 23:49:20 jtc Exp $
.\"      This product includes software developed for the NetBSD Project
.\" $FreeBSD: src/lib/libc/gen/msgrcv.3,v 1.16 2001/10/01 16:08:51 ru Exp $
.\"	$NetBSD: msgsnd.2,v 1.1 1995/10/16 23:49:24 jtc Exp $
.\"      This product includes software developed for the NetBSD Project
.\" $FreeBSD: src/lib/libc/gen/msgsnd.3,v 1.16 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/nice.3,v 1.11 2001/10/01 16:08:51 ru Exp $
.\"	$OpenBSD: nlist.3,v 1.2 1996/08/19 08:25:07 tholo Exp $
.\" $FreeBSD: src/lib/libc/gen/pause.3,v 1.8 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/popen.3,v 1.14 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/psignal.3,v 1.15 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/pwcache.3,v 1.10 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/raise.3,v 1.7 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/rand48.3,v 1.13 2001/10/01 16:08:51 ru Exp $
.\" Copyright (c) 2000 Peter Wemm <peter@FreeBSD.org>
.\" $FreeBSD: src/lib/libc/gen/rfork_thread.3,v 1.5 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/scandir.3,v 1.7 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/setjmp.3,v 1.9 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/setmode.3,v 1.8.2.3 2001/12/14 18:33:51 ru Exp $
  "$FreeBSD: src/lib/libc/gen/setmode.c,v 1.5.2.1 2001/03/05 09:34:10 obrien Exp $";
.\" $FreeBSD: src/lib/libc/gen/siginterrupt.3,v 1.13 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/signal.3,v 1.28 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/sigsetops.3,v 1.6 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/sleep.3,v 1.15 2001/10/01 16:08:51 ru Exp $
.\"	$NetBSD: stringlist.3,v 1.2 1997/04/09 08:59:25 kleink Exp $
.\" Copyright (c) 1997 The NetBSD Foundation, Inc.
.\" This file was contributed to The NetBSD Foundation by Luke Mewburn.
.\"        This product includes software developed by the NetBSD
.\" 4. Neither the name of The NetBSD Foundation nor the names of its
.\" THIS SOFTWARE IS PROVIDED BY THE NETBSD FOUNDATION, INC. AND CONTRIBUTORS
.\" $FreeBSD: src/lib/libc/gen/stringlist.3,v 1.7 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/strtofflags.3,v 1.7 2001/10/01 16:08:51 ru Exp $
  "$FreeBSD: src/lib/libc/gen/strtofflags.c,v 1.18.2.1 2000/06/28 01:52:24 joe Exp $";
.\" $FreeBSD: src/lib/libc/gen/sysconf.3,v 1.16 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/sysctl.3,v 1.51 2001/10/01 16:08:51 ru Exp $
 * <phk@FreeBSD.org> wrote this file.  As long as you retain this notice you
 * $FreeBSD: src/lib/libc/gen/sysctlbyname.c,v 1.4 1999/08/27 23:59:01 peter Exp $
.\" $FreeBSD: src/lib/libc/gen/syslog.3,v 1.22 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/tcgetpgrp.3,v 1.8 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/tcsendbreak.3,v 1.8 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/tcsetattr.3,v 1.9 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/tcsetpgrp.3,v 1.9 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/time.3,v 1.11 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/times.3,v 1.10 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/timezone.3,v 1.7 2000/11/10 17:44:58 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/ttyname.3,v 1.9 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/tzset.3,v 1.12 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/ualarm.3,v 1.15 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/uname.3,v 1.10 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/unvis.3,v 1.14 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/usleep.3,v 1.10.2.7 2001/12/14 18:33:51 ru Exp $
  "$FreeBSD: src/lib/libc/gen/usleep.c,v 1.25 2000/01/27 23:06:22 jasone Exp $";
.\" $FreeBSD: src/lib/libc/gen/utime.3,v 1.10 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/valloc.3,v 1.9 2001/10/01 16:08:51 ru Exp $
.\" $FreeBSD: src/lib/libc/gen/vis.3,v 1.18 2001/10/01 16:08:51 ru Exp $
# $FreeBSD: src/lib/libc/gmon/Makefile.inc,v 1.8 2001/03/27 17:26:47 ru Exp $
/* Pre-4BSD archives had these magic numbers in them. */
 * $FreeBSD: src/include/arpa/nameser_compat.h,v 1.1.2.1 1999/08/29 14:39:01 peter Exp $
/* See comments in <machine/ansi.h> about _BSD_RUNE_T_. */
unsigned long	___runetype __P((_BSD_CT_RUNE_T_));
_BSD_CT_RUNE_T_	___tolower __P((_BSD_CT_RUNE_T_));
_BSD_CT_RUNE_T_	___toupper __P((_BSD_CT_RUNE_T_));
__maskrune(_BSD_CT_RUNE_T_ _c, unsigned long _f)
__istype(_BSD_CT_RUNE_T_ c, unsigned long f)
static __inline _BSD_CT_RUNE_T_
__isctype(_BSD_CT_RUNE_T_ _c, unsigned long _f)
static __inline _BSD_CT_RUNE_T_
__toupper(_BSD_CT_RUNE_T_ _c)
static __inline _BSD_CT_RUNE_T_
__tolower(_BSD_CT_RUNE_T_ _c)
int             __maskrune __P((_BSD_CT_RUNE_T_, unsigned long));   
int		__istype  __P((_BSD_CT_RUNE_T_, unsigned long));
int             __isctype __P((_BSD_CT_RUNE_T_, unsigned long));   
_BSD_CT_RUNE_T_ __toupper __P((_BSD_CT_RUNE_T_));
_BSD_CT_RUNE_T_ __tolower __P((_BSD_CT_RUNE_T_));
 * _BSD_VA_LIST_ from <machine/ansi.h> and use it.
__dead void	verr __P((int, const char *, _BSD_VA_LIST_)) __attribute__((__noreturn__));
__dead void	verrx __P((int, const char *, _BSD_VA_LIST_)) __attribute__((__noreturn__));
void		vwarn __P((const char *, _BSD_VA_LIST_));
void		vwarnx __P((const char *, _BSD_VA_LIST_));
#ifdef	__STRICT_BSD__
/*	$OpenBSD: libgen.h,v 1.4 1999/05/28 22:00:22 espie Exp $	*/
/*	$FreeBSD: src/include/libgen.h,v 1.1.2.1 2000/11/12 18:01:51 adrian Exp $	*/
/*	$NetBSD: limits.h,v 1.8 1996/10/21 05:10:50 jtc Exp $	*/
/*	$OpenBSD: paths.h,v 1.10 1997/11/09 00:29:02 bri Exp $	*/
/*	$NetBSD: paths.h,v 1.10 1997/04/23 09:41:38 lukem Exp $	*/
/*	$NetBSD: pwd.h,v 1.11 1997/08/16 13:47:21 lukem Exp $	*/
#ifndef	_BSD_RUNE_T_DEFINED_
#define _BSD_RUNE_T_DEFINED_
typedef	_BSD_RUNE_T_	rune_t;
#ifndef	_BSD_SIZE_T_DEFINED_
#define _BSD_SIZE_T_DEFINED_
typedef	_BSD_SIZE_T_	size_t;
#ifndef	_BSD_WCHAR_T_DEFINED_
#define _BSD_WCHAR_T_DEFINED_
typedef	_BSD_WCHAR_T_	wchar_t;
#ifndef _BSD_SEMAPHORE_H
#define _BSD_SEMAPHORE_H
#endif /* _BSD_SEMAPHORE_H */
#ifndef _BSD_SETJMP_H
#define _BSD_SETJMP_H
#endif /* _BSD_SETJMP_H */
        #undef __STRICT_BSD__
/*	$OpenBSD: stddef.h,v 1.2 1997/09/21 10:45:52 niklas Exp $	*/
/*	$NetBSD: stddef.h,v 1.4 1994/10/26 00:56:26 cgd Exp $	*/
typedef	_BSD_PTRDIFF_T_	ptrdiff_t;
#ifndef	_BSD_SIZE_T_DEFINED_
#define	_BSD_SIZE_T_DEFINED_
typedef	_BSD_SIZE_T_	size_t;
#ifndef _BSD_RUNE_T_DEFINED_
#define _BSD_RUNE_T_DEFINED_
typedef _BSD_RUNE_T_    rune_t;
#ifndef	_BSD_WCHAR_T_DEFINED_
#define	_BSD_WCHAR_T_DEFINED_
typedef	_BSD_WCHAR_T_	wchar_t;
#ifndef	_BSD_SIZE_T_DEFINED_
#define	_BSD_SIZE_T_DEFINED_
typedef	_BSD_SIZE_T_	size_t;
int	 vfprintf __P((FILE *, const char *, _BSD_VA_LIST_));
int	 vprintf __P((const char *, _BSD_VA_LIST_));
int	 vsprintf __P((char *, const char *, _BSD_VA_LIST_));
int	 vasprintf __P((char **, const char *, _BSD_VA_LIST_));
int	 vsnprintf __P((char *, size_t, const char *, _BSD_VA_LIST_));
int	 vscanf __P((const char *, _BSD_VA_LIST_));
int	 vsscanf __P((const char *, const char *, _BSD_VA_LIST_));
int	__svfscanf __P((FILE *, const char *, _BSD_VA_LIST_));
#ifndef	_BSD_SIZE_T_DEFINED_
#define	_BSD_SIZE_T_DEFINED_
typedef	_BSD_SIZE_T_	size_t;
#ifndef _BSD_RUNE_T_DEFINED_
#define _BSD_RUNE_T_DEFINED_
typedef _BSD_WCHAR_T_   rune_t;
#ifndef	_BSD_WCHAR_T_DEFINED_
#define	_BSD_WCHAR_T_DEFINED_
typedef	_BSD_WCHAR_T_	wchar_t;
#ifndef	_BSD_SIZE_T_DEFINED_
#define	_BSD_SIZE_T_DEFINED_
typedef	_BSD_SIZE_T_	size_t;
#ifndef	_BSD_CLOCK_T_DEFINED_
#define _BSD_CLOCK_T_DEFINED_
typedef	_BSD_CLOCK_T_	clock_t;
#ifndef	_BSD_TIME_T_DEFINED_
#define	_BSD_TIME_T_DEFINED_
typedef	_BSD_TIME_T_	time_t;
#ifndef	_BSD_SIZE_T_DEFINED_
#define	_BSD_SIZE_T_DEFINED_
typedef	_BSD_SIZE_T_	size_t;
#define NOSOLAR			/* 4BSD doesn't currently handle solar time */
/*	$NetBSD: util.h,v 1.10 1997/12/01 02:25:46 lukem Exp $	*/
 * $FreeBSD: src/lib/libc/locale/big5.c,v 1.3.2.2 2001/03/05 10:02:54 obrien Exp $
 * $FreeBSD: src/lib/libc/locale/collate.c,v 1.21.2.1 2001/03/05 10:10:22 obrien Exp $
 * $FreeBSD: src/lib/libc/locale/collate.h,v 1.9 1999/09/12 21:15:14 dt Exp $
 * $FreeBSD: src/lib/libc/locale/collcmp.c,v 1.12.2.1 2000/08/22 01:54:39 jhb Exp $
.\" $FreeBSD: src/lib/libc/locale/ctype.3,v 1.6.2.3 2001/12/14 18:33:54 ru Exp $
.\" $FreeBSD: src/lib/libc/locale/euc.4,v 1.8.2.1 2001/07/22 12:06:40 dd Exp $
 * $FreeBSD: src/lib/libc/locale/euc.c,v 1.3.6.1 2000/06/04 21:47:39 ache Exp $
.\" $FreeBSD: src/lib/libc/locale/isalnum.3,v 1.7.2.7 2001/12/14 18:33:54 ru Exp $
.\" $FreeBSD: src/lib/libc/locale/isalpha.3,v 1.7.2.6 2001/12/14 18:33:54 ru Exp $
.\" $FreeBSD: src/lib/libc/locale/isascii.3,v 1.5.2.5 2001/12/14 18:33:54 ru Exp $
.\" $FreeBSD: src/lib/libc/locale/isblank.3,v 1.4.2.3 2001/12/14 18:33:54 ru Exp $
.\" $FreeBSD: src/lib/libc/locale/iscntrl.3,v 1.6.2.5 2001/12/14 18:33:54 ru Exp $
 * $FreeBSD: src/lib/libc/locale/isctype.c,v 1.7 2000/02/08 07:43:24 obrien Exp $
.\" $FreeBSD: src/lib/libc/locale/isdigit.3,v 1.6.2.5 2001/12/14 18:33:54 ru Exp $
.\" $FreeBSD: src/lib/libc/locale/isgraph.3,v 1.7.2.5 2001/12/14 18:33:54 ru Exp $
.\" $FreeBSD: src/lib/libc/locale/islower.3,v 1.7.2.5 2001/12/14 18:33:54 ru Exp $
.\" $FreeBSD: src/lib/libc/locale/isprint.3,v 1.7.2.5 2001/12/14 18:33:54 ru Exp $
.\" $FreeBSD: src/lib/libc/locale/ispunct.3,v 1.7.2.5 2001/12/14 18:33:54 ru Exp $
.\" $FreeBSD: src/lib/libc/locale/isspace.3,v 1.6.2.5 2001/12/14 18:33:54 ru Exp $
.\" $FreeBSD: src/lib/libc/locale/isupper.3,v 1.8.2.5 2001/12/14 18:33:54 ru Exp $
.\" $FreeBSD: src/lib/libc/locale/isxdigit.3,v 1.6.2.5 2001/12/14 18:33:54 ru Exp $
  "$FreeBSD: src/lib/libc/locale/localeconv.c,v 1.1.1.1.14.1 2001/03/05 10:21:18 obrien Exp $";
# $FreeBSD: src/lib/libc/locale/Makefile.inc,v 1.20 2001/05/03 15:12:52 phantom Exp $
.\" $FreeBSD: src/lib/libc/locale/mbrune.3,v 1.6.2.4 2001/12/14 18:33:54 ru Exp $
 *    ja_JP.SJIS locale table for BSD4.4/rune
 * $FreeBSD: src/lib/libc/locale/mskanji.c,v 1.2.8.2 2001/03/05 10:22:45 obrien Exp $
.\" Donn Seeley of BSDI.
.\" $FreeBSD: src/lib/libc/locale/multibyte.3,v 1.6.2.5 2001/12/14 18:33:54 ru Exp $
.\" $FreeBSD: src/lib/libc/locale/nl_langinfo.3,v 1.2 2001/09/17 08:18:45 ache Exp $
 * $FreeBSD: src/lib/libc/locale/none.c,v 1.2.8.1 2001/03/05 10:25:03 obrien Exp $
.\" $FreeBSD: src/lib/libc/locale/rune.3,v 1.10.2.6 2001/12/14 18:33:54 ru Exp $
 * $FreeBSD: src/lib/libc/locale/rune.c,v 1.5.8.1 2001/03/05 10:26:02 obrien Exp $
 * $FreeBSD: src/lib/libc/locale/runetype.c,v 1.5.8.1 2000/06/04 21:47:39 ache Exp $
	_BSD_CT_RUNE_T_ c;
.\" Donn Seeley at BSDI.
.\" $FreeBSD: src/lib/libc/locale/setlocale.3,v 1.15.2.5 2001/12/14 18:33:55 ru Exp $
  "$FreeBSD: src/lib/libc/locale/setlocale.c,v 1.25.2.4 2001/03/05 13:08:42 ru Exp $";
#ifndef __NETBSD_SYSCALLS
 * $FreeBSD: src/lib/libc/locale/setrunelocale.c,v 1.14.6.1 2000/06/04 21:47:39 ache Exp $
#ifndef __NETBSD_SYSCALLS
 * $FreeBSD: src/lib/libc/locale/table.c,v 1.13.2.1 2000/06/04 21:47:39 ache Exp $
.\" $FreeBSD: src/lib/libc/locale/toascii.3,v 1.4.2.2 2001/12/14 18:33:55 ru Exp $
.\" $FreeBSD: src/lib/libc/locale/tolower.3,v 1.6.2.4 2001/12/14 18:33:55 ru Exp $
 * $FreeBSD: src/lib/libc/locale/tolower.c,v 1.5.8.1 2000/06/04 21:47:39 ache Exp $
_BSD_CT_RUNE_T_
	_BSD_CT_RUNE_T_ c;
.\" $FreeBSD: src/lib/libc/locale/toupper.3,v 1.5.2.5 2001/12/14 18:33:55 ru Exp $
 * $FreeBSD: src/lib/libc/locale/toupper.c,v 1.5.8.1 2000/06/04 21:47:39 ache Exp $
_BSD_CT_RUNE_T_
	_BSD_CT_RUNE_T_ c;
.\" $FreeBSD: src/lib/libc/locale/utf2.4,v 1.8.2.1 2001/03/06 16:45:58 ru Exp $
 * $FreeBSD: src/lib/libc/locale/utf2.c,v 1.3.2.2 2001/03/05 10:27:18 obrien Exp $
# $FreeBSD: src/lib/libc/Makefile,v 1.31 2001/08/13 21:48:43 peter Exp $
# $FreeBSD: src/lMakefile.inc,v 1.7 2001/04/04 18:17:25 tmm Exp $
# the BSD build system.
# versions of libc with debugging enabled, unstripped.  The BSD style
.\" $FreeBSD: src/lib/libc/net/addr2ascii.3,v 1.12 2001/10/01 16:08:55 ru Exp $
.\" $FreeBSD: src/lib/libc/net/byteorder.3,v 1.8 2001/10/01 16:08:55 ru Exp $
.\" $FreeBSD: src/lib/libc/net/ethers.3,v 1.18 2001/10/01 16:08:55 ru Exp $
.\"	$FreeBSD: src/lib/libc/net/getaddrinfo.3,v 1.17 2001/10/01 16:08:55 ru Exp $
.\" $FreeBSD: src/lib/libc/net/gethostbyname.3,v 1.25 2001/10/01 16:08:55 ru Exp $
.\"	$FreeBSD: src/lib/libc/net/getifaddrs.3,v 1.6 2001/10/01 16:08:55 ru Exp $
.\"	BSDI	getifaddrs.3,v 2.5 2000/02/23 14:51:59 dab Exp
implementation first appeared in BSDi
.\"	$FreeBSD: src/lib/libc/net/getipnodebyname.3,v 1.8 2001/10/01 16:08:55 ru Exp $
.\"	$FreeBSD: src/lib/libc/net/getnameinfo.3,v 1.11 2001/10/01 16:08:55 ru Exp $
.\" $FreeBSD: src/lib/libc/net/getnetent.3,v 1.16 2001/10/01 16:08:55 ru Exp $
.\" $FreeBSD: src/lib/libc/net/getprotoent.3,v 1.8 2001/10/01 16:08:55 ru Exp $
.\" $FreeBSD: src/lib/libc/net/getservent.3,v 1.12 2001/10/01 16:08:55 ru Exp $
.\"	$NetBSD: hesiod.3,v 1.1 1999/01/25 03:43:04 lukem Exp $
.\"	$FreeBSD: src/lib/libc/net/hesiod.3,v 1.3 2001/10/01 16:08:55 ru Exp $
.\"	$FreeBSD: src/lib/libc/net/if_indextoname.3,v 1.7 2001/10/01 16:08:55 ru Exp $
.\" $FreeBSD: src/lib/libc/net/inet.3,v 1.19 2001/10/01 16:08:55 ru Exp $
.\" $FreeBSD: src/lib/libc/net/inet6_option_space.3,v 1.8 2001/10/01 16:08:55 ru Exp $
.\" $FreeBSD: src/lib/libc/net/inet6_rthdr_space.3,v 1.8 2001/10/01 16:08:55 ru Exp $
.\"	$NetBSD: inet_net.3,v 1.4 1999/03/22 19:44:52 garbled Exp $
.\" Copyright (c) 1997 The NetBSD Foundation, Inc.
.\" This code is derived from software contributed to The NetBSD Foundation
.\"        This product includes software developed by the NetBSD
.\" 4. Neither the name of The NetBSD Foundation nor the names of its
.\" THIS SOFTWARE IS PROVIDED BY THE NETBSD FOUNDATION, INC. AND CONTRIBUTORS
.\" $FreeBSD: src/lib/libc/net/inet_net.3,v 1.1 2001/08/31 10:54:44 ru Exp $
.\" Donn Seeley at BSDI.
.\" $FreeBSD: src/lib/libc/net/linkaddr.3,v 1.12 2001/10/01 16:08:56 ru Exp $
# $FreeBSD: src/lib/libc/net/Makefile.inc,v 1.43 2001/10/23 06:22:14 imp Exp $
.\" $FreeBSD: src/lib/libc/net/ns.3,v 1.10 2001/10/01 16:08:56 ru Exp $
.\"	$NetBSD: nsdispatch.3,v 1.8 1999/03/22 19:44:53 garbled Exp $
.\"	$FreeBSD: src/lib/libc/net/nsdispatch.3,v 1.5 2001/10/01 16:08:56 ru Exp $
.\" Copyright (c) 1997, 1998, 1999 The NetBSD Foundation, Inc.
.\" This code is derived from software contributed to The NetBSD Foundation
.\"        This product includes software developed by the NetBSD
.\" 4. Neither the name of The NetBSD Foundation nor the names of its
.\" THIS SOFTWARE IS PROVIDED BY THE NETBSD FOUNDATION, INC. AND CONTRIBUTORS
.\" $FreeBSD: src/lib/libc/net/rcmd.3,v 1.20 2001/10/01 16:08:56 ru Exp $
.\"	$OpenBSD: rcmdsh.3,v 1.6 1999/07/05 04:41:00 aaron Exp $
.\" $FreeBSD: src/lib/libc/net/rcmdsh.3,v 1.2 2001/11/09 15:19:25 ru Exp $
.\" $FreeBSD: src/lib/libc/net/resolver.3,v 1.21 2001/10/01 16:08:56 ru Exp $
#	from $NetBSD: Makefile.inc,v 1.7 1995/02/27 13:06:20 cgd Exp $
# $FreeBSD: src/lib/libc/nls/Makefile.inc,v 1.7 2001/03/27 17:26:48 ru Exp $
# $FreeBSD: src/lib/libc/posix1e/Makefile.inc,v 1.6 2001/09/01 00:00:50 rwatson Exp $
MAINTAINER=	rwatson@FreeBSD.org
.\" $FreeBSD: src/share/man/man3/pthread.3,v 1.12.2.4 2001/08/17 13:08:36 ru Exp $
.\" Copyright (C) 2000 Jason Evans <jasone@FreeBSD.org>.
.\" $FreeBSD: src/lib/libc_r/man/pthread_attr.3,v 1.4.2.5 2001/08/17 15:42:51 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_cancel.3,v 1.3.2.3 2001/03/06 16:46:08 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_cleanup_pop.3,v 1.5.2.3 2001/08/17 15:42:51 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_cleanup_push.3,v 1.5.2.4 2001/08/17 15:42:51 ru Exp $
.\" Copyright (C) 2000 Jason Evans <jasone@FreeBSD.org>.
.\" $FreeBSD: src/lib/libc_r/man/pthread_condattr.3,v 1.9 2001/10/01 16:09:09 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_cond_broadcast.3,v 1.5.2.4 2001/08/17 15:42:51 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_cond_destroy.3,v 1.6.2.4 2001/08/17 15:42:51 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_cond_init.3,v 1.6.2.5 2001/08/17 15:42:51 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_cond_signal.3,v 1.5.2.4 2001/08/17 15:42:51 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_cond_timedwait.3,v 1.8.2.6 2001/08/17 15:42:51 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_cond_wait.3,v 1.8.2.4 2001/08/17 15:42:51 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_create.3,v 1.9.2.4 2001/08/17 15:42:51 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_detach.3,v 1.6.2.5 2001/08/17 15:42:51 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_equal.3,v 1.4.2.5 2001/08/17 15:42:51 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_exit.3,v 1.8.2.6 2001/08/17 15:42:51 ru Exp $
.\" Copyright (C) 2000 Jason Evans <jasone@FreeBSD.org>.
.\" $FreeBSD: src/lib/libc_r/man/pthread_schedparam.3,v 1.2.2.4 2001/08/17 15:42:52 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_getspecific.3,v 1.6.2.3 2001/08/17 15:42:51 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_join.3,v 1.7.2.4 2001/08/17 15:42:51 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_key_create.3,v 1.6.2.4 2001/08/17 15:42:51 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_key_delete.3,v 1.6.2.4 2001/08/17 15:42:51 ru Exp $
.\" Copyright (C) 2000 Jason Evans <jasone@FreeBSD.org>.
.\" $FreeBSD: src/lib/libc_r/man/pthread_mutexattr.3,v 1.2.2.5 2001/08/17 15:42:52 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_mutex_destroy.3,v 1.5.2.4 2001/08/17 15:42:51 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_mutex_init.3,v 1.6.2.4 2001/08/17 15:42:51 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_mutex_lock.3,v 1.5.2.4 2001/08/17 15:42:51 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_mutex_trylock.3,v 1.5.2.4 2001/08/17 15:42:51 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_mutex_unlock.3,v 1.5.2.4 2001/08/17 15:42:51 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_once.3,v 1.6.2.6 2001/08/17 15:42:52 ru Exp $
 * $FreeBSD: src/lib/libc_r/uthread/uthread_rwlock.c,v 1.6 2001/04/10 04:19:20 deischen Exp $
 *	   Ported from FreeBSD
.\" $FreeBSD: src/lib/libc_r/man/pthread_rwlockattr_destroy.3,v 1.6 2001/10/01 16:09:09 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_rwlockattr_getpshared.3,v 1.8 2001/10/01 16:09:09 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_rwlockattr_init.3,v 1.6 2001/10/01 16:09:09 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_rwlockattr_setpshared.3,v 1.7 2001/10/01 16:09:09 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_rwlock_destroy.3,v 1.6 2001/10/01 16:09:09 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_rwlock_init.3,v 1.5 2001/10/01 16:09:09 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_rwlock_rdlock.3,v 1.4 2001/10/01 16:09:09 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_rwlock_unlock.3,v 1.4 2001/10/01 16:09:09 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_rwlock_wrlock.3,v 1.4 2001/10/01 16:09:09 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_self.3,v 1.4.2.4 2001/08/17 15:42:52 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_testcancel.3,v 1.2.2.3 2001/08/17 15:42:52 ru Exp $
.\" $FreeBSD: src/lib/libc_r/man/pthread_setspecific.3,v 1.6.2.4 2001/08/17 15:42:52 ru Exp $
# $FreeBSD: src/lib/libc/quad/Makefile.inc,v 1.8 1999/08/28 00:00:27 peter Exp $
# $FreeBSD: src/lib/libc/regex/Makefile.inc,v 1.6 2001/03/27 17:26:51 ru Exp $
.\" $FreeBSD: src/lib/libc/regex/regex.3,v 1.9 2001/10/01 16:08:58 ru Exp $
.\" $FreeBSD: src/lib/libc/regex/re_format.7,v 1.9 2001/07/15 07:53:08 dd Exp $
# $FreeBSD: src/lib/libc/rpc/Makefile.inc,v 1.21 2001/10/04 21:03:17 wpaul Exp $
/*	$OpenBSD: asprintf.c,v 1.4 1998/06/21 22:13:46 millert Exp $	*/
static char rcsid[] = "$FreeBSD: src/lib/libc/stdio/asprintf.c,v 1.6 1999/08/28 00:00:55 peter Exp $";
.\" $FreeBSD: src/lib/libc/stdio/fclose.3,v 1.11 2001/10/01 16:08:58 ru Exp $
.\" $FreeBSD: src/lib/libc/stdio/ferror.3,v 1.6 2001/10/01 16:08:59 ru Exp $
.\" $FreeBSD: src/lib/libc/stdio/fflush.3,v 1.8 2001/10/01 16:08:59 ru Exp $
.\" $FreeBSD: src/lib/libc/stdio/fgetln.3,v 1.7 2001/10/01 16:08:59 ru Exp $
.\" $FreeBSD: src/lib/libc/stdio/fgets.3,v 1.12 2001/10/01 16:08:59 ru Exp $
.\" $FreeBSD: src/lib/libc/stdio/fopen.3,v 1.12 2001/10/01 16:08:59 ru Exp $
.\" $FreeBSD: src/lib/libc/stdio/fputs.3,v 1.8 2001/10/01 16:08:59 ru Exp $
.\" $FreeBSD: src/lib/libc/stdio/fread.3,v 1.8 2001/10/01 16:08:59 ru Exp $
.\" $FreeBSD: src/lib/libc/stdio/fseek.3,v 1.19 2001/10/01 16:08:59 ru Exp $
.\" $FreeBSD: src/lib/libc/stdio/funopen.3,v 1.12 2001/10/01 16:08:59 ru Exp $
  "$FreeBSD: src/lib/libc/stdio/fvwrite.c,v 1.10 1999/08/28 00:01:06 peter Exp $";
.\" $FreeBSD: src/lib/libc/stdio/getc.3,v 1.11 2001/10/01 16:08:59 ru Exp $
# $FreeBSD: src/lib/libc/stdio/Makefile.inc,v 1.20 2001/03/27 17:26:52 ru Exp $
.\" $FreeBSD: src/lib/libc/stdio/mktemp.3,v 1.17 2001/10/01 16:08:59 ru Exp $
  "$FreeBSD: src/lib/libc/stdio/mktemp.c,v 1.19.2.1 2001/01/20 09:35:24 kris Exp $";
.\" $FreeBSD: src/lib/libc/stdio/printf.3,v 1.17.2.10 2001/12/14 18:33:57 ru Exp $
.An Peter Wemm Aq peter@FreeBSD.org
.\" $FreeBSD: src/lib/libc/stdio/putc.3,v 1.8 2001/10/01 16:08:59 ru Exp $
.\" $FreeBSD: src/lib/libc/stdio/remove.3,v 1.9 2001/10/01 16:08:59 ru Exp $
  "$FreeBSD: src/lib/libc/stdio/remove.c,v 1.6.2.1 2000/09/20 04:43:12 jkh Exp $";
.\" $FreeBSD: src/lib/libc/stdio/scanf.3,v 1.13 2001/10/01 16:08:59 ru Exp $
.\" $FreeBSD: src/lib/libc/stdio/setbuf.3,v 1.10 2001/10/01 16:08:59 ru Exp $
.\" $FreeBSD: src/lib/libc/stdio/stdio.3,v 1.18 2001/10/01 16:08:59 ru Exp $
.\" $FreeBSD: src/lib/libc/stdio/tmpnam.3,v 1.10 2001/10/01 16:08:59 ru Exp $
.\" $FreeBSD: src/lib/libc/stdio/ungetc.3,v 1.12 2001/10/01 16:08:59 ru Exp $
/*	$OpenBSD: vasprintf.c,v 1.4 1998/06/21 22:13:47 millert Exp $	*/
static char rcsid[] = "$FreeBSD: src/lib/libc/stdio/vasprintf.c,v 1.11 1999/08/28 00:01:19 peter Exp $";
	_BSD_VA_LIST_ ap;
		 * Those marked `compat' are for 4.[123]BSD compatibility.
	_BSD_VA_LIST_ ap;
	_BSD_VA_LIST_ ap;
	_BSD_VA_LIST_ ap;
	_BSD_VA_LIST_ ap;
	_BSD_VA_LIST_ ap;
.\" $OpenBSD: a64l.3,v 1.5 2000/04/20 13:50:01 aaron Exp $
static char *rcsid = "$OpenBSD: a64l.c,v 1.3 1997/08/17 22:58:34 millert Exp $";
.\" $FreeBSD: src/lib/libc/stdlib/abort.3,v 1.9 2001/09/09 18:52:00 asmodai Exp $
.\" $FreeBSD: src/lib/libc/stdlib/abs.3,v 1.10 2001/09/07 14:46:35 asmodai Exp $
.\" $FreeBSD: src/lib/libc/stdlib/alloca.3,v 1.8 2001/09/07 14:46:35 asmodai Exp $
.\" $FreeBSD: src/lib/libc/stdlib/atexit.3,v 1.7 2001/09/07 14:46:35 asmodai Exp $
.\" $FreeBSD: src/lib/libc/stdlib/atof.3,v 1.12 2001/09/26 20:10:10 asmodai Exp $
.\" $FreeBSD: src/lib/libc/stdlib/atoi.3,v 1.8 2001/10/01 12:44:24 ru Exp $
.\" $FreeBSD: src/lib/libc/stdlib/atol.3,v 1.6 2001/09/07 14:46:35 asmodai Exp $
.\" $FreeBSD: src/lib/libc/stdlib/bsearch.3,v 1.8 2001/09/07 14:46:35 asmodai Exp $
.\" $FreeBSD: src/lib/libc/stdlib/div.3,v 1.6 2001/09/07 14:46:35 asmodai Exp $
.\" $FreeBSD: src/lib/libc/stdlib/exit.3,v 1.10 2001/09/07 14:46:35 asmodai Exp $
.\" $FreeBSD: src/lib/libc/stdlib/getenv.3,v 1.12 2001/09/07 14:46:35 asmodai Exp $
.\" $FreeBSD: src/lib/libc/stdlib/getopt.3,v 1.20 2001/09/07 14:46:35 asmodai Exp $
.\" $FreeBSD: src/lib/libc/stdlib/getsubopt.3,v 1.9 2001/09/07 14:46:35 asmodai Exp $
.\" $FreeBSD: src/lib/libc/stdlib/hcreate.3,v 1.2 2001/07/09 15:54:36 ru Exp $
 * the BSD quicksort does median selection so that the chance of finding
static char *rcsid = "$OpenBSD: l64a.c,v 1.3 1997/08/17 22:58:34 millert Exp $";
.\" $FreeBSD: src/lib/libc/stdlib/labs.3,v 1.7 2001/09/07 14:46:35 asmodai Exp $
.\" $FreeBSD: src/lib/libc/stdlib/ldiv.3,v 1.7 2001/09/07 14:46:35 asmodai Exp $
# $FreeBSD: src/lib/libc/stdlib/Makefile.inc,v 1.32 2001/09/07 13:03:16 phantom Exp $
#  XXX FreeBSD's code. NetBSD kludged this with Long = int32_t and
.\" $FreeBSD: src/lib/libc/stdlib/malloc.3,v 1.49 2001/11/05 00:39:27 dd Exp $
.An Poul-Henning Kamp Aq phk@FreeBSD.org
.\" $FreeBSD: src/lib/libc/stdlib/memory.3,v 1.11 2001/09/07 14:46:35 asmodai Exp $
.\" $FreeBSD: src/lib/libc/stdlib/qsort.3,v 1.10 2001/09/07 14:46:35 asmodai Exp $
.\" $FreeBSD: src/lib/libc/stdlib/radixsort.3,v 1.9 2001/09/07 14:46:35 asmodai Exp $
.\" $FreeBSD: src/lib/libc/stdlib/rand.3,v 1.12 2001/09/07 14:46:36 asmodai Exp $
 * $FreeBSD: src/lib/libc/stdlib/rand.c,v 1.2.2.1 2001/03/05 11:33:57 obrien Exp $
.\" $FreeBSD: src/lib/libc/stdlib/random.3,v 1.17 2001/09/07 14:46:36 asmodai Exp $
 * $FreeBSD: src/lib/libc/stdlib/reallocf.c,v 1.3 1999/08/28 00:01:37 peter Exp $
.\" $FreeBSD: src/lib/libc/stdlib/realpath.3,v 1.10 2001/09/07 14:46:36 asmodai Exp $
.\" Copyright (c) 2001 Jeroen Ruigrok van der Werven <asmodai@FreeBSD.org>
.\" $FreeBSD: src/lib/libc/stdlib/strfmon.3,v 1.3 2001/10/01 13:50:03 ru Exp $
.An Alexey Zelkin Aq phantom@FreeBSD.org .
.An Jeroen Ruigrok van der Werven Aq asmodai@FreeBSD.org
.\" $FreeBSD: src/lib/libc/stdlib/strtod.3,v 1.13 2001/09/07 14:46:36 asmodai Exp $
static char *rcsid = "$OpenBSD: strtod.c,v 1.9 1997/03/25 17:07:30 rahnds Exp $";
.\" $FreeBSD: src/lib/libc/stdlib/strtol.3,v 1.14 2001/09/11 09:39:23 ru Exp $
  "$FreeBSD: src/lib/libc/stdlib/strtoll.c,v 1.5.2.1 2001/03/02 09:45:20 obrien Exp $";
  "$FreeBSD: src/lib/libc/stdlib/strtoq.c,v 1.4.6.1 2001/03/02 09:45:20 obrien Exp $";
.\" $FreeBSD: src/lib/libc/stdlib/strtoul.3,v 1.14 2001/09/11 09:39:23 ru Exp $
  "$FreeBSD: src/lib/libc/stdlib/strtoull.c,v 1.5.2.1 2001/03/02 09:45:20 obrien Exp $";
  "$FreeBSD: src/lib/libc/stdlib/strtouq.c,v 1.4.8.1 2001/03/02 09:45:20 obrien Exp $";
.\" $FreeBSD: src/lib/libc/stdlib/system.3,v 1.10 2001/09/07 14:46:36 asmodai Exp $
.\" $NetBSD$
.\"	OpenBSD: tsearch.3,v 1.2 1998/06/21 22:13:49 millert Exp
.\" $FreeBSD: src/lib/libc/stdlib/tsearch.3,v 1.7 2001/09/07 14:46:36 asmodai Exp $
** $FreeBSD: src/lib/libc/stdtime/asctime.c,v 1.7.6.1 2001/03/05 11:37:20 obrien Exp $
.\" $FreeBSD: src/lib/libc/stdtime/ctime.3,v 1.11.2.6 2001/10/02 11:36:10 ru Exp $
** $FreeBSD: src/lib/libc/stdtime/difftime.c,v 1.4.8.1 2001/03/05 11:37:21 obrien Exp $
** $FreeBSD: src/lib/libc/stdtime/localtime.c,v 1.25.2.1 2001/03/05 11:37:21 obrien Exp $
	/* XXX The following is from OpenBSD, and I'm not sure it is correct */
	 * is what BSD currently has.
# $FreeBSD: src/lib/libc/stdtime/Makefile.inc,v 1.13 2001/10/28 19:54:49 dillon Exp $
/* $FreeBSD: src/lib/libc/stdtime/private.h,v 1.6.8.1 2000/08/23 00:19:15 jhb Exp $ */
.\" $FreeBSD: src/lib/libc/stdtime/strftime.3,v 1.18.2.7 2001/12/14 18:33:59 ru Exp $
  "$FreeBSD: src/lib/libc/stdtime/strftime.c,v 1.25.2.3 2001/02/18 04:06:49 kris Exp $";
				** FreeBSD extensions
.\" $FreeBSD: src/lib/libc/stdtime/strptime.3,v 1.9.2.7 2001/12/14 18:33:59 ru Exp $
 * I'm not sure why that's "plain unacceptable" to the FreeBSD team.
  "$FreeBSD: src/lib/libc/stdtime/strptime.c,v 1.17.2.2 2001/07/31 00:06:24 dd Exp $";
.\" $FreeBSD: src/lib/libc/stdtime/time2posix.3,v 1.9.2.4 2001/12/14 18:33:59 ru Exp $
 * Copyright (c) 1997 FreeBSD Inc.
 * $FreeBSD: src/lib/libc/stdtime/timelocal.c,v 1.8.2.2 2000/10/26 16:21:35 ache Exp $
 * Copyright (c) 1997 FreeBSD Inc.
 * $FreeBSD: src/lib/libc/stdtime/timelocal.h,v 1.5.2.1 2000/10/26 16:21:35 ache Exp $
.\" $FreeBSD: src/lib/libc/stdtime/tzfile.5,v 1.8.2.2 2001/08/17 15:42:43 ru Exp $
.\" $FreeBSD: src/lib/libc/string/bcmp.3,v 1.8 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/bcopy.3,v 1.7 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/bstring.3,v 1.7 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/bzero.3,v 1.7 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/ffs.3,v 1.5 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/index.3,v 1.6 2001/10/01 16:09:00 ru Exp $
# $FreeBSD: src/lib/libc/string/Makefile.inc,v 1.25 2001/10/10 02:17:35 ache Exp $
.\" $FreeBSD: src/lib/libc/string/memccpy.3,v 1.6 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/memchr.3,v 1.7 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/memcmp.3,v 1.8 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/memcpy.3,v 1.6 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/memmove.3,v 1.6 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/memset.3,v 1.7 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/rindex.3,v 1.6 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/strcasecmp.3,v 1.9 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/strcat.3,v 1.9 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/strchr.3,v 1.8 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/strcmp.3,v 1.10 2001/10/11 17:02:44 mike Exp $
.\" $FreeBSD: src/lib/libc/string/strcoll.3,v 1.11 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/strcpy.3,v 1.11 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/strcspn.3,v 1.7 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/strdup.3,v 1.10 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/strerror.3,v 1.12 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/string.3,v 1.11 2001/10/01 16:09:00 ru Exp $
static char *rcsid = "$OpenBSD: strlcat.c,v 1.2 1999/06/17 16:28:58 millert Exp $";
  "$FreeBSD: src/lib/libc/string/strlcat.c,v 1.2.4.2 2001/07/09 23:30:06 obrien Exp $";
.\" $OpenBSD: strlcpy.3,v 1.5 1999/06/06 15:17:32 aaron Exp $
.\" $FreeBSD: src/lib/libc/string/strlcpy.3,v 1.11 2001/10/01 16:09:00 ru Exp $
/*	$OpenBSD: strlcpy.c,v 1.4 1999/05/01 18:56:41 millert Exp $	*/
static char *rcsid = "$OpenBSD: strlcpy.c,v 1.4 1999/05/01 18:56:41 millert Exp $";
  "$FreeBSD: src/lib/libc/string/strlcpy.c,v 1.2.4.1 2001/07/09 23:30:06 obrien Exp $";
.\" $FreeBSD: src/lib/libc/string/strlen.3,v 1.6 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/strmode.3,v 1.8 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/strpbrk.3,v 1.7 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/strrchr.3,v 1.9 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/strsep.3,v 1.11 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/strspn.3,v 1.8 2001/10/01 16:09:00 ru Exp $
.\" Copyright (c) 2001 Mike Barcroft <mike@FreeBSD.org>
.\" $FreeBSD: src/lib/libc/string/strstr.3,v 1.11 2001/10/11 15:49:06 mike Exp $
.\" $FreeBSD: src/lib/libc/string/strtok.3,v 1.22 2001/10/01 16:09:00 ru Exp $
  "$FreeBSD: src/lib/libc/string/strtok.c,v 1.2.6.1 2001/07/09 23:30:07 obrien Exp $";
.\" $FreeBSD: src/lib/libc/string/strxfrm.3,v 1.14 2001/10/01 16:09:00 ru Exp $
.\" $FreeBSD: src/lib/libc/string/swab.3,v 1.6 2001/10/01 16:09:00 ru Exp $
.\"	$NetBSD: wmemchr.3,v 1.4 2001/01/02 11:26:23 itojun Exp $
.\" $FreeBSD: src/lib/libc/string/wmemchr.3,v 1.5 2001/10/03 05:19:47 bde Exp $
.\" $FreeBSD: src/lib/libc/sys/getdtablesize.2,v 1.4.2.3 2001/12/14 18:34:00 ru Exp $
# $FreeBSD: src/lsys/Makefile.inc,v 1.91 2001/09/21 21:35:22 rwatson Exp $
.\" $FreeBSD: src/lib/libc/sys/msync.2,v 1.17 2000/04/21 09:41:53 phantom Exp $
.\" $FreeBSD: src/lib/libc/sys/nanosleep.2,v 1.8.2.4 2001/12/14 18:34:01 ru Exp $
.\"	$OpenBSD: nanosleep.2,v 1.1 1997/04/20 20:56:20 tholo Exp $
.\"	$NetBSD: nanosleep.2,v 1.1 1997/04/17 18:12:02 jtc Exp $
.\" Copyright (C) 2000 Jason Evans <jasone@FreeBSD.org>.
.\" $FreeBSD: src/lib/libc_r/man/pthread_kill.3,v 1.8 2001/10/01 16:09:09 ru Exp $
.\" Copyright (C) 2000 Jason Evans <jasone@FreeBSD.org>.
.\" $FreeBSD: src/lib/libc_r/man/pthread_sigmask.3,v 1.9 2001/10/01 16:09:09 ru Exp $
.\" $FreeBSD: src/lib/libc/sys/setregid.2,v 1.6.2.4 2001/12/14 18:34:01 ru Exp $
.\" $FreeBSD: src/lib/libc/sys/setreuid.2,v 1.6.2.6 2001/12/14 18:34:01 ru Exp $
.\" Copyright (C) 2000 Jason Evans <jasone@FreeBSD.org>.
.\" $FreeBSD: src/lib/libc_r/man/sigwait.3,v 1.7 2001/10/01 16:09:09 ru Exp $
#ifdef __STRICT_BSD__
#endif /* __STRICT_BSD__ */
#ifdef __STRICT_BSD__
#endif /* __STRICT_BSD__ */
# $FreeBSD: src/lib/libc/xdr/Makefile.inc,v 1.12 2001/03/27 17:26:57 ru Exp $
# $FreeBSD: src/lib/libc/yp/Makefile.inc,v 1.8 1999/08/28 00:02:58 peter Exp $
```

## Update Capsule Contents

### `UniversalMac_11.1_20C69_Restore.ipsw`

<details>
  <summary>This Capsule contains the following files, for both ARM, and x86-based machines...</summary>

```
    tyson@LAPTOP-DLKF0EOO:~$ zipinfo UniversalMac_11.1_20C69_Restore.ipsw
    Archive:  UniversalMac_11.1_20C69_Restore.ipsw
    Zip file size: 13900445626 bytes, number of entries: 578
    -rw    -r--r--  4.5 unx 908228542 bx defN 07-Jan-09 09:41 022-10310-098.dmg
    -rw    -r--r--  4.5 unx 12366585790 bx stor 07-Jan-09 09:41 038-80163-084.dmg
    -rw    -r--r--  4.5 unx 144019995 bx defN 07-Jan-09 09:41 038-80214-099.dmg
    -rw    -r--r--  4.5 unx 143439387 bx defN 07-Jan-09 09:41 038-80233-099.dmg
    -rw    -r--r--  4.5 unx 158959643 bx defN 07-Jan-09 09:41 038-80248-099.dmg
    -rw    -r--r--  4.5 unx  2871122 bx stor 07-Jan-09 09:41 AppleDiagnostics.dmg
    -rw    -r--r--  4.5 unx       32 bx defN 07-Jan-09 09:41 BridgeVersion.bin
    -rw    -r--r--  4.5 unx      523 bx defN 07-Jan-09 09:41 BridgeVersion.plist
        -r--r--r--  4.5 unx  1680163 bx defN 07-Jan-09 09:41 BuildManifest.plist
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/AMDFirmware/
    -rw    -r--r--  4.5 unx   161648 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/GpuUtil.efi
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/
    -rwxr-xr-x  4.5 unx   262144 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D05001A1XG.011
    -rwxr-xr-x  4.5 unx   262144 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D05001A1XL.018
    -rwxr-xr-x  4.5 unx   262144 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D05001A1XT.018
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D182A2XG.012
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D182A2XT.012
    -rwxr-xr-x  4.5 unx   262144 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D20601A0XT.019
    -rwxr-xr-x  4.5 unx   262144 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D20601MA0L.016
    -rwxr-xr-x  4.5 unx   262144 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D20601MA0T.016
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D3000A0U.014
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D32206U1.019
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D32207P1.019
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D322A1XL.011
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D322A1XT.011
    -rwxr-xr-x  4.5 unx   262144 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/EllForrahueEG2_014_183_M171.sb
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/NV10AdderA2EG2_019_200_M213.sb
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/NV14PythonEG2_010_200_M213.sb
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/V20AraguaiaA1XTEG2_045_186_M444.sb
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/V20DonguilA1XTEG2_045_186_M444.sb
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/AppleSDFirmware/
    -rwxr-xr-x  4.5 unx   114688 bx defN 07-Jan-09 09:41 EFI/AppleSDFirmware/7A09.ROM
    -rw    -r--r--  4.5 unx   151680 bx defN 07-Jan-09 09:41 EFI/AppleSDFirmware/SDFWUpdater.efi
    -rw    -r--r--  4.5 unx     1264 bx defN 07-Jan-09 09:41 EFI/AppleSDFirmware/UniversalSDFWUpdater.plist
    -rwxr-xr-x  4.5 unx     4042 bx defN 07-Jan-09 09:41 EFI/AppleSDFirmware/config.ini
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/AppleSSDFirmware/
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/AppleSSDFirmware/Mac-4B682C642B45593E_APPLE_SSD_SM0032L/
    -rwxr-xr-x  4.5 unx  1048576 bx defN 07-Jan-09 09:41 EFI/AppleSSDFirmware/Mac-4B682C642B45593E_APPLE_SSD_SM0032L/DXZ87A0Q.BIN
    -rw    -r--r--  4.5 unx       13 bx defN 07-Jan-09 09:41 EFI/AppleSSDFirmware/Mac-4B682C642B45593E_APPLE_SSD_SM0032L/Payloads.txt
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/AppleSSDFirmware/Mac-77F17D7DA9285301_APPLE_SSD_SM0032L/
    -rw    -r--r--  4.5 unx  1048576 bx defN 07-Jan-09 09:41 EFI/AppleSSDFirmware/Mac-77F17D7DA9285301_APPLE_SSD_SM0032L/DXZ67A0Q.BIN
    -rw    -r--r--  4.5 unx       13 bx defN 07-Jan-09 09:41 EFI/AppleSSDFirmware/Mac-77F17D7DA9285301_APPLE_SSD_SM0032L/Payloads.txt
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/AppleSSDFirmware/Mac-BE088AF8C5EB4FA2_APPLE_SSD_SM0032L/
    -rw    -r--r--  4.5 unx  1048576 bx defN 07-Jan-09 09:41 EFI/AppleSSDFirmware/Mac-BE088AF8C5EB4FA2_APPLE_SSD_SM0032L/DXZ77A0Q.BIN
    -rw    -r--r--  4.5 unx       13 bx defN 07-Jan-09 09:41 EFI/AppleSSDFirmware/Mac-BE088AF8C5EB4FA2_APPLE_SSD_SM0032L/Payloads.txt
    -rw    -r--r--  4.5 unx   137664 bx defN 07-Jan-09 09:41 EFI/AppleSSDFirmware/NVMeFlasher.efi
    -rw    -r--r--  4.5 unx     1291 bx defN 07-Jan-09 09:41 EFI/AppleSSDFirmware/UniversalSSDUpdater.plist
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/DP2HDMIUpdater/
    -rw    -r--r--  4.5 unx     1114 bx defN 07-Jan-09 09:41 EFI/DP2HDMIUpdater/Config.plist
    -rw    -r--r--  4.5 unx   134304 bx defN 07-Jan-09 09:41 EFI/DP2HDMIUpdater/DpUtil.efi
    -rw    -r--r--  4.5 unx   524402 bx defN 07-Jan-09 09:41 EFI/DP2HDMIUpdater/MCDP29xxApp_V2.025.bin
    -rwxr-xr-x  4.5 unx    18490 bx defN 07-Jan-09 09:41 EFI/DP2HDMIUpdater/MCDP29xxIsp_V1.10.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/EFIPayloads/
    -rw    -r--r--  4.5 unx  8520304 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/IM144.scap
    -rw    -r--r--  4.5 unx  8520304 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/IM151.scap
    -rw    -r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/IM161.fd
    -rw    -r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/IM162.fd
    -rw    -r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/IM171.fd
    -rw    -r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/IM181.fd
    -rw    -r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/IM183.fd
    -rw    -r--r--  4.5 unx 16777216 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/IM191.fd
    -rw    -r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MB101.fd
    -rw    -r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MB81.fd
    -rw    -r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MB91.fd
    -rw    -r--r--  4.5 unx  8520304 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBA61.scap
    -rw    -r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBA71.fd
    -rw    -r--r--  4.5 unx  8520304 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP111.scap
    -rw    -r--r--  4.5 unx  8520304 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP112.scap
    -rw    -r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP114.fd
    -rw    -r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP121.fd
    -rw    -r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP131.fd
    -rw    -r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP132.fd
    -rw    -r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP133.fd
    -rw    -r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP141.fd
    -rw    -r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP142.fd
    -rw    -r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP143.fd
    -rw    -r--r--  4.5 unx  8520304 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MM71.scap
    -rw    -r--r--  4.5 unx  8520304 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MP61.scap
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/MultiUpdater/
    -rw    -r--r--  4.5 unx   102968 bx defN 07-Jan-09 09:41 EFI/MultiUpdater/MultiUpdater.efi
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/PSFFirmware/
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCJSONs/
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-031B6874CF7F642A.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-189A3D4F975D5FFC.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-27ADBB7B4CEE8E61.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-2BD1B31983FE1663.json
    -r--r--r--  4.5 unx       63 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-35C1E88140C3E6CF.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-35C5E08120C7EEAF.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-3CBD00234E554E41.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-42FD25EABCABB274.json
    -r--r--r--  4.5 unx       63 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-473D31EABEB93F9B.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-4B682C642B45593E.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-551B86E5744E2388.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-63001698E7A34814.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-65CE76090165799A.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-66E35819EE2D0D05.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-77EB7D7DAF985301.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-77F17D7DA9285301.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-7DF21CB3ED6977E5.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-81E3E92DD6088272.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-937CB26E2E02BB01.json
    -r--r--r--  4.5 unx       63 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-9AE82516C7C6B903.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-9F18E312C5C2BF0B.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-A369DDC4E67F1C45.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-A5C67F76ED83108C.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-B4831CEBD52A0C4C.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-B809C3757DA9BB8D.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-BE088AF8C5EB4FA2.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-BE0E8AC46FE800CC.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-CAD6701F7CEA0921.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-DB15BD556843C820.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-E43C1C25D4880AD6.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-EE2EBD4B90B839A8.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-F60DEB81FF30ACF6.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-FA842E06C61E91C5.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-FFE5EF870D7BA81A.json
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-031B6874CF7F642A/
    -r--r--r--  4.5 unx    38424 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-031B6874CF7F642A/Mac-031B6874CF7F642A.epm
    -r--r--r--  4.5 unx   330538 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-031B6874CF7F642A/Mac-031B6874CF7F642A.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-031B6874CF7F642A/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-031B6874CF7F642A/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-189A3D4F975D5FFC/
    -r--r--r--  4.5 unx    38424 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-189A3D4F975D5FFC/Mac-189A3D4F975D5FFC.epm
    -r--r--r--  4.5 unx   373027 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-189A3D4F975D5FFC/Mac-189A3D4F975D5FFC.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-189A3D4F975D5FFC/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-189A3D4F975D5FFC/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-27ADBB7B4CEE8E61/
    -r--r--r--  4.5 unx    43227 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-27ADBB7B4CEE8E61/Mac-27ADBB7B4CEE8E61.epm
    -r--r--r--  4.5 unx   354142 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-27ADBB7B4CEE8E61/Mac-27ADBB7B4CEE8E61.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-27ADBB7B4CEE8E61/flasher_base.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-27ADBB7B4CEE8E61/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-2BD1B31983FE1663/
    -r--r--r--  4.5 unx    33621 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-2BD1B31983FE1663/Mac-2BD1B31983FE1663.epm
    -r--r--r--  4.5 unx   377748 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-2BD1B31983FE1663/Mac-2BD1B31983FE1663.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-2BD1B31983FE1663/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-2BD1B31983FE1663/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C1E88140C3E6CF/
    -r--r--r--  4.5 unx    33621 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C1E88140C3E6CF/Mac-35C1E88140C3E6CF.epm
    -r--r--r--  4.5 unx   368307 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C1E88140C3E6CF/Mac-35C1E88140C3E6CF.smc
    -r--r--r--  4.5 unx    37837 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C1E88140C3E6CF/flasher_base.smc
    -r--r--r--  4.5 unx    37837 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C1E88140C3E6CF/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C5E08120C7EEAF/
    -r--r--r--  4.5 unx    38424 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C5E08120C7EEAF/Mac-35C5E08120C7EEAF.epm
    -r--r--r--  4.5 unx   344701 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C5E08120C7EEAF/Mac-35C5E08120C7EEAF.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C5E08120C7EEAF/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C5E08120C7EEAF/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-3CBD00234E554E41/
    -r--r--r--  4.5 unx    38424 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-3CBD00234E554E41/Mac-3CBD00234E554E41.epm
    -r--r--r--  4.5 unx   363585 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-3CBD00234E554E41/Mac-3CBD00234E554E41.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-3CBD00234E554E41/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-3CBD00234E554E41/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-42FD25EABCABB274/
    -r--r--r--  4.5 unx    33621 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-42FD25EABCABB274/Mac-42FD25EABCABB274.epm
    -r--r--r--  4.5 unx   363585 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-42FD25EABCABB274/Mac-42FD25EABCABB274.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-42FD25EABCABB274/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-42FD25EABCABB274/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-473D31EABEB93F9B/
    -r--r--r--  4.5 unx    47700 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-473D31EABEB93F9B/Mac-473D31EABEB93F9B.epm
    -r--r--r--  4.5 unx   465552 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-473D31EABEB93F9B/Mac-473D31EABEB93F9B.smc
    -r--r--r--  4.5 unx   109677 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-473D31EABEB93F9B/flasher_base.smc
    -r--r--r--  4.5 unx    52737 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-473D31EABEB93F9B/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-4B682C642B45593E/
    -r--r--r--  4.5 unx    31800 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-4B682C642B45593E/Mac-4B682C642B45593E.epm
    -r--r--r--  4.5 unx   399121 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-4B682C642B45593E/Mac-4B682C642B45593E.smc
    -r--r--r--  4.5 unx    95441 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-4B682C642B45593E/flasher_base.smc
    -r--r--r--  4.5 unx    38501 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-4B682C642B45593E/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-551B86E5744E2388/
    -r--r--r--  4.5 unx    47700 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-551B86E5744E2388/Mac-551B86E5744E2388.epm
    -r--r--r--  4.5 unx   460805 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-551B86E5744E2388/Mac-551B86E5744E2388.smc
    -r--r--r--  4.5 unx   109675 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-551B86E5744E2388/flasher_base.smc
    -r--r--r--  4.5 unx    52735 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-551B86E5744E2388/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-63001698E7A34814/
    -r--r--r--  4.5 unx    26500 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-63001698E7A34814/Mac-63001698E7A34814.epm
    -r--r--r--  4.5 unx   422845 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-63001698E7A34814/Mac-63001698E7A34814.smc
    -r--r--r--  4.5 unx    95440 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-63001698E7A34814/flasher_base.smc
    -r--r--r--  4.5 unx    38500 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-63001698E7A34814/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-65CE76090165799A/
    -r--r--r--  4.5 unx    37100 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-65CE76090165799A/Mac-65CE76090165799A.epm
    -r--r--r--  4.5 unx   394376 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-65CE76090165799A/Mac-65CE76090165799A.smc
    -r--r--r--  4.5 unx    95441 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-65CE76090165799A/flasher_base.smc
    -r--r--r--  4.5 unx    38501 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-65CE76090165799A/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-66E35819EE2D0D05/
    -r--r--r--  4.5 unx    42400 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-66E35819EE2D0D05/Mac-66E35819EE2D0D05.epm
    -r--r--r--  4.5 unx   456061 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-66E35819EE2D0D05/Mac-66E35819EE2D0D05.smc
    -r--r--r--  4.5 unx   109676 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-66E35819EE2D0D05/flasher_base.smc
    -r--r--r--  4.5 unx    52736 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-66E35819EE2D0D05/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77EB7D7DAF985301/
    -r--r--r--  4.5 unx    28818 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77EB7D7DAF985301/Mac-77EB7D7DAF985301.epm
    -r--r--r--  4.5 unx   344700 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77EB7D7DAF985301/Mac-77EB7D7DAF985301.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77EB7D7DAF985301/flasher_base.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77EB7D7DAF985301/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77F17D7DA9285301/
    -r--r--r--  4.5 unx    31800 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77F17D7DA9285301/Mac-77F17D7DA9285301.epm
    -r--r--r--  4.5 unx   418100 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77F17D7DA9285301/Mac-77F17D7DA9285301.smc
    -r--r--r--  4.5 unx    95440 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77F17D7DA9285301/flasher_base.smc
    -r--r--r--  4.5 unx    38500 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77F17D7DA9285301/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-7DF21CB3ED6977E5/
    -r--r--r--  4.5 unx    33621 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-7DF21CB3ED6977E5/Mac-7DF21CB3ED6977E5.epm
    -r--r--r--  4.5 unx   368306 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-7DF21CB3ED6977E5/Mac-7DF21CB3ED6977E5.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-7DF21CB3ED6977E5/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-7DF21CB3ED6977E5/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-81E3E92DD6088272/
    -r--r--r--  4.5 unx    28818 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-81E3E92DD6088272/Mac-81E3E92DD6088272.epm
    -r--r--r--  4.5 unx   339980 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-81E3E92DD6088272/Mac-81E3E92DD6088272.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-81E3E92DD6088272/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-81E3E92DD6088272/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-937CB26E2E02BB01/
    -r--r--r--  4.5 unx    33621 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-937CB26E2E02BB01/Mac-937CB26E2E02BB01.epm
    -r--r--r--  4.5 unx   387189 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-937CB26E2E02BB01/Mac-937CB26E2E02BB01.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-937CB26E2E02BB01/flasher_base.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-937CB26E2E02BB01/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9AE82516C7C6B903/
    -r--r--r--  4.5 unx    42400 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9AE82516C7C6B903/Mac-9AE82516C7C6B903.epm
    -r--r--r--  4.5 unx   441827 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9AE82516C7C6B903/Mac-9AE82516C7C6B903.smc
    -r--r--r--  4.5 unx   109677 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9AE82516C7C6B903/flasher_base.smc
    -r--r--r--  4.5 unx    52737 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9AE82516C7C6B903/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9F18E312C5C2BF0B/
    -r--r--r--  4.5 unx    33621 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9F18E312C5C2BF0B/Mac-9F18E312C5C2BF0B.epm
    -r--r--r--  4.5 unx   387189 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9F18E312C5C2BF0B/Mac-9F18E312C5C2BF0B.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9F18E312C5C2BF0B/flasher_base.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9F18E312C5C2BF0B/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A369DDC4E67F1C45/
    -r--r--r--  4.5 unx    31800 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A369DDC4E67F1C45/Mac-A369DDC4E67F1C45.epm
    -r--r--r--  4.5 unx   361161 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A369DDC4E67F1C45/Mac-A369DDC4E67F1C45.smc
    -r--r--r--  4.5 unx    95441 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A369DDC4E67F1C45/flasher_base.smc
    -r--r--r--  4.5 unx    38501 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A369DDC4E67F1C45/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A5C67F76ED83108C/
    -r--r--r--  4.5 unx    47700 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A5C67F76ED83108C/Mac-A5C67F76ED83108C.epm
    -r--r--r--  4.5 unx   460806 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A5C67F76ED83108C/Mac-A5C67F76ED83108C.smc
    -r--r--r--  4.5 unx   109676 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A5C67F76ED83108C/flasher_base.smc
    -r--r--r--  4.5 unx    52736 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A5C67F76ED83108C/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B4831CEBD52A0C4C/
    -r--r--r--  4.5 unx    47700 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B4831CEBD52A0C4C/Mac-B4831CEBD52A0C4C.epm
    -r--r--r--  4.5 unx   465551 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B4831CEBD52A0C4C/Mac-B4831CEBD52A0C4C.smc
    -r--r--r--  4.5 unx   109676 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B4831CEBD52A0C4C/flasher_base.smc
    -r--r--r--  4.5 unx    52736 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B4831CEBD52A0C4C/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B809C3757DA9BB8D/
    -r--r--r--  4.5 unx    37100 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B809C3757DA9BB8D/Mac-B809C3757DA9BB8D.epm
    -r--r--r--  4.5 unx   394375 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B809C3757DA9BB8D/Mac-B809C3757DA9BB8D.smc
    -r--r--r--  4.5 unx    95440 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B809C3757DA9BB8D/flasher_base.smc
    -r--r--r--  4.5 unx    38500 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B809C3757DA9BB8D/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE088AF8C5EB4FA2/
    -r--r--r--  4.5 unx    31800 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE088AF8C5EB4FA2/Mac-BE088AF8C5EB4FA2.epm
    -r--r--r--  4.5 unx   418100 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE088AF8C5EB4FA2/Mac-BE088AF8C5EB4FA2.smc
    -r--r--r--  4.5 unx    95440 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE088AF8C5EB4FA2/flasher_base.smc
    -r--r--r--  4.5 unx    38500 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE088AF8C5EB4FA2/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE0E8AC46FE800CC/
    -r--r--r--  4.5 unx    52833 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE0E8AC46FE800CC/Mac-BE0E8AC46FE800CC.epm
    -r--r--r--  4.5 unx   387190 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE0E8AC46FE800CC/Mac-BE0E8AC46FE800CC.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE0E8AC46FE800CC/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE0E8AC46FE800CC/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-CAD6701F7CEA0921/
    -r--r--r--  4.5 unx    42400 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-CAD6701F7CEA0921/Mac-CAD6701F7CEA0921.epm
    -r--r--r--  4.5 unx   456060 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-CAD6701F7CEA0921/Mac-CAD6701F7CEA0921.smc
    -r--r--r--  4.5 unx   109675 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-CAD6701F7CEA0921/flasher_base.smc
    -r--r--r--  4.5 unx    52735 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-CAD6701F7CEA0921/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-DB15BD556843C820/
    -r--r--r--  4.5 unx    37100 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-DB15BD556843C820/Mac-DB15BD556843C820.epm
    -r--r--r--  4.5 unx   394376 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-DB15BD556843C820/Mac-DB15BD556843C820.smc
    -r--r--r--  4.5 unx    95441 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-DB15BD556843C820/flasher_base.smc
    -r--r--r--  4.5 unx    38501 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-DB15BD556843C820/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-E43C1C25D4880AD6/
    -r--r--r--  4.5 unx    38424 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-E43C1C25D4880AD6/Mac-E43C1C25D4880AD6.epm
    -r--r--r--  4.5 unx   410794 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-E43C1C25D4880AD6/Mac-E43C1C25D4880AD6.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-E43C1C25D4880AD6/flasher_base.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-E43C1C25D4880AD6/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-EE2EBD4B90B839A8/
    -r--r--r--  4.5 unx    31800 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-EE2EBD4B90B839A8/Mac-EE2EBD4B90B839A8.epm
    -r--r--r--  4.5 unx   441826 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-EE2EBD4B90B839A8/Mac-EE2EBD4B90B839A8.smc
    -r--r--r--  4.5 unx   109676 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-EE2EBD4B90B839A8/flasher_base.smc
    -r--r--r--  4.5 unx    52736 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-EE2EBD4B90B839A8/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-F60DEB81FF30ACF6/
    -r--r--r--  4.5 unx    57636 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-F60DEB81FF30ACF6/Mac-F60DEB81FF30ACF6.epm
    -r--r--r--  4.5 unx   396632 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-F60DEB81FF30ACF6/Mac-F60DEB81FF30ACF6.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-F60DEB81FF30ACF6/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-F60DEB81FF30ACF6/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FA842E06C61E91C5/
    -r--r--r--  4.5 unx    33621 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FA842E06C61E91C5/Mac-FA842E06C61E91C5.epm
    -r--r--r--  4.5 unx   363585 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FA842E06C61E91C5/Mac-FA842E06C61E91C5.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FA842E06C61E91C5/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FA842E06C61E91C5/flasher_update.smc
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FFE5EF870D7BA81A/
    -r--r--r--  4.5 unx    31800 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FFE5EF870D7BA81A/Mac-FFE5EF870D7BA81A.epm
    -r--r--r--  4.5 unx   365906 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FFE5EF870D7BA81A/Mac-FFE5EF870D7BA81A.smc
    -r--r--r--  4.5 unx    95441 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FFE5EF870D7BA81A/flasher_base.smc
    -r--r--r--  4.5 unx    38501 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FFE5EF870D7BA81A/flasher_update.smc
    -rw    -r--r--  4.5 unx   189120 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/SmcFlasher.efi
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/
    -rw    -r--r--  4.5 unx    89144 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/HPMUtil.efi
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-1E7E29AD0135F9BC/
    -rw    -r--r--  4.5 unx     1977 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-1E7E29AD0135F9BC/Config.plist
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-1E7E29AD0135F9BC/Mac-1E7E29AD0135F9BC-C0_16.0.0-C1_47.4-R0.bin
    -rw    -r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-1E7E29AD0135F9BC/Mac-1E7E29AD0135F9BC-C0_16.0.0-C1_47.4-R1.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-226CB3C6A851A671/
    -rw    -r--r--  4.5 unx     1104 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-226CB3C6A851A671/Config.plist
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-226CB3C6A851A671/Mac-226CB3C6A851A671-C0_16.0.0-C1_47.4-R0.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/
    -rw    -r--r--  4.5 unx    10494 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Config.plist
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Mac-0x0010-B2_2.77.0.17-C1_63.1.bin
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Mac-0x0011-B2_2.77.0.17-C1_63.1.bin
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Mac-0x0012-B2_2.77.0.17-C1_63.1.bin
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Mac-0x0015-B2_2.77.0.17-C1_63.1.bin
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Mac-0x0016-B2_2.77.0.17-C1_63.1.bin
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Mac-0x0017-B2_2.77.0.17-C1_63.1.bin
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Mac-0x0018-B2_2.77.0.17-C1_63.1.bin
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Mac-0x0019-B2_2.77.0.18-C1_63.1.bin
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Mac-0x001A-B2_2.77.0.18-C1_63.1.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-473D31EABEB93F9B/
    -rw    -r--r--  4.5 unx     1204 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-473D31EABEB93F9B/Config.plist
    -rw    -r--r--  4.5 unx   507904 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-473D31EABEB93F9B/Mac-473D31EABEB93F9B-B0_13.38.0-C0_41.2-R0.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-4B682C642B45593E/
    -rw    -r--r--  4.5 unx     1104 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-4B682C642B45593E/Config.plist
    -rw    -r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-4B682C642B45593E/Mac-4B682C642B45593E-C0_5.90.0-C0_41.4-R0.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-53FDB3D8DB8CA971/
    -rw    -r--r--  4.5 unx     1103 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-53FDB3D8DB8CA971/Config.plist
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-53FDB3D8DB8CA971/Mac-53FDB3D8DB8CA971-B2_2.77.0.12-C1_63.1.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-551B86E5744E2388/
    -rw    -r--r--  4.5 unx     1977 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-551B86E5744E2388/Config.plist
    -rw    -r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-551B86E5744E2388/Mac-551B86E5744E2388-C0_5.90.0-C0_41.4-R0.bin
    -rw    -r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-551B86E5744E2388/Mac-551B86E5744E2388-C0_5.90.0-C0_41.4-R1.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-63001698E7A34814/
    -rw    -r--r--  4.5 unx     1104 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-63001698E7A34814/Config.plist
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-63001698E7A34814/Mac-63001698E7A34814-C0_16.0.0-C1_47.4-R0.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-66E35819EE2D0D05/
    -rw    -r--r--  4.5 unx     2177 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-66E35819EE2D0D05/Config.plist
    -rw    -r--r--  4.5 unx   507904 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-66E35819EE2D0D05/Mac-66E35819EE2D0D05-B0_13.38.0-C0_41.2-R0.bin
    -rw    -r--r--  4.5 unx   507904 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-66E35819EE2D0D05/Mac-66E35819EE2D0D05-B0_13.38.0-C0_41.2-R1.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-77F17D7DA9285301/
    -rw    -r--r--  4.5 unx     1104 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-77F17D7DA9285301/Config.plist
    -rw    -r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-77F17D7DA9285301/Mac-77F17D7DA9285301-C0_5.90.0-C0_41.4-R0.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-7BA5B2D9E42DDD94/
    -rw    -r--r--  4.5 unx     1977 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-7BA5B2D9E42DDD94/Config.plist
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-7BA5B2D9E42DDD94/Mac-7BA5B2D9E42DDD94-C0_16.0.0-C0_41.4-R0.bin
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-7BA5B2D9E42DDD94/Mac-7BA5B2D9E42DDD94-C0_16.0.0-C0_41.4-R1.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-7BA5B2DFE22DDD8C/
    -rw    -r--r--  4.5 unx     1977 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-7BA5B2DFE22DDD8C/Config.plist
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-7BA5B2DFE22DDD8C/Mac-7BA5B2DFE22DDD8C-C0_16.0.0-C1_47.4-R0.bin
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-7BA5B2DFE22DDD8C/Mac-7BA5B2DFE22DDD8C-C0_16.0.0-C1_47.4-R1.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-827FAC58A8FDFA22/
    -rw    -r--r--  4.5 unx     1104 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-827FAC58A8FDFA22/Config.plist
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-827FAC58A8FDFA22/Mac-827FAC58A8FDFA22-C0_16.0.0-C1_47.4-R0.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-827FB448E656EC26/
    -rw    -r--r--  4.5 unx     1977 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-827FB448E656EC26/Config.plist
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-827FB448E656EC26/Mac-827FB448E656EC26-C0_16.0.0-C1_47.4-R0.bin
    -rw    -r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-827FB448E656EC26/Mac-827FB448E656EC26-C0_16.0.0-C1_47.4-R1.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-937A206F2EE63C01/
    -rw    -r--r--  4.5 unx     1977 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-937A206F2EE63C01/Config.plist
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-937A206F2EE63C01/Mac-937A206F2EE63C01-C0_16.0.0-C1_47.4-R0.bin
    -rw    -r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-937A206F2EE63C01/Mac-937A206F2EE63C01-C0_16.0.0-C1_47.4-R1.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-9AE82516C7C6B903/
    -rw    -r--r--  4.5 unx      598 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-9AE82516C7C6B903/Config.plist
    -rw    -r--r--  4.5 unx   509436 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-9AE82516C7C6B903/Mac-9AE82516C7C6B903-13.38.0.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-A5C67F76ED83108C/
    -rw    -r--r--  4.5 unx     2177 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-A5C67F76ED83108C/Config.plist
    -rw    -r--r--  4.5 unx   507904 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-A5C67F76ED83108C/Mac-A5C67F76ED83108C-B0_13.38.0-C0_41.2-R0.bin
    -rw    -r--r--  4.5 unx   507904 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-A5C67F76ED83108C/Mac-A5C67F76ED83108C-B0_13.38.0-C0_41.2-R1.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-A61BADE1FDAD7B05/
    -rw    -r--r--  4.5 unx     1981 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-A61BADE1FDAD7B05/Config.plist
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-A61BADE1FDAD7B05/Mac-A61BADE1FDAD7B05-B2_2.77.0.15-C1_63.1-R0.bin
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-A61BADE1FDAD7B05/Mac-A61BADE1FDAD7B05-B2_2.77.0.15-C1_63.1-R1.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-AA95B1DDAB278B95/
    -rw    -r--r--  4.5 unx     1104 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-AA95B1DDAB278B95/Config.plist
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-AA95B1DDAB278B95/Mac-AA95B1DDAB278B95-C0_16.0.0-C1_47.4-R0.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-AF89B6D9451A490B/
    -rw    -r--r--  4.5 unx     1102 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-AF89B6D9451A490B/Config.plist
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-AF89B6D9451A490B/Mac-AF89B6D9451A490B-B2_2.77.0.3-C1_63.1.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-B4831CEBD52A0C4C/
    -rw    -r--r--  4.5 unx     1104 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-B4831CEBD52A0C4C/Config.plist
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-B4831CEBD52A0C4C/Mac-B4831CEBD52A0C4C-C0_5.90.0-C0_41.4-R0.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-BE088AF8C5EB4FA2/
    -rw    -r--r--  4.5 unx     1104 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-BE088AF8C5EB4FA2/Config.plist
    -rw    -r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-BE088AF8C5EB4FA2/Mac-BE088AF8C5EB4FA2-C0_5.90.0-C0_41.4-R0.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-BE0E8AC46FE800CC/
    -rw    -r--r--  4.5 unx      693 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-BE0E8AC46FE800CC/Config.plist
    -rw    -r--r--  4.5 unx   131584 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-BE0E8AC46FE800CC/Mac-BE0E8AC46FE800CC-33400.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-CAD6701F7CEA0921/
    -rw    -r--r--  4.5 unx     1977 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-CAD6701F7CEA0921/Config.plist
    -rw    -r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-CAD6701F7CEA0921/Mac-CAD6701F7CEA0921-C0_5.90.0-C0_41.4-R0.bin
    -rw    -r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-CAD6701F7CEA0921/Mac-CAD6701F7CEA0921-C0_5.90.0-C0_41.4-R1.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-CFF7D910A743CAAF/
    -rw    -r--r--  4.5 unx     1102 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-CFF7D910A743CAAF/Config.plist
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-CFF7D910A743CAAF/Mac-CFF7D910A743CAAF-B2_2.77.0.3-C1_63.1.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-E1008331FDC96864/
    -rw    -r--r--  4.5 unx     2081 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-E1008331FDC96864/Config.plist
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-E1008331FDC96864/Mac-E1008331FDC96864-B2_2.77.0.14-C1_63.1-R0.bin
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-E1008331FDC96864/Mac-E1008331FDC96864-B2_2.77.0.14-C1_63.1-R1.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-E7203C0F68AA0004/
    -rw    -r--r--  4.5 unx     1103 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-E7203C0F68AA0004/Config.plist
    -rw    -r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-E7203C0F68AA0004/Mac-E7203C0F68AA0004-B2_2.77.0.13-C1_63.1.bin
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-EE2EBD4B90B839A8/
    -rw    -r--r--  4.5 unx      702 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-EE2EBD4B90B839A8/Config.plist
    -rw    -r--r--  4.5 unx   515364 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-EE2EBD4B90B839A8/Mac-EE2EBD4B90B839A8-5.90.0.bin
    -rw    -r--r--  4.5 unx   223128 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/ThorUtil.efi
    -rw    -r--r--  4.5 unx 60295874 bx defN 07-Jan-09 09:41 EmbeddedOSFirmware.pkg
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/
    -rw    -r--r--  4.5 unx      229 bx defN 07-Jan-09 09:41 Firmware/022-10310-098.dmg.root_hash
    -rw    -r--r--  4.5 unx    22091 bx defN 07-Jan-09 09:41 Firmware/022-10310-098.dmg.trustcache
    -rw    -r--r--  4.5 unx    22091 bx defN 07-Jan-09 09:41 Firmware/022-10310-098.dmg.x86.trustcache
    -rw    -r--r--  4.5 unx 107879158 bx defN 07-Jan-09 09:41 Firmware/038-80163-084.dmg.mtree
    -rw    -r--r--  4.5 unx      229 bx defN 07-Jan-09 09:41 Firmware/038-80163-084.dmg.root_hash
    -rw    -r--r--  4.5 unx   354579 bx defN 07-Jan-09 09:41 Firmware/038-80163-084.dmg.trustcache
    -rw    -r--r--  4.5 unx 107879158 bx defN 07-Jan-09 09:41 Firmware/038-80163-084.dmg.x86.mtree
    -rw    -r--r--  4.5 unx      229 bx defN 07-Jan-09 09:41 Firmware/038-80163-084.dmg.x86.root_hash
    -rw    -r--r--  4.5 unx   354579 bx defN 07-Jan-09 09:41 Firmware/038-80163-084.dmg.x86.trustcache
    -rw    -r--r--  4.5 unx     9111 bx defN 07-Jan-09 09:41 Firmware/038-80214-099.dmg.trustcache
    -rw    -r--r--  4.5 unx     9111 bx defN 07-Jan-09 09:41 Firmware/038-80214-099.dmg.x86.trustcache
    -rw    -r--r--  4.5 unx     9089 bx defN 07-Jan-09 09:41 Firmware/038-80233-099.dmg.trustcache
    -rw    -r--r--  4.5 unx     9089 bx defN 07-Jan-09 09:41 Firmware/038-80233-099.dmg.x86.trustcache
    -rw    -r--r--  4.5 unx     9265 bx defN 07-Jan-09 09:41 Firmware/038-80248-099.dmg.trustcache
    -rw    -r--r--  4.5 unx     9265 bx defN 07-Jan-09 09:41 Firmware/038-80248-099.dmg.x86.trustcache
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/AOP/
    -rwxr-xr-x  4.5 unx  1122329 bx defN 07-Jan-09 09:41 Firmware/AOP/aopfw-mac13gaop.im4p
    -rwxr-xr-x  4.5 unx  1056793 bx defN 07-Jan-09 09:41 Firmware/AOP/aopfw-t485aop.im4p
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/DP855/
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/DP855/X1768/
    -rw    -r--r--  4.5 unx  1417226 bx defN 07-Jan-09 09:41 Firmware/DP855/X1768/X1768.bin
    -rw    -r--r--  4.5 unx      315 bx defN 07-Jan-09 09:41 Firmware/DP855/X1768/X1768.bin.plist
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/DP855/X1769/
    -rw    -r--r--  4.5 unx  2081460 bx defN 07-Jan-09 09:41 Firmware/DP855/X1769/X1769.bin
    -rw    -r--r--  4.5 unx      315 bx defN 07-Jan-09 09:41 Firmware/DP855/X1769/X1769.bin.plist
    -rw    -r--r--  4.5 unx   676381 bx defN 07-Jan-09 09:41 Firmware/J293_InputDevice.im4p
    -rw    -r--r--  4.5 unx    90893 bx defN 07-Jan-09 09:41 Firmware/J293_Multitouch.im4p
    -rw    -r--r--  4.5 unx   222982 bx defN 07-Jan-09 09:41 Firmware/J313_InputDevice.im4p
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/Manifests/
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/Manifests/restore/
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/Manifests/restore/macOS Customer/
    -rw    -r--r--  4.5 unx     5171 bx defN 07-Jan-09 09:41 Firmware/Manifests/restore/macOS Customer/apticket.j273aap.im4m
    -rw    -r--r--  4.5 unx     5171 bx defN 07-Jan-09 09:41 Firmware/Manifests/restore/macOS Customer/apticket.j273ap.im4m
    -rw    -r--r--  4.5 unx     5445 bx defN 07-Jan-09 09:41 Firmware/Manifests/restore/macOS Customer/apticket.j274ap.im4m
    -rw    -r--r--  4.5 unx     5856 bx defN 07-Jan-09 09:41 Firmware/Manifests/restore/macOS Customer/apticket.j293ap.im4m
    -rw    -r--r--  4.5 unx     5719 bx defN 07-Jan-09 09:41 Firmware/Manifests/restore/macOS Customer/apticket.j313ap.im4m
    -rw    -r--r--  4.5 unx     5308 bx defN 07-Jan-09 09:41 Firmware/Manifests/restore/macOS Customer/apticket.t485ap.im4m
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/SE/
    -rw    -r--r--  4.5 unx 12853324 bx defN 07-Jan-09 09:41 Firmware/SE/Stockholm5.RELEASE.sefw
    -rw    -r--r--  4.5 unx      205 bx defN 07-Jan-09 09:41 Firmware/SE/Stockholm5.RELEASE.sefw.plist
    -rw    -r--r--  4.5 unx  2198606 bx defN 07-Jan-09 09:41 Firmware/SE/Stockholm7.RELEASE.sefw
    -rw    -r--r--  4.5 unx      205 bx defN 07-Jan-09 09:41 Firmware/SE/Stockholm7.RELEASE.sefw.plist
    -rw    -r--r--  4.5 unx  1152853 bx defN 07-Jan-09 09:41 Firmware/SmartIOFirmware_ASCv2.im4p
    -rw    -r--r--  4.5 unx  1152909 bx defN 07-Jan-09 09:41 Firmware/SmartIOFirmware_ASCv4.im4p
    -rw    -r--r--  4.5 unx   244121 bx defN 07-Jan-09 09:41 Firmware/T485_InputDevice.im4p
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/agx/
    -rw    -r--r--  4.5 unx   840809 bx defN 07-Jan-09 09:41 Firmware/agx/armfw_g11g.im4p
    -rw    -r--r--  4.5 unx  2378329 bx defN 07-Jan-09 09:41 Firmware/agx/armfw_g13g.im4p
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/all_flash/
    -rw    -r--r--  4.5 unx    29045 bx defN 07-Jan-09 09:41 Firmware/all_flash/DeviceTree.j273aap.im4p
    -rw    -r--r--  4.5 unx    29026 bx defN 07-Jan-09 09:41 Firmware/all_flash/DeviceTree.j273ap.im4p
    -rw    -r--r--  4.5 unx    35586 bx defN 07-Jan-09 09:41 Firmware/all_flash/DeviceTree.j274ap.im4p
    -rw    -r--r--  4.5 unx    42263 bx defN 07-Jan-09 09:41 Firmware/all_flash/DeviceTree.j293ap.im4p
    -rw    -r--r--  4.5 unx    40617 bx defN 07-Jan-09 09:41 Firmware/all_flash/DeviceTree.j313ap.im4p
    -rw    -r--r--  4.5 unx    33569 bx defN 07-Jan-09 09:41 Firmware/all_flash/DeviceTree.t485ap.im4p
    -rw    -r--r--  4.5 unx  1211047 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j273.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j273.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx  1211031 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j273a.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j273a.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx   584231 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j274.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j274.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx   634263 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j293.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j293.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx   677575 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j313.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j313.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx  1240119 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.t485.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.t485.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx     2644 bx defN 07-Jan-09 09:41 Firmware/all_flash/applelogo@1x~mac-USBc.im4p
    -rw    -r--r--  4.5 unx     8473 bx defN 07-Jan-09 09:41 Firmware/all_flash/applelogo@2x~mac-USBc.im4p
    -rw    -r--r--  4.5 unx      638 bx defN 07-Jan-09 09:41 Firmware/all_flash/batterycharging0@2x~mac-USBc.im4p
    -rw    -r--r--  4.5 unx     2789 bx defN 07-Jan-09 09:41 Firmware/all_flash/batterycharging1@2x~mac-USBc.im4p
    -rw    -r--r--  4.5 unx    23655 bx defN 07-Jan-09 09:41 Firmware/all_flash/batteryfull@2x~mac.im4p
    -rw    -r--r--  4.5 unx    23159 bx defN 07-Jan-09 09:41 Firmware/all_flash/batterylow0@2x~mac.im4p
    -rw    -r--r--  4.5 unx     1660 bx defN 07-Jan-09 09:41 Firmware/all_flash/batterylow1@2x~mac.im4p
    -rw    -r--r--  4.5 unx     2596 bx defN 07-Jan-09 09:41 Firmware/all_flash/glyphplugin@2x~mac-USBc.im4p
    -rw    -r--r--  4.5 unx  1156823 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j273.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j273.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx  1156823 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j273a.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j273a.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx   446583 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j274.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j274.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx   462919 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j293.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j293.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx   450023 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j313.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j313.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx  1165511 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.t485.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.t485.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx     9781 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBootData.j274.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBootData.j274.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx     9781 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBootData.j293.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBootData.j293.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx     9781 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBootData.j313.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBootData.j313.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx    41691 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoverymode@1x~mac-USBc.im4p
    -rw    -r--r--  4.5 unx   155800 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoverymode@2x~mac-USBc.im4p
    -rw    -r--r--  4.5 unx    50859 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoveryoslogo1@1x~mac-USBc.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoveryoslogo1@1x~mac-USBc.im4p.plist
    -rw    -r--r--  4.5 unx    50859 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoveryoslogo1@2x~mac-USBc.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoveryoslogo1@2x~mac-USBc.im4p.plist
    -rw    -r--r--  4.5 unx    32843 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoveryoslogo2@1x~mac-USBc.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoveryoslogo2@1x~mac-USBc.im4p.plist
    -rw    -r--r--  4.5 unx    32843 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoveryoslogo2@2x~mac-USBc.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoveryoslogo2@2x~mac-USBc.im4p.plist
    -rw    -r--r--  4.5 unx  6947076 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j273.RELEASE.im4p
    -rw    -r--r--  4.5 unx      474 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j273.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx  6947076 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j273a.RELEASE.im4p
    -rw    -r--r--  4.5 unx      474 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j273a.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx  6097134 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j274.RELEASE.im4p
    -rw    -r--r--  4.5 unx     1236 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j274.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx  7211246 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j293.RELEASE.im4p
    -rw    -r--r--  4.5 unx     1236 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j293.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx  7211246 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j313.RELEASE.im4p
    -rw    -r--r--  4.5 unx     1236 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j313.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx  7012612 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.t485.RELEASE.im4p
    -rw    -r--r--  4.5 unx      474 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.t485.RELEASE.im4p.plist
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/ane/
    -rw    -r--r--  4.5 unx  2843729 bx defN 07-Jan-09 09:41 Firmware/ane/h11_ane_fw_pontus.im4p
    -rw    -r--r--  4.5 unx  3041353 bx defN 07-Jan-09 09:41 Firmware/ane/h13_ane_fw_styx_j5x.im4p
    -rw    -r--r--  4.5 unx   848250 bx defN 07-Jan-09 09:41 Firmware/ansf.t8103.release.im4p
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/ave/
    -rw    -r--r--  4.5 unx  1123593 bx defN 07-Jan-09 09:41 Firmware/ave/AppleAVE2FW_H11.im4p
    -rw    -r--r--  4.5 unx  1123577 bx defN 07-Jan-09 09:41 Firmware/ave/AppleAVE2FW_H13.im4p
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/dcp/
    -rwxr-xr-x  4.5 unx  7696409 bx defN 07-Jan-09 09:41 Firmware/dcp/ipad13dcp.im4p
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/dfu/
    -rw    -r--r--  4.5 unx  1156823 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j273.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j273.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx  1156823 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j273a.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j273a.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx   446583 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j274.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j274.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx   462919 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j293.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j293.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx   450023 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j313.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j313.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx  1165511 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.t485.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.t485.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx  1211047 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j273.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j273.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx  1211031 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j273a.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j273a.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx   584231 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j274.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j274.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx   634263 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j293.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j293.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx   677575 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j313.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j313.RELEASE.im4p.plist
    -rw    -r--r--  4.5 unx  1240119 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.t485.RELEASE.im4p
    -rw    -r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.t485.RELEASE.im4p.plist
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/embeddedaudioresources/
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/embeddedaudioresources/image4/
    -rw    -r--r--  4.5 unx   278561 bx defN 07-Jan-09 09:41 Firmware/embeddedaudioresources/image4/j273-boot-chime.im4p
    -rw    -r--r--  4.5 unx   278561 bx defN 07-Jan-09 09:41 Firmware/embeddedaudioresources/image4/j274-boot-chime.im4p
    -rw    -r--r--  4.5 unx   360481 bx defN 07-Jan-09 09:41 Firmware/embeddedaudioresources/image4/j293-attach-chime.im4p
    -rw    -r--r--  4.5 unx  1114145 bx defN 07-Jan-09 09:41 Firmware/embeddedaudioresources/image4/j293-boot-chime.im4p
    -rw    -r--r--  4.5 unx   180257 bx defN 07-Jan-09 09:41 Firmware/embeddedaudioresources/image4/j313-attach-chime.im4p
    -rw    -r--r--  4.5 unx   557089 bx defN 07-Jan-09 09:41 Firmware/embeddedaudioresources/image4/j313-boot-chime.im4p
    -rw    -r--r--  4.5 unx   180257 bx defN 07-Jan-09 09:41 Firmware/embeddedaudioresources/image4/t485-attach-chime.im4p
    -rw    -r--r--  4.5 unx   557089 bx defN 07-Jan-09 09:41 Firmware/embeddedaudioresources/image4/t485-boot-chime.im4p
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/isp_bni/
    -rw    -r--r--  4.5 unx 12564313 bx defN 07-Jan-09 09:41 Firmware/isp_bni/adc-pallas-j129.im4p
    -rw    -r--r--  4.5 unx 10178137 bx defN 07-Jan-09 09:41 Firmware/isp_bni/adc-petra-t485.im4p
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/pmp/
    -rw    -r--r--  4.5 unx   380953 bx defN 07-Jan-09 09:41 Firmware/pmp/t8103pmp.im4p
    -rw    -r--r--  4.5 unx   848259 bx defN 07-Jan-09 09:41 Firmware/rans.t8103.release.im4p
    -rw    -r--r--  4.5 unx   152017 bx defN 07-Jan-09 09:41 Firmware/t8103ciofw.im4p
    -rw    -r--r--  4.5 unx    10567 bx defN 07-Jan-09 09:41 Firmware/t8103tmufw.im4p
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/usr/
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/usr/standalone/
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 Firmware/usr/standalone/i386/
    -rw    -r--r--  4.5 unx   646168 bx defN 07-Jan-09 09:41 Firmware/usr/standalone/i386/apfs.efi
    -rw    -r--r--  4.5 unx     4114 bx defN 07-Jan-09 09:41 PlatformSupport.plist
    -r--r--r--  4.5 unx     3045 bx defN 07-Jan-09 09:41 Restore.plist
    -r--r--r--  4.5 unx      358 bx defN 07-Jan-09 09:41 RestoreVersion.plist
    -r--r--r--  4.5 unx      524 bx defN 07-Jan-09 09:41 SystemVersion.plist
    -rw    -r--r--  4.5 unx 20766550 bx defN 07-Jan-09 09:41 kernelcache.release.j273
    -rw    -r--r--  4.5 unx 23325299 bx defN 07-Jan-09 09:41 kernelcache.release.mac13g
    -rw    -r--r--  4.5 unx 20569079 bx defN 07-Jan-09 09:41 kernelcache.release.t485
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 usr/
    drwxr-xr-x  4.5 unx        0 bx stor 07-Jan-09 09:41 usr/standalone/
    -rw    -r--r--  4.5 unx    11254 bx defN 07-Jan-09 09:41 usr/standalone/bootcaches.plist
    578 files, 14476737865 bytes uncompressed, 13900324498 bytes compressed:  4.0%
```
</details>

### `UniversalMac_11.0.1_20B29_Restore.ipsw`

<details>
  <summary>This Capsule contains the following files, for both ARM, and x86-based machines...</summary>

```

    Archive:  UniversalMac_11.0.1_20B29_Restore.ipsw
    Zip file size: 13610186458 bytes, number of entries: 585
    -rw-r--r--  4.5 unx 901597241 bx defN 07-Jan-09 09:41 022-10604-034.dmg
    -rw-r--r--  4.5 unx 144079387 bx defN 07-Jan-09 09:41 038-90442-035.dmg
    -rw-r--r--  4.5 unx 143498779 bx defN 07-Jan-09 09:41 038-90451-034.dmg
    -rw-r--r--  4.5 unx 159009819 bx defN 07-Jan-09 09:41 038-90469-034.dmg
    -rw-r--r--  4.5 unx 12081161931 bx stor 07-Jan-09 09:41 038-90474-033.dmg
    -rw-r--r--  4.5 unx  2871114 bx stor 07-Jan-09 09:41 AppleDiagnostics.dmg
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 AppleInternal/
    -rw-r--r--  4.5 unx       32 bx defN 07-Jan-09 09:41 BridgeVersion.bin
    -rw-r--r--  4.5 unx      523 bx defN 07-Jan-09 09:41 BridgeVersion.plist
    -r--r--r--  4.5 unx  1680093 bx defN 07-Jan-09 09:41 BuildManifest.plist
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/AMDFirmware/
    -rw-r--r--  4.5 unx   159920 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/GpuUtil.efi
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/
    -rwxr-xr-x  4.5 unx   262144 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D05001A1XG.011
    -rwxr-xr-x  4.5 unx   262144 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D05001A1XL.018
    -rwxr-xr-x  4.5 unx   262144 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D05001A1XT.018
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D182A2XG.012
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D182A2XT.012
    -rwxr-xr-x  4.5 unx   262144 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D20601A0XT.019
    -rwxr-xr-x  4.5 unx   262144 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D20601MA0L.016
    -rwxr-xr-x  4.5 unx   262144 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D20601MA0T.016
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D3000A0U.014
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D32206U1.019
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D32207P1.019
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D322A1XL.011
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/D322A1XT.011
    -rwxr-xr-x  4.5 unx   262144 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/EllForrahueEG2_014_183_M171.sb
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/NV10AdderA2EG2_019_200_M213.sb
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/NV14PythonEG2_010_200_M213.sb
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/V20AraguaiaA1XTEG2_045_186_M444.sb
    -rwxr-xr-x  4.5 unx   524288 bx defN 07-Jan-09 09:41 EFI/AMDFirmware/Payloads/V20DonguilA1XTEG2_045_186_M444.sb
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/AppleSDFirmware/
    -rwxr-xr-x  4.5 unx   114688 bx defN 07-Jan-09 09:41 EFI/AppleSDFirmware/7A09.ROM
    -rw-r--r--  4.5 unx   151680 bx defN 07-Jan-09 09:41 EFI/AppleSDFirmware/SDFWUpdater.efi
    -rw-r--r--  4.5 unx     1264 bx defN 07-Jan-09 09:41 EFI/AppleSDFirmware/UniversalSDFWUpdater.plist
    -rwxr-xr-x  4.5 unx     4042 bx defN 07-Jan-09 09:41 EFI/AppleSDFirmware/config.ini
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/AppleSSDFirmware/
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/AppleSSDFirmware/Mac-4B682C642B45593E_APPLE_SSD_SM0032L/
    -rwxr-xr-x  4.5 unx  1048576 bx defN 07-Jan-09 09:41 EFI/AppleSSDFirmware/Mac-4B682C642B45593E_APPLE_SSD_SM0032L/DXZ87A0Q.BIN
    -rw-r--r--  4.5 unx       13 bx defN 07-Jan-09 09:41 EFI/AppleSSDFirmware/Mac-4B682C642B45593E_APPLE_SSD_SM0032L/Payloads.txt
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/AppleSSDFirmware/Mac-77F17D7DA9285301_APPLE_SSD_SM0032L/
    -rw-r--r--  4.5 unx  1048576 bx defN 07-Jan-09 09:41 EFI/AppleSSDFirmware/Mac-77F17D7DA9285301_APPLE_SSD_SM0032L/DXZ67A0Q.BIN
    -rw-r--r--  4.5 unx       13 bx defN 07-Jan-09 09:41 EFI/AppleSSDFirmware/Mac-77F17D7DA9285301_APPLE_SSD_SM0032L/Payloads.txt
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/AppleSSDFirmware/Mac-BE088AF8C5EB4FA2_APPLE_SSD_SM0032L/
    -rw-r--r--  4.5 unx  1048576 bx defN 07-Jan-09 09:41 EFI/AppleSSDFirmware/Mac-BE088AF8C5EB4FA2_APPLE_SSD_SM0032L/DXZ77A0Q.BIN
    -rw-r--r--  4.5 unx       13 bx defN 07-Jan-09 09:41 EFI/AppleSSDFirmware/Mac-BE088AF8C5EB4FA2_APPLE_SSD_SM0032L/Payloads.txt
    -rw-r--r--  4.5 unx   137664 bx defN 07-Jan-09 09:41 EFI/AppleSSDFirmware/NVMeFlasher.efi
    -rw-r--r--  4.5 unx     1291 bx defN 07-Jan-09 09:41 EFI/AppleSSDFirmware/UniversalSSDUpdater.plist
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/DP2HDMIUpdater/
    -rw-r--r--  4.5 unx     1114 bx defN 07-Jan-09 09:41 EFI/DP2HDMIUpdater/Config.plist
    -rw-r--r--  4.5 unx   134304 bx defN 07-Jan-09 09:41 EFI/DP2HDMIUpdater/DpUtil.efi
    -rw-r--r--  4.5 unx   524402 bx defN 07-Jan-09 09:41 EFI/DP2HDMIUpdater/MCDP29xxApp_V2.025.bin
    -rwxr-xr-x  4.5 unx    18490 bx defN 07-Jan-09 09:41 EFI/DP2HDMIUpdater/MCDP29xxIsp_V1.10.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/EFIPayloads/
    -rw-r--r--  4.5 unx  8520304 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/IM144.scap
    -rw-r--r--  4.5 unx  8520304 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/IM151.scap
    -rw-r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/IM161.fd
    -rw-r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/IM162.fd
    -rw-r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/IM171.fd
    -rw-r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/IM181.fd
    -rw-r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/IM183.fd
    -rw-r--r--  4.5 unx 16777216 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/IM191.fd
    -rw-r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MB101.fd
    -rw-r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MB81.fd
    -rw-r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MB91.fd
    -rw-r--r--  4.5 unx  8520304 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBA61.scap
    -rw-r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBA71.fd
    -rw-r--r--  4.5 unx  8520304 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP111.scap
    -rw-r--r--  4.5 unx  8520304 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP112.scap
    -rw-r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP114.fd
    -rw-r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP121.fd
    -rw-r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP131.fd
    -rw-r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP132.fd
    -rw-r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP133.fd
    -rw-r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP141.fd
    -rw-r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP142.fd
    -rw-r--r--  4.5 unx  8388608 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MBP143.fd
    -rw-r--r--  4.5 unx  8520304 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MM71.scap
    -rw-r--r--  4.5 unx  8520304 bx defN 07-Jan-09 09:41 EFI/EFIPayloads/MP61.scap
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/MultiUpdater/
    -rw-r--r--  4.5 unx   102968 bx defN 07-Jan-09 09:41 EFI/MultiUpdater/MultiUpdater.efi
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/Payloads/
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/Payloads/External/
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/Payloads/External/System/
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/Payloads/External/System/Library/
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/Payloads/External/System/Library/CoreServices/
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCJSONs/
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-031B6874CF7F642A.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-189A3D4F975D5FFC.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-27ADBB7B4CEE8E61.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-2BD1B31983FE1663.json
    -r--r--r--  4.5 unx       63 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-35C1E88140C3E6CF.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-35C5E08120C7EEAF.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-3CBD00234E554E41.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-42FD25EABCABB274.json
    -r--r--r--  4.5 unx       63 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-473D31EABEB93F9B.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-4B682C642B45593E.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-551B86E5744E2388.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-63001698E7A34814.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-65CE76090165799A.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-66E35819EE2D0D05.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-77EB7D7DAF985301.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-77F17D7DA9285301.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-7DF21CB3ED6977E5.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-81E3E92DD6088272.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-937CB26E2E02BB01.json
    -r--r--r--  4.5 unx       63 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-9AE82516C7C6B903.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-9F18E312C5C2BF0B.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-A369DDC4E67F1C45.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-A5C67F76ED83108C.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-B4831CEBD52A0C4C.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-B809C3757DA9BB8D.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-BE088AF8C5EB4FA2.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-BE0E8AC46FE800CC.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-CAD6701F7CEA0921.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-DB15BD556843C820.json
    -r--r--r--  4.5 unx       61 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-E43C1C25D4880AD6.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-EE2EBD4B90B839A8.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-F60DEB81FF30ACF6.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-FA842E06C61E91C5.json
    -r--r--r--  4.5 unx       62 bx defN 07-Jan-09 09:41 EFI/SMCJSONs/Mac-FFE5EF870D7BA81A.json
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-031B6874CF7F642A/
    -r--r--r--  4.5 unx    38424 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-031B6874CF7F642A/Mac-031B6874CF7F642A.epm
    -r--r--r--  4.5 unx   330538 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-031B6874CF7F642A/Mac-031B6874CF7F642A.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-031B6874CF7F642A/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-031B6874CF7F642A/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-189A3D4F975D5FFC/
    -r--r--r--  4.5 unx    38424 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-189A3D4F975D5FFC/Mac-189A3D4F975D5FFC.epm
    -r--r--r--  4.5 unx   373027 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-189A3D4F975D5FFC/Mac-189A3D4F975D5FFC.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-189A3D4F975D5FFC/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-189A3D4F975D5FFC/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-27ADBB7B4CEE8E61/
    -r--r--r--  4.5 unx    43227 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-27ADBB7B4CEE8E61/Mac-27ADBB7B4CEE8E61.epm
    -r--r--r--  4.5 unx   354142 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-27ADBB7B4CEE8E61/Mac-27ADBB7B4CEE8E61.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-27ADBB7B4CEE8E61/flasher_base.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-27ADBB7B4CEE8E61/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-2BD1B31983FE1663/
    -r--r--r--  4.5 unx    33621 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-2BD1B31983FE1663/Mac-2BD1B31983FE1663.epm
    -r--r--r--  4.5 unx   377748 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-2BD1B31983FE1663/Mac-2BD1B31983FE1663.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-2BD1B31983FE1663/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-2BD1B31983FE1663/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C1E88140C3E6CF/
    -r--r--r--  4.5 unx    33621 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C1E88140C3E6CF/Mac-35C1E88140C3E6CF.epm
    -r--r--r--  4.5 unx   368307 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C1E88140C3E6CF/Mac-35C1E88140C3E6CF.smc
    -r--r--r--  4.5 unx    37837 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C1E88140C3E6CF/flasher_base.smc
    -r--r--r--  4.5 unx    37837 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C1E88140C3E6CF/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C5E08120C7EEAF/
    -r--r--r--  4.5 unx    38424 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C5E08120C7EEAF/Mac-35C5E08120C7EEAF.epm
    -r--r--r--  4.5 unx   344701 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C5E08120C7EEAF/Mac-35C5E08120C7EEAF.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C5E08120C7EEAF/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-35C5E08120C7EEAF/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-3CBD00234E554E41/
    -r--r--r--  4.5 unx    38424 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-3CBD00234E554E41/Mac-3CBD00234E554E41.epm
    -r--r--r--  4.5 unx   363585 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-3CBD00234E554E41/Mac-3CBD00234E554E41.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-3CBD00234E554E41/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-3CBD00234E554E41/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-42FD25EABCABB274/
    -r--r--r--  4.5 unx    33621 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-42FD25EABCABB274/Mac-42FD25EABCABB274.epm
    -r--r--r--  4.5 unx   363585 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-42FD25EABCABB274/Mac-42FD25EABCABB274.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-42FD25EABCABB274/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-42FD25EABCABB274/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-473D31EABEB93F9B/
    -r--r--r--  4.5 unx    47700 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-473D31EABEB93F9B/Mac-473D31EABEB93F9B.epm
    -r--r--r--  4.5 unx   465552 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-473D31EABEB93F9B/Mac-473D31EABEB93F9B.smc
    -r--r--r--  4.5 unx   109677 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-473D31EABEB93F9B/flasher_base.smc
    -r--r--r--  4.5 unx    52737 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-473D31EABEB93F9B/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-4B682C642B45593E/
    -r--r--r--  4.5 unx    31800 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-4B682C642B45593E/Mac-4B682C642B45593E.epm
    -r--r--r--  4.5 unx   399121 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-4B682C642B45593E/Mac-4B682C642B45593E.smc
    -r--r--r--  4.5 unx    95441 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-4B682C642B45593E/flasher_base.smc
    -r--r--r--  4.5 unx    38501 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-4B682C642B45593E/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-551B86E5744E2388/
    -r--r--r--  4.5 unx    47700 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-551B86E5744E2388/Mac-551B86E5744E2388.epm
    -r--r--r--  4.5 unx   460805 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-551B86E5744E2388/Mac-551B86E5744E2388.smc
    -r--r--r--  4.5 unx   109675 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-551B86E5744E2388/flasher_base.smc
    -r--r--r--  4.5 unx    52735 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-551B86E5744E2388/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-63001698E7A34814/
    -r--r--r--  4.5 unx    26500 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-63001698E7A34814/Mac-63001698E7A34814.epm
    -r--r--r--  4.5 unx   422845 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-63001698E7A34814/Mac-63001698E7A34814.smc
    -r--r--r--  4.5 unx    95440 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-63001698E7A34814/flasher_base.smc
    -r--r--r--  4.5 unx    38500 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-63001698E7A34814/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-65CE76090165799A/
    -r--r--r--  4.5 unx    37100 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-65CE76090165799A/Mac-65CE76090165799A.epm
    -r--r--r--  4.5 unx   394376 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-65CE76090165799A/Mac-65CE76090165799A.smc
    -r--r--r--  4.5 unx    95441 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-65CE76090165799A/flasher_base.smc
    -r--r--r--  4.5 unx    38501 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-65CE76090165799A/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-66E35819EE2D0D05/
    -r--r--r--  4.5 unx    42400 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-66E35819EE2D0D05/Mac-66E35819EE2D0D05.epm
    -r--r--r--  4.5 unx   456061 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-66E35819EE2D0D05/Mac-66E35819EE2D0D05.smc
    -r--r--r--  4.5 unx   109676 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-66E35819EE2D0D05/flasher_base.smc
    -r--r--r--  4.5 unx    52736 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-66E35819EE2D0D05/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77EB7D7DAF985301/
    -r--r--r--  4.5 unx    28818 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77EB7D7DAF985301/Mac-77EB7D7DAF985301.epm
    -r--r--r--  4.5 unx   344700 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77EB7D7DAF985301/Mac-77EB7D7DAF985301.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77EB7D7DAF985301/flasher_base.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77EB7D7DAF985301/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77F17D7DA9285301/
    -r--r--r--  4.5 unx    31800 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77F17D7DA9285301/Mac-77F17D7DA9285301.epm
    -r--r--r--  4.5 unx   418100 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77F17D7DA9285301/Mac-77F17D7DA9285301.smc
    -r--r--r--  4.5 unx    95440 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77F17D7DA9285301/flasher_base.smc
    -r--r--r--  4.5 unx    38500 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-77F17D7DA9285301/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-7DF21CB3ED6977E5/
    -r--r--r--  4.5 unx    33621 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-7DF21CB3ED6977E5/Mac-7DF21CB3ED6977E5.epm
    -r--r--r--  4.5 unx   368306 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-7DF21CB3ED6977E5/Mac-7DF21CB3ED6977E5.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-7DF21CB3ED6977E5/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-7DF21CB3ED6977E5/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-81E3E92DD6088272/
    -r--r--r--  4.5 unx    28818 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-81E3E92DD6088272/Mac-81E3E92DD6088272.epm
    -r--r--r--  4.5 unx   339980 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-81E3E92DD6088272/Mac-81E3E92DD6088272.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-81E3E92DD6088272/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-81E3E92DD6088272/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-937CB26E2E02BB01/
    -r--r--r--  4.5 unx    33621 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-937CB26E2E02BB01/Mac-937CB26E2E02BB01.epm
    -r--r--r--  4.5 unx   387189 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-937CB26E2E02BB01/Mac-937CB26E2E02BB01.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-937CB26E2E02BB01/flasher_base.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-937CB26E2E02BB01/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9AE82516C7C6B903/
    -r--r--r--  4.5 unx    42400 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9AE82516C7C6B903/Mac-9AE82516C7C6B903.epm
    -r--r--r--  4.5 unx   441827 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9AE82516C7C6B903/Mac-9AE82516C7C6B903.smc
    -r--r--r--  4.5 unx   109677 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9AE82516C7C6B903/flasher_base.smc
    -r--r--r--  4.5 unx    52737 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9AE82516C7C6B903/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9F18E312C5C2BF0B/
    -r--r--r--  4.5 unx    33621 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9F18E312C5C2BF0B/Mac-9F18E312C5C2BF0B.epm
    -r--r--r--  4.5 unx   387189 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9F18E312C5C2BF0B/Mac-9F18E312C5C2BF0B.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9F18E312C5C2BF0B/flasher_base.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-9F18E312C5C2BF0B/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A369DDC4E67F1C45/
    -r--r--r--  4.5 unx    31800 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A369DDC4E67F1C45/Mac-A369DDC4E67F1C45.epm
    -r--r--r--  4.5 unx   361161 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A369DDC4E67F1C45/Mac-A369DDC4E67F1C45.smc
    -r--r--r--  4.5 unx    95441 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A369DDC4E67F1C45/flasher_base.smc
    -r--r--r--  4.5 unx    38501 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A369DDC4E67F1C45/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A5C67F76ED83108C/
    -r--r--r--  4.5 unx    47700 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A5C67F76ED83108C/Mac-A5C67F76ED83108C.epm
    -r--r--r--  4.5 unx   460806 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A5C67F76ED83108C/Mac-A5C67F76ED83108C.smc
    -r--r--r--  4.5 unx   109676 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A5C67F76ED83108C/flasher_base.smc
    -r--r--r--  4.5 unx    52736 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-A5C67F76ED83108C/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B4831CEBD52A0C4C/
    -r--r--r--  4.5 unx    47700 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B4831CEBD52A0C4C/Mac-B4831CEBD52A0C4C.epm
    -r--r--r--  4.5 unx   465551 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B4831CEBD52A0C4C/Mac-B4831CEBD52A0C4C.smc
    -r--r--r--  4.5 unx   109676 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B4831CEBD52A0C4C/flasher_base.smc
    -r--r--r--  4.5 unx    52736 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B4831CEBD52A0C4C/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B809C3757DA9BB8D/
    -r--r--r--  4.5 unx    37100 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B809C3757DA9BB8D/Mac-B809C3757DA9BB8D.epm
    -r--r--r--  4.5 unx   394375 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B809C3757DA9BB8D/Mac-B809C3757DA9BB8D.smc
    -r--r--r--  4.5 unx    95440 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B809C3757DA9BB8D/flasher_base.smc
    -r--r--r--  4.5 unx    38500 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-B809C3757DA9BB8D/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE088AF8C5EB4FA2/
    -r--r--r--  4.5 unx    31800 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE088AF8C5EB4FA2/Mac-BE088AF8C5EB4FA2.epm
    -r--r--r--  4.5 unx   418100 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE088AF8C5EB4FA2/Mac-BE088AF8C5EB4FA2.smc
    -r--r--r--  4.5 unx    95440 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE088AF8C5EB4FA2/flasher_base.smc
    -r--r--r--  4.5 unx    38500 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE088AF8C5EB4FA2/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE0E8AC46FE800CC/
    -r--r--r--  4.5 unx    52833 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE0E8AC46FE800CC/Mac-BE0E8AC46FE800CC.epm
    -r--r--r--  4.5 unx   387190 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE0E8AC46FE800CC/Mac-BE0E8AC46FE800CC.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE0E8AC46FE800CC/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-BE0E8AC46FE800CC/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-CAD6701F7CEA0921/
    -r--r--r--  4.5 unx    42400 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-CAD6701F7CEA0921/Mac-CAD6701F7CEA0921.epm
    -r--r--r--  4.5 unx   456060 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-CAD6701F7CEA0921/Mac-CAD6701F7CEA0921.smc
    -r--r--r--  4.5 unx   109675 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-CAD6701F7CEA0921/flasher_base.smc
    -r--r--r--  4.5 unx    52735 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-CAD6701F7CEA0921/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-DB15BD556843C820/
    -r--r--r--  4.5 unx    37100 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-DB15BD556843C820/Mac-DB15BD556843C820.epm
    -r--r--r--  4.5 unx   394376 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-DB15BD556843C820/Mac-DB15BD556843C820.smc
    -r--r--r--  4.5 unx    95441 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-DB15BD556843C820/flasher_base.smc
    -r--r--r--  4.5 unx    38501 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-DB15BD556843C820/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-E43C1C25D4880AD6/
    -r--r--r--  4.5 unx    38424 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-E43C1C25D4880AD6/Mac-E43C1C25D4880AD6.epm
    -r--r--r--  4.5 unx   410794 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-E43C1C25D4880AD6/Mac-E43C1C25D4880AD6.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-E43C1C25D4880AD6/flasher_base.smc
    -r--r--r--  4.5 unx    37835 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-E43C1C25D4880AD6/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-EE2EBD4B90B839A8/
    -r--r--r--  4.5 unx    31800 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-EE2EBD4B90B839A8/Mac-EE2EBD4B90B839A8.epm
    -r--r--r--  4.5 unx   441826 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-EE2EBD4B90B839A8/Mac-EE2EBD4B90B839A8.smc
    -r--r--r--  4.5 unx   109676 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-EE2EBD4B90B839A8/flasher_base.smc
    -r--r--r--  4.5 unx    52736 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-EE2EBD4B90B839A8/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-F60DEB81FF30ACF6/
    -r--r--r--  4.5 unx    57636 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-F60DEB81FF30ACF6/Mac-F60DEB81FF30ACF6.epm
    -r--r--r--  4.5 unx   396632 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-F60DEB81FF30ACF6/Mac-F60DEB81FF30ACF6.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-F60DEB81FF30ACF6/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-F60DEB81FF30ACF6/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FA842E06C61E91C5/
    -r--r--r--  4.5 unx    33621 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FA842E06C61E91C5/Mac-FA842E06C61E91C5.epm
    -r--r--r--  4.5 unx   363585 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FA842E06C61E91C5/Mac-FA842E06C61E91C5.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FA842E06C61E91C5/flasher_base.smc
    -r--r--r--  4.5 unx    37836 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FA842E06C61E91C5/flasher_update.smc
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FFE5EF870D7BA81A/
    -r--r--r--  4.5 unx    31800 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FFE5EF870D7BA81A/Mac-FFE5EF870D7BA81A.epm
    -r--r--r--  4.5 unx   365906 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FFE5EF870D7BA81A/Mac-FFE5EF870D7BA81A.smc
    -r--r--r--  4.5 unx    95441 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FFE5EF870D7BA81A/flasher_base.smc
    -r--r--r--  4.5 unx    38501 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/Mac-FFE5EF870D7BA81A/flasher_update.smc
    -rw-r--r--  4.5 unx   189120 bx defN 07-Jan-09 09:41 EFI/SMCPayloads/SmcFlasher.efi
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/
    -rw-r--r--  4.5 unx    89144 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/HPMUtil.efi
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-1E7E29AD0135F9BC/
    -rw-r--r--  4.5 unx     1977 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-1E7E29AD0135F9BC/Config.plist
    -rw-r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-1E7E29AD0135F9BC/Mac-1E7E29AD0135F9BC-C0_16.0.0-C1_47.4-R0.bin
    -rw-r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-1E7E29AD0135F9BC/Mac-1E7E29AD0135F9BC-C0_16.0.0-C1_47.4-R1.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-226CB3C6A851A671/
    -rw-r--r--  4.5 unx     1104 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-226CB3C6A851A671/Config.plist
    -rw-r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-226CB3C6A851A671/Mac-226CB3C6A851A671-C0_16.0.0-C1_47.4-R0.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/
    -rw-r--r--  4.5 unx    10494 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Config.plist
    -rw-r--r--  4.5 unx   491520 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Mac-0x0010-B2_2.55.0.16-C1_58.1.bin
    -rw-r--r--  4.5 unx   491520 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Mac-0x0011-B2_2.55.0.16-C1_58.1.bin
    -rw-r--r--  4.5 unx   491520 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Mac-0x0012-B2_2.55.0.16-C1_58.1.bin
    -rw-r--r--  4.5 unx   491520 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Mac-0x0015-B2_2.55.0.16-C1_58.1.bin
    -rw-r--r--  4.5 unx   491520 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Mac-0x0016-B2_2.55.0.16-C1_58.1.bin
    -rw-r--r--  4.5 unx   491520 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Mac-0x0017-B2_2.55.0.16-C1_58.1.bin
    -rw-r--r--  4.5 unx   491520 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Mac-0x0018-B2_2.55.0.16-C1_58.1.bin
    -rw-r--r--  4.5 unx   491520 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Mac-0x0019-B2_2.55.0.16-C1_58.1.bin
    -rw-r--r--  4.5 unx   491520 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-27AD2F918AE68F61/Mac-0x001A-B2_2.55.0.16-C1_58.1.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-473D31EABEB93F9B/
    -rw-r--r--  4.5 unx     1204 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-473D31EABEB93F9B/Config.plist
    -rw-r--r--  4.5 unx   507904 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-473D31EABEB93F9B/Mac-473D31EABEB93F9B-B0_13.38.0-C0_41.2-R0.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-4B682C642B45593E/
    -rw-r--r--  4.5 unx     1104 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-4B682C642B45593E/Config.plist
    -rw-r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-4B682C642B45593E/Mac-4B682C642B45593E-C0_5.90.0-C0_41.4-R0.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-53FDB3D8DB8CA971/
    -rw-r--r--  4.5 unx     1106 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-53FDB3D8DB8CA971/Config.plist
    -rw-r--r--  4.5 unx   491520 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-53FDB3D8DB8CA971/Mac-53FDB3D8DB8CA971-B2_2.55.0.11-C1_58.1-R0.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-551B86E5744E2388/
    -rw-r--r--  4.5 unx     1977 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-551B86E5744E2388/Config.plist
    -rw-r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-551B86E5744E2388/Mac-551B86E5744E2388-C0_5.90.0-C0_41.4-R0.bin
    -rw-r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-551B86E5744E2388/Mac-551B86E5744E2388-C0_5.90.0-C0_41.4-R1.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-63001698E7A34814/
    -rw-r--r--  4.5 unx     1104 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-63001698E7A34814/Config.plist
    -rw-r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-63001698E7A34814/Mac-63001698E7A34814-C0_16.0.0-C1_47.4-R0.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-66E35819EE2D0D05/
    -rw-r--r--  4.5 unx     2177 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-66E35819EE2D0D05/Config.plist
    -rw-r--r--  4.5 unx   507904 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-66E35819EE2D0D05/Mac-66E35819EE2D0D05-B0_13.38.0-C0_41.2-R0.bin
    -rw-r--r--  4.5 unx   507904 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-66E35819EE2D0D05/Mac-66E35819EE2D0D05-B0_13.38.0-C0_41.2-R1.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-77F17D7DA9285301/
    -rw-r--r--  4.5 unx     1104 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-77F17D7DA9285301/Config.plist
    -rw-r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-77F17D7DA9285301/Mac-77F17D7DA9285301-C0_5.90.0-C0_41.4-R0.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-7BA5B2D9E42DDD94/
    -rw-r--r--  4.5 unx     1977 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-7BA5B2D9E42DDD94/Config.plist
    -rw-r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-7BA5B2D9E42DDD94/Mac-7BA5B2D9E42DDD94-C0_16.0.0-C0_41.4-R0.bin
    -rw-r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-7BA5B2D9E42DDD94/Mac-7BA5B2D9E42DDD94-C0_16.0.0-C0_41.4-R1.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-7BA5B2DFE22DDD8C/
    -rw-r--r--  4.5 unx     1977 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-7BA5B2DFE22DDD8C/Config.plist
    -rw-r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-7BA5B2DFE22DDD8C/Mac-7BA5B2DFE22DDD8C-C0_16.0.0-C1_47.4-R0.bin
    -rw-r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-7BA5B2DFE22DDD8C/Mac-7BA5B2DFE22DDD8C-C0_16.0.0-C1_47.4-R1.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-827FAC58A8FDFA22/
    -rw-r--r--  4.5 unx     1104 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-827FAC58A8FDFA22/Config.plist
    -rw-r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-827FAC58A8FDFA22/Mac-827FAC58A8FDFA22-C0_16.0.0-C1_47.4-R0.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-827FB448E656EC26/
    -rw-r--r--  4.5 unx     1977 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-827FB448E656EC26/Config.plist
    -rw-r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-827FB448E656EC26/Mac-827FB448E656EC26-C0_16.0.0-C1_47.4-R0.bin
    -rw-r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-827FB448E656EC26/Mac-827FB448E656EC26-C0_16.0.0-C1_47.4-R1.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-937A206F2EE63C01/
    -rw-r--r--  4.5 unx     1977 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-937A206F2EE63C01/Config.plist
    -rw-r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-937A206F2EE63C01/Mac-937A206F2EE63C01-C0_16.0.0-C1_47.4-R0.bin
    -rw-r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-937A206F2EE63C01/Mac-937A206F2EE63C01-C0_16.0.0-C1_47.4-R1.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-9AE82516C7C6B903/
    -rw-r--r--  4.5 unx      598 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-9AE82516C7C6B903/Config.plist
    -rw-r--r--  4.5 unx   509436 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-9AE82516C7C6B903/Mac-9AE82516C7C6B903-13.38.0.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-A5C67F76ED83108C/
    -rw-r--r--  4.5 unx     2177 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-A5C67F76ED83108C/Config.plist
    -rw-r--r--  4.5 unx   507904 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-A5C67F76ED83108C/Mac-A5C67F76ED83108C-B0_13.38.0-C0_41.2-R0.bin
    -rw-r--r--  4.5 unx   507904 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-A5C67F76ED83108C/Mac-A5C67F76ED83108C-B0_13.38.0-C0_41.2-R1.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-A61BADE1FDAD7B05/
    -rw-r--r--  4.5 unx     1981 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-A61BADE1FDAD7B05/Config.plist
    -rw-r--r--  4.5 unx   491520 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-A61BADE1FDAD7B05/Mac-A61BADE1FDAD7B05-B2_2.55.0.15-C1_58.1-R0.bin
    -rw-r--r--  4.5 unx   491520 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-A61BADE1FDAD7B05/Mac-A61BADE1FDAD7B05-B2_2.55.0.15-C1_58.1-R1.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-AA95B1DDAB278B95/
    -rw-r--r--  4.5 unx     1104 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-AA95B1DDAB278B95/Config.plist
    -rw-r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-AA95B1DDAB278B95/Mac-AA95B1DDAB278B95-C0_16.0.0-C1_47.4-R0.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-AF89B6D9451A490B/
    -rw-r--r--  4.5 unx     1102 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-AF89B6D9451A490B/Config.plist
    -rw-r--r--  4.5 unx   491520 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-AF89B6D9451A490B/Mac-CFF7D910A743CAAF-B2_2.55.0.3-C1_58.2.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-B4831CEBD52A0C4C/
    -rw-r--r--  4.5 unx     1104 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-B4831CEBD52A0C4C/Config.plist
    -rw-r--r--  4.5 unx   516096 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-B4831CEBD52A0C4C/Mac-B4831CEBD52A0C4C-C0_5.90.0-C0_41.4-R0.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-BE088AF8C5EB4FA2/
    -rw-r--r--  4.5 unx     1104 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-BE088AF8C5EB4FA2/Config.plist
    -rw-r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-BE088AF8C5EB4FA2/Mac-BE088AF8C5EB4FA2-C0_5.90.0-C0_41.4-R0.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-BE0E8AC46FE800CC/
    -rw-r--r--  4.5 unx      693 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-BE0E8AC46FE800CC/Config.plist
    -rw-r--r--  4.5 unx   131584 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-BE0E8AC46FE800CC/Mac-BE0E8AC46FE800CC-33400.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-CAD6701F7CEA0921/
    -rw-r--r--  4.5 unx     1977 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-CAD6701F7CEA0921/Config.plist
    -rw-r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-CAD6701F7CEA0921/Mac-CAD6701F7CEA0921-C0_5.90.0-C0_41.4-R0.bin
    -rw-r--r--  4.5 unx   512000 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-CAD6701F7CEA0921/Mac-CAD6701F7CEA0921-C0_5.90.0-C0_41.4-R1.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-CFF7D910A743CAAF/
    -rw-r--r--  4.5 unx     1102 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-CFF7D910A743CAAF/Config.plist
    -rw-r--r--  4.5 unx   491520 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-CFF7D910A743CAAF/Mac-CFF7D910A743CAAF-B2_2.55.0.3-C1_58.2.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-E1008331FDC96864/
    -rw-r--r--  4.5 unx     2081 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-E1008331FDC96864/Config.plist
    -rw-r--r--  4.5 unx   491520 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-E1008331FDC96864/Mac-E1008331FDC96864-B2_2.55.0.13-C1_58.1-R0.bin
    -rw-r--r--  4.5 unx   491520 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-E1008331FDC96864/Mac-E1008331FDC96864-B2_2.55.0.13-C1_58.1-R1.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-E7203C0F68AA0004/
    -rw-r--r--  4.5 unx     1106 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-E7203C0F68AA0004/Config.plist
    -rw-r--r--  4.5 unx   491520 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-E7203C0F68AA0004/Mac-E7203C0F68AA0004-B2_2.55.0.12-C1_58.1-R0.bin
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 EFI/USBCUpdater/Mac-EE2EBD4B90B839A8/
    -rw-r--r--  4.5 unx      702 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-EE2EBD4B90B839A8/Config.plist
    -rw-r--r--  4.5 unx   515364 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/Mac-EE2EBD4B90B839A8/Mac-EE2EBD4B90B839A8-5.90.0.bin
    -rw-r--r--  4.5 unx   223128 bx defN 07-Jan-09 09:41 EFI/USBCUpdater/ThorUtil.efi
    -rw-r--r--  4.5 unx 60295864 bx defN 07-Jan-09 09:41 EmbeddedOSFirmware.pkg
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/
    -rw-r--r--  4.5 unx      229 bx defN 07-Jan-09 09:41 Firmware/022-10604-034.dmg.root_hash
    -rw-r--r--  4.5 unx    22135 bx defN 07-Jan-09 09:41 Firmware/022-10604-034.dmg.trustcache
    -rw-r--r--  4.5 unx    22135 bx defN 07-Jan-09 09:41 Firmware/022-10604-034.dmg.x86.trustcache
    -rw-r--r--  4.5 unx     9111 bx defN 07-Jan-09 09:41 Firmware/038-90442-035.dmg.trustcache
    -rw-r--r--  4.5 unx     9111 bx defN 07-Jan-09 09:41 Firmware/038-90442-035.dmg.x86.trustcache
    -rw-r--r--  4.5 unx     9089 bx defN 07-Jan-09 09:41 Firmware/038-90451-034.dmg.trustcache
    -rw-r--r--  4.5 unx     9089 bx defN 07-Jan-09 09:41 Firmware/038-90451-034.dmg.x86.trustcache
    -rw-r--r--  4.5 unx     9265 bx defN 07-Jan-09 09:41 Firmware/038-90469-034.dmg.trustcache
    -rw-r--r--  4.5 unx     9265 bx defN 07-Jan-09 09:41 Firmware/038-90469-034.dmg.x86.trustcache
    -rw-r--r--  4.5 unx 106904428 bx defN 07-Jan-09 09:41 Firmware/038-90474-033.dmg.mtree
    -rw-r--r--  4.5 unx      229 bx defN 07-Jan-09 09:41 Firmware/038-90474-033.dmg.root_hash
    -rw-r--r--  4.5 unx   354073 bx defN 07-Jan-09 09:41 Firmware/038-90474-033.dmg.trustcache
    -rw-r--r--  4.5 unx 106904428 bx defN 07-Jan-09 09:41 Firmware/038-90474-033.dmg.x86.mtree
    -rw-r--r--  4.5 unx      229 bx defN 07-Jan-09 09:41 Firmware/038-90474-033.dmg.x86.root_hash
    -rw-r--r--  4.5 unx   354073 bx defN 07-Jan-09 09:41 Firmware/038-90474-033.dmg.x86.trustcache
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/AOP/
    -rwxr-xr-x  4.5 unx  1122329 bx defN 07-Jan-09 09:41 Firmware/AOP/aopfw-mac13gaop.im4p
    -rwxr-xr-x  4.5 unx  1056793 bx defN 07-Jan-09 09:41 Firmware/AOP/aopfw-t485aop.im4p
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/DP855/
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/DP855/X1768/
    -rw-r--r--  4.5 unx  1417226 bx defN 07-Jan-09 09:41 Firmware/DP855/X1768/X1768.bin
    -rw-r--r--  4.5 unx      315 bx defN 07-Jan-09 09:41 Firmware/DP855/X1768/X1768.bin.plist
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/DP855/X1769/
    -rw-r--r--  4.5 unx  2081460 bx defN 07-Jan-09 09:41 Firmware/DP855/X1769/X1769.bin
    -rw-r--r--  4.5 unx      315 bx defN 07-Jan-09 09:41 Firmware/DP855/X1769/X1769.bin.plist
    -rw-r--r--  4.5 unx   676381 bx defN 07-Jan-09 09:41 Firmware/J293_InputDevice.im4p
    -rw-r--r--  4.5 unx    90893 bx defN 07-Jan-09 09:41 Firmware/J293_Multitouch.im4p
    -rw-r--r--  4.5 unx   222982 bx defN 07-Jan-09 09:41 Firmware/J313_InputDevice.im4p
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/Manifests/
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/Manifests/restore/
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/Manifests/restore/macOS Customer/
    -rw-r--r--  4.5 unx     5249 bx defN 07-Jan-09 09:41 Firmware/Manifests/restore/macOS Customer/apticket.j273aap.im4m
    -rw-r--r--  4.5 unx     5249 bx defN 07-Jan-09 09:41 Firmware/Manifests/restore/macOS Customer/apticket.j273ap.im4m
    -rw-r--r--  4.5 unx     5523 bx defN 07-Jan-09 09:41 Firmware/Manifests/restore/macOS Customer/apticket.j274ap.im4m
    -rw-r--r--  4.5 unx     5934 bx defN 07-Jan-09 09:41 Firmware/Manifests/restore/macOS Customer/apticket.j293ap.im4m
    -rw-r--r--  4.5 unx     5797 bx defN 07-Jan-09 09:41 Firmware/Manifests/restore/macOS Customer/apticket.j313ap.im4m
    -rw-r--r--  4.5 unx     5386 bx defN 07-Jan-09 09:41 Firmware/Manifests/restore/macOS Customer/apticket.t485ap.im4m
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/SE/
    -rw-r--r--  4.5 unx 12853324 bx defN 07-Jan-09 09:41 Firmware/SE/Stockholm5.RELEASE.sefw
    -rw-r--r--  4.5 unx      205 bx defN 07-Jan-09 09:41 Firmware/SE/Stockholm5.RELEASE.sefw.plist
    -rw-r--r--  4.5 unx  2198606 bx defN 07-Jan-09 09:41 Firmware/SE/Stockholm7.RELEASE.sefw
    -rw-r--r--  4.5 unx      205 bx defN 07-Jan-09 09:41 Firmware/SE/Stockholm7.RELEASE.sefw.plist
    -rw-r--r--  4.5 unx  1152853 bx defN 07-Jan-09 09:41 Firmware/SmartIOFirmware_ASCv2.im4p
    -rw-r--r--  4.5 unx  1152909 bx defN 07-Jan-09 09:41 Firmware/SmartIOFirmware_ASCv4.im4p
    -rw-r--r--  4.5 unx   244121 bx defN 07-Jan-09 09:41 Firmware/T485_InputDevice.im4p
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/agx/
    -rw-r--r--  4.5 unx   840809 bx defN 07-Jan-09 09:41 Firmware/agx/armfw_g11g.im4p
    -rw-r--r--  4.5 unx  2378329 bx defN 07-Jan-09 09:41 Firmware/agx/armfw_g13g.im4p
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/all_flash/
    -rw-r--r--  4.5 unx    29040 bx defN 07-Jan-09 09:41 Firmware/all_flash/DeviceTree.j273aap.im4p
    -rw-r--r--  4.5 unx    29024 bx defN 07-Jan-09 09:41 Firmware/all_flash/DeviceTree.j273ap.im4p
    -rw-r--r--  4.5 unx    35474 bx defN 07-Jan-09 09:41 Firmware/all_flash/DeviceTree.j274ap.im4p
    -rw-r--r--  4.5 unx    42157 bx defN 07-Jan-09 09:41 Firmware/all_flash/DeviceTree.j293ap.im4p
    -rw-r--r--  4.5 unx    40539 bx defN 07-Jan-09 09:41 Firmware/all_flash/DeviceTree.j313ap.im4p
    -rw-r--r--  4.5 unx    33577 bx defN 07-Jan-09 09:41 Firmware/all_flash/DeviceTree.t485ap.im4p
    -rw-r--r--  4.5 unx  1208231 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j273.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j273.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx  1208231 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j273a.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j273a.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx   579831 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j274.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j274.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx   629959 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j293.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j293.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx   791735 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j313.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.j313.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx  1237287 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.t485.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/LLB.t485.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx     2644 bx defN 07-Jan-09 09:41 Firmware/all_flash/applelogo@1x~mac-USBc.im4p
    -rw-r--r--  4.5 unx     8473 bx defN 07-Jan-09 09:41 Firmware/all_flash/applelogo@2x~mac-USBc.im4p
    -rw-r--r--  4.5 unx      638 bx defN 07-Jan-09 09:41 Firmware/all_flash/batterycharging0@2x~mac-USBc.im4p
    -rw-r--r--  4.5 unx     2789 bx defN 07-Jan-09 09:41 Firmware/all_flash/batterycharging1@2x~mac-USBc.im4p
    -rw-r--r--  4.5 unx    23655 bx defN 07-Jan-09 09:41 Firmware/all_flash/batteryfull@2x~mac.im4p
    -rw-r--r--  4.5 unx    23159 bx defN 07-Jan-09 09:41 Firmware/all_flash/batterylow0@2x~mac.im4p
    -rw-r--r--  4.5 unx     1660 bx defN 07-Jan-09 09:41 Firmware/all_flash/batterylow1@2x~mac.im4p
    -rw-r--r--  4.5 unx     2596 bx defN 07-Jan-09 09:41 Firmware/all_flash/glyphplugin@2x~mac-USBc.im4p
    -rw-r--r--  4.5 unx  1154359 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j273.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j273.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx  1154359 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j273a.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j273a.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx   444887 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j274.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j274.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx   460663 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j293.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j293.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx   447895 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j313.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.j313.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx  1162919 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.t485.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBoot.t485.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx     9733 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBootData.j274.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBootData.j274.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx     9733 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBootData.j293.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBootData.j293.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx     9733 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBootData.j313.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/iBootData.j313.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx    41691 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoverymode@1x~mac-USBc.im4p
    -rw-r--r--  4.5 unx   155800 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoverymode@2x~mac-USBc.im4p
    -rw-r--r--  4.5 unx    50859 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoveryoslogo1@1x~mac-USBc.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoveryoslogo1@1x~mac-USBc.im4p.plist
    -rw-r--r--  4.5 unx    50859 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoveryoslogo1@2x~mac-USBc.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoveryoslogo1@2x~mac-USBc.im4p.plist
    -rw-r--r--  4.5 unx    32843 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoveryoslogo2@1x~mac-USBc.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoveryoslogo2@1x~mac-USBc.im4p.plist
    -rw-r--r--  4.5 unx    32843 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoveryoslogo2@2x~mac-USBc.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/all_flash/recoveryoslogo2@2x~mac-USBc.im4p.plist
    -rw-r--r--  4.5 unx  6881540 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j273.RELEASE.im4p
    -rw-r--r--  4.5 unx      474 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j273.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx  6881540 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j273a.RELEASE.im4p
    -rw-r--r--  4.5 unx      474 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j273a.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx  6031598 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j274.RELEASE.im4p
    -rw-r--r--  4.5 unx     1236 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j274.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx  7129326 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j293.RELEASE.im4p
    -rw-r--r--  4.5 unx     1236 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j293.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx  7129326 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j313.RELEASE.im4p
    -rw-r--r--  4.5 unx     1236 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.j313.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx  6930692 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.t485.RELEASE.im4p
    -rw-r--r--  4.5 unx      474 bx defN 07-Jan-09 09:41 Firmware/all_flash/sep-firmware.t485.RELEASE.im4p.plist
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/ane/
    -rw-r--r--  4.5 unx  2843729 bx defN 07-Jan-09 09:41 Firmware/ane/h11_ane_fw_pontus.im4p
    -rw-r--r--  4.5 unx  3041353 bx defN 07-Jan-09 09:41 Firmware/ane/h13_ane_fw_styx_j5x.im4p
    -rw-r--r--  4.5 unx   847739 bx defN 07-Jan-09 09:41 Firmware/ansf.t8103.release.im4p
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/ave/
    -rw-r--r--  4.5 unx  1140041 bx defN 07-Jan-09 09:41 Firmware/ave/AppleAVE2FW_H11.im4p
    -rw-r--r--  4.5 unx  1140025 bx defN 07-Jan-09 09:41 Firmware/ave/AppleAVE2FW_H13.im4p
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/dcp/
    -rwxr-xr-x  4.5 unx  7692313 bx defN 07-Jan-09 09:41 Firmware/dcp/ipad13dcp.im4p
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/dfu/
    -rw-r--r--  4.5 unx  1154359 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j273.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j273.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx  1154359 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j273a.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j273a.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx   444887 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j274.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j274.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx   460663 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j293.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j293.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx   447895 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j313.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.j313.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx  1162919 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.t485.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBEC.t485.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx  1208231 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j273.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j273.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx  1208231 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j273a.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j273a.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx   579831 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j274.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j274.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx   629959 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j293.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j293.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx   791735 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j313.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.j313.RELEASE.im4p.plist
    -rw-r--r--  4.5 unx  1237287 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.t485.RELEASE.im4p
    -rw-r--r--  4.5 unx      331 bx defN 07-Jan-09 09:41 Firmware/dfu/iBSS.t485.RELEASE.im4p.plist
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/embeddedaudioresources/
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/embeddedaudioresources/image4/
    -rw-r--r--  4.5 unx   278561 bx defN 07-Jan-09 09:41 Firmware/embeddedaudioresources/image4/j273-boot-chime.im4p
    -rw-r--r--  4.5 unx   278561 bx defN 07-Jan-09 09:41 Firmware/embeddedaudioresources/image4/j274-boot-chime.im4p
    -rw-r--r--  4.5 unx   360481 bx defN 07-Jan-09 09:41 Firmware/embeddedaudioresources/image4/j293-attach-chime.im4p
    -rw-r--r--  4.5 unx  1114145 bx defN 07-Jan-09 09:41 Firmware/embeddedaudioresources/image4/j293-boot-chime.im4p
    -rw-r--r--  4.5 unx   180257 bx defN 07-Jan-09 09:41 Firmware/embeddedaudioresources/image4/j313-attach-chime.im4p
    -rw-r--r--  4.5 unx   557089 bx defN 07-Jan-09 09:41 Firmware/embeddedaudioresources/image4/j313-boot-chime.im4p
    -rw-r--r--  4.5 unx   180257 bx defN 07-Jan-09 09:41 Firmware/embeddedaudioresources/image4/t485-attach-chime.im4p
    -rw-r--r--  4.5 unx   557089 bx defN 07-Jan-09 09:41 Firmware/embeddedaudioresources/image4/t485-boot-chime.im4p
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/isp_bni/
    -rw-r--r--  4.5 unx 12564313 bx defN 07-Jan-09 09:41 Firmware/isp_bni/adc-pallas-j129.im4p
    -rw-r--r--  4.5 unx 10178137 bx defN 07-Jan-09 09:41 Firmware/isp_bni/adc-petra-t485.im4p
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/pmp/
    -rw-r--r--  4.5 unx   380953 bx defN 07-Jan-09 09:41 Firmware/pmp/t8103pmp.im4p
    -rw-r--r--  4.5 unx   847748 bx defN 07-Jan-09 09:41 Firmware/rans.t8103.release.im4p
    -rw-r--r--  4.5 unx   152017 bx defN 07-Jan-09 09:41 Firmware/t8103ciofw.im4p
    -rw-r--r--  4.5 unx    10567 bx defN 07-Jan-09 09:41 Firmware/t8103tmufw.im4p
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/usr/
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/usr/local/
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/usr/standalone/
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 Firmware/usr/standalone/i386/
    -rw-r--r--  4.5 unx   645688 bx defN 07-Jan-09 09:41 Firmware/usr/standalone/i386/apfs.efi
    -rw-r--r--  4.5 unx     4114 bx defN 07-Jan-09 09:41 PlatformSupport.plist
    -r--r--r--  4.5 unx     3047 bx defN 07-Jan-09 09:41 Restore.plist
    -r--r--r--  4.5 unx      358 bx defN 07-Jan-09 09:41 RestoreVersion.plist
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 System/
    -r--r--r--  4.5 unx      528 bx defN 07-Jan-09 09:41 SystemVersion.plist
    -rw-r--r--  4.5 unx 20692697 bx defN 07-Jan-09 09:41 kernelcache.release.j273
    -rw-r--r--  4.5 unx 23619527 bx defN 07-Jan-09 09:41 kernelcache.release.mac13g
    -rw-r--r--  4.5 unx 20494459 bx defN 07-Jan-09 09:41 kernelcache.release.t485
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 usr/
    drwxr-xr-x  4.5 unx    0 bx stor 07-Jan-09 09:41 usr/standalone/
    -rw-r--r--  4.5 unx    11254 bx defN 07-Jan-09 09:41 usr/standalone/bootcaches.plist
    585 files, 14182379215 bytes uncompressed, 13610064352 bytes compressed:  4.0%
```
</details>

## Mac OS Technology in Other Products
### AIX for Apple Network Servers v4.1.4.1
Apple briefly delivered a range of server systems, derived from PowerPC Macintosh hardware, with firmware designed to boot a modified version of Apple's AIX operating system, containing additional packages derived from Mac OS 7.0-7.1:

```
apple.appletalk
apple.msg.Ca_ES
apple.msg.Es_ES
apple.msg.Ja_JP
apple.msg.Sv_SE
apple.msg.cs_CZ
apple.msg.es_ES
apple.msg.it_IT
apple.msg.nl_BE
apple.msg.ru_RU
apple.msg.zh_TW
apple.bos
apple.msg.De_DE
apple.msg.Fr_FR
apple.msg.Nl_BE
apple.msg.ZH_CN
apple.msg.de_DE
apple.msg.fr_FR
apple.msg.ja_JP  apple.msg.no_NO  apple.msg.sv_SE  apple.remoteutils
apple.bos.rte
apple.msg.En_US
apple.msg.It_IT
apple.msg.No_NO
apple.msg.ca_ES
apple.msg.en_US
apple.msg.hu_HU
apple.msg.ko_KR
apple.msg.pl_PL
apple.msg.zh_CN
```

The `apple.remoteutils` package, in particular, contains header files from Mac OS 7.0-7.0.1. It also contains [OSF DCE Version 1.1](http://www.opengroup.org/dce/mall/free_dce.htm), that was likely derived from [OSF/1 Release 1.0](https://vetusware.com/download/OSF1%20Source%20Code%201.0/?id=13476)-1.2. 

## Contributions from Other OSes

### 4.3BSD - Mac OS 9.2.2
The ISO contains the string:

`
             4.3BSD-Tahoe or later system, this may be academic since the nor-
     bug in the distributed version of 4.3 BSD). Note that you have to guess
     4.[23] BSD network code (and its derivatives):  4.x (x &lt;= 3) sends an un-
`
Which can only be found, elsewhere, in https://www.freebsd.org/cgi/man.cgi?query=traceroute&apropos=0&sektion=0&manpath=4.4BSD%20Lite2&arch=default&format=html

This seems to be part of a network configuration, or testing utility, that includes a port of `traceroute`:

```
tyson@LAPTOP-DLKF0EOO:~/MacOS/Apple Mac OS 9.2.2$ strings Apple\ MacOS\ 9.2.2.iso  | grep traceroute
traceroute_man_page.html
traceroute_man_page.html
Y|YtYl,YTtraceroute
traceroute
/WhatRoute - A Macintosh variant of 'traceroute'
                being processed. For example - if a traceroute command is taking
                traceroute - find the path to a remote host
                traceroute host
                traceroute is used to determine the path taken through a network
iWhatRoute is (amongst other things) a freeware version of the  UN*X traceroute command.
WhatRoute owes its existence to the work by Van Jacobsen, Steve Deering and others who invented the UNIX traceroute command.
Valid commands are"Usage: traceroute [ -n ] host_name
         <P>Sound the bell when a traceroute finishes
         <P>Uses ICMP for traceroute if diabled
   <TITLE>traceroute man page</TITLE>
     traceroute - print the route packets take to network host
     traceroute [-m max_ttl] [-n] [-p port] [-q nqueries] [-r] [-s src_addr]
     [yak 71]% traceroute nis.nsf.net.
     traceroute to nis.nsf.net (35.1.1.48), 30 hops max, 56 byte packet
     [yak 72]% traceroute allspice.lcs.mit.edu.
     traceroute to allspice.lcs.mit.edu (18.26.0.115), 30 hops max
     probes result in some kind of unreachable, traceroute will give up and
     traceroute during normal operations or from automated scripts.
Deering and others who invented the UNIX traceroute command.</P>
machine you should read the man page that accompanies 'traceroute'.
log into your Macintosh from a remote machine and execute traceroute,
<B>traceroute://a.b.c/</B></P>
<P>In the traceroute algorithm (as implemented by WhatRoute) a UDP
ICMP traceroute probes - maybe useful for getting out through a
Settable UDP Port for traceroute probes<BR>
The geographical database has moved to different server and uses a different protocol than was used by earlier versions of WhatRoute. If you have difficulty in seeing a plot of your traceroute results, check that you have the Geography Server set to netgeo.caida.org in the 'Tree & Map' Options panel.
There is currently a problem in performing traceroutes and pings via an AirPort hub. This seems to be a problem with the AirPort and Apple have been advised.
```

A version of TCPDump also seems to be included:

```
tyson@LAPTOP-DLKF0EOO:~/MacOS/Apple Mac OS 9.2.2$ strings Apple\ MacOS\ 9.2.2.iso  | grep tcpdump
.set_tcpdump_options
The Monitor function is port of the UNIX tcpdump command. As required by their license, please note the following
WhatRoute </B>includes a port of the UNIX tcpdump command to monitor
LAN monitor - port of the Unix tcpdump command<BR>
<P>These are the settings used by the UNIX tcpdump command and are
For further details on this command, please refer to the tcpdump man
```

The NetScape LDAP library, included with this version of Mac OS 9 also comes with some NPL Open Source headers, to meet the requirements of the licence. It appears to be based on http://www.umich.edu/~dirsvcs/ldap/ldap.html, and/or https://www.openldap.org/, which is still provided, as part of Mac OS X.

### A/UX 3.0.0
Whilst Mac OS X (and NeXTSTEP/OPENSTEP/Rhapsody) are incompatible codebases, some code from A/UX was added, to the AppleTalk protocol stack implementation, in early releases. Additionally, some file system, and networking components (including BIND) from 4.3BSD, 4.2BSD, and 4.1BSD are shipped with this release of A/UX, as is a modified version of Mac OS 7.0.1. It also contains technology from USG UNIX 6.0/UNIX System V Release 3.2.

### FreeBSD

Running `strings | grep FreeBSD` against the files in the top level directory, of the unpacked MacOS 11.0.1 IPSW, and using `uniq`, as a filter, we receive the following:

```
FreeBSD81
$FreeBSD: src/lib
$FreeBSD$
# $FreeBSD$
$FreeBSD: src/etc/2#
$FreeBSD: src/lib
FreeBSD
FreeBSD_k
k@$FreeBSD$
Z@$FreeBSD: src/bin/
$FreeBSD: src/bin/
$FreeBSD: src/bin/cp/utils.c,v 
k@$FreeBSD
t@$FreeBSD: src/bin/dd/position.c,v 1.20 2002/
$FreeBSD: src/bin/df
k@$FreeBSD: src/bin/
$FreeBSD: src/bin/ed/buf.c,v 1.22 2002/06/30 05:13:53 obrien Exp $
k@$FreeBSD: src/bin/(F0	
k@$FreeBSD$
t@$FreeBSD: src/bin/l
t@$FreeBSD: src/bin/ls/cmp.c,v 1.12 2002/06/30 05:13:54 obrien Exp $
$FreeBSD: src/bin/
$FreeBSD: src/bin/mv
1f@$FreeBSD: src/bin/ps/fmt.c,v 1.34 2004/06/22 02:18:29 gad Exp $
k@$FreeBSD: src/bin/
$FreeBSD: src/bin/rm
$FreeBSD: src/bin/
k@$FreeBSD: src/bin/
f@$FreeBSD: src/bin/
k@$FreeBSD$
$FreeBSD: src/bin/rm
$tI(knN$FreeBSD: src/sbin/
Z@$FreeBSD: src
t@$FreeBSD: src/bin/ F(
t@$FreeBSD: src
Z@$FreeBSD: src
$FreeBSD: src
Z@$FreeBSD: src
# $FreeBSD: src/usr.bin/alias/generic.sh,v 1.2 2005/10/24 22:32:19 cperciva Exp $
k@$FreeBSD: src
f@$FreeBSD: src
Z@$FreeBSD: src
k@$FreeBSD: src
Z@$FreeBSD: src
$FreeBSD: src
Z@$FreeBSD: src
$FreeBSD
Z@$FreeBSD: src
t@$FreeBSD: src
$FreeBSD$8
t@$FreeBSD: src
$FreeBSD: src
Z@$FreeBSD: src
$FreeBSD: src
A$FreeBSD: src/sbin/gpt/add.c,v 1.15.2.1.6.1 2010/02/10 00:26:20 kensmith Exp $
# $FreeBSD: src/usr.bin/locate/locate/locate.rc,v 1.9 2005/08/22 08:22:48 cperciva Exp $
# $FreeBSD: src/usr.bin/alias/generic.sh,v 1.2 2005/10/24 22:32:19 cperciva Exp $
# $FreeBSD: src/usr.bin/gzip/zforce,v 1.1 2007/01/26 10:19:07 delphij Exp $
# $FreeBSD: src/usr.bin/locate/locate/locate.rc,v 1.9 2005/08/22 08:22:48 cperciva Exp $
# $FreeBSD: src/usr.bin/alias/generic.sh,v 1.2 2005/10/24 22:32:19 cperciva Exp $
# $FreeBSD: src/usr.bin/gzip/zforce,v 1.1 2007/01/26 10:19:07 delphij Exp $
# $FreeBSD: src/usr.bin/locate/locate/locate.rc,v 1.9 2005/08/22 08:22:48 cperciva Exp $
# $FreeBSD: src/usr.bin/alias/generic.sh,v 1.2 2005/10/24 22:32:19 cperciva Exp $
# $FreeBSD: src/usr.bin/gzip/zforce,v 1.1 2007/01/26 10:19:07 delphij Exp $
FreeBSD Data
FreeBSD Swap
FreeBSD UFS
FreeBSD UFS2
FreeBSD Vinum
```
Judging from the [release timeline](https://en.wikipedia.org/wiki/FreeBSD_version_history), on Wikipedia, GPT support was introduced into FreeBSD, gradually, between 6.4, and 8.1, where `src/sbin/gpt/add.c` was forked from, and the oldest file (`src/bin/dd/position.c`), was likely updated, between FreeBSD 4.5-4.6. Some other files, were likely updated, between 5.4-6.0.

UNIX Version 7? https://www.tuhs.org/Archive/Distributions/Research/Keith_Bostic_v7/ - PWB/UNIX shell

### NetBSD

As with FreeBSD, portions of NetBSD can be found, by examining the strings, in the top-level files:
```
$NetBSD: 
NetBSD
$NetBSD$
M@$NetBSD: getm
 Copyright (c) 1998 The NetBSD Foun
$NetBSD: 
 Copyright (c) 1999 The NetBSD Foun
$NetBSD: 
$NetBSD: 
$NetBSD: 
	$NetBSD: 
 *	$NetBSD: getopt,v 1.5 1997/11/01 06:23:38 lukem Exp $
0.\"	$NetBSD: man.template,v 1.2 1997/03/25 07:20:00 mikel Exp $
.\"	$NetBSD: man.template,v 1.2 1997/03/25 07:20:00 mikel Exp $
1.\"	$NetBSD: mdoc.template,v 1.2 1997/03/25 07:20:01 mikel Exp $
# $NetBSD: zforce,v 1.2 2003/12/28 12:43:43 wiz Exp $
# $NetBSD: zforce,v 1.2 2003/12/28 12:43:43 wiz Exp $
# $NetBSD: zforce,v 1.2 2003/12/28 12:43:43 wiz Exp $
NetBSD
```

We can obtain archives, containing binary, and source components, from NetBSD 1.4.1, and unpack them, without necessarily having to install a full copy of the operating system, to examine strings, and copyright headers.

The kernel image, for 32-bit x86 systems is in a format, unsupported by MacOS:
```
tyson@LAPTOP-DLKF0EOO:~/MacOS/NetBSD141$ file netbsd
netbsd: a.out NetBSD/i386 demand paged executable not stripped
```

We can search for the embedded strings, in other projects, and components:
```
NetBSD
$NetBSD: ip_auth.c,v 1.11 1999/02/02 19:57:31 cjs Exp $
$NetBSD: ip_fil.c,v 1.34 1999/02/02 19:57:31 cjs Exp $
$NetBSD: fil.c,v 1.27 1999/02/02 19:57:30 cjs Exp $
$NetBSD: ip_nat.c,v 1.25 1999/03/05 07:27:09 mycroft Exp $
$NetBSD: ip_frag.c,v 1.14 1999/02/02 19:57:32 cjs Exp $
$NetBSD: ip_proxy.c,v 1.17 1999/02/02 19:57:32 cjs Exp $
$NetBSD: ip_state.c,v 1.17 1999/02/02 19:57:32 cjs Exp $
WARNING: old BSD partition ID!
$NetBSD: wscons_glue.c,v 1.5 1999/01/18 20:03:59 drochner Exp $
$NetBSD: wsdisplay.c,v 1.22 1999/03/23 15:56:56 drochner Exp $
$NetBSD: wsemulconf.c,v 1.3 1998/06/15 17:10:37 drochner Exp $
$NetBSD: wsemul_dumb.c,v 1.6 1999/01/17 15:44:57 drochner Exp $
$NetBSD: wsevent.c,v 1.3 1999/01/10 00:28:21 augustss Exp $
$NetBSD: wskbd.c,v 1.20 1999/03/27 11:22:23 drochner Exp $
$NetBSD: wsmouse.c,v 1.6 1999/01/10 18:22:14 augustss Exp $
FreeBSD
    The NetBSD Foundation, Inc.  All rights reserved.
NetBSD
@(#)NetBSD 1.4.1 (GENERIC) #1: Tue Aug 10 00:03:09 MEST 1999
NetBSD 1.4.1 (GENERIC) #1: Tue Aug 10 00:03:09 MEST 1999
```

### Solaris/IllumOS
MacOS build 20B29 ships with [DTrace 370.40.1](https://opensource.apple.com/source/dtrace/dtrace-370.40.1/) (although the version cannot be ascertained, from merely examining the strings of the installation images, due to compression), and Apple conveniently provide a `FileOrigins` Tab-Separated Values (TSV) file, which nicely separates the mix of files, from FreeBSD, and Solaris (by way of IllumOS), in this release. 

| Project of Origin                                                   | Number of Files |
|---------------------------------------------------------------------|-------------------|
| IllumOS                                                             | 149               |
| FreeBSD                                                             | 122               |
| FreeBSD   (sys/cddl/contrib/opensolaris/uts/common/sys/ctf_api.h)     | 1                 |
| FreeBSD   (cddl/contrib/opensolaris/common/ctf/ctf_lib.c)             | 1                 |
| IllumOS   (usr/src/tools/ctf/dwarf/common/cmplrs/dwarf_addr_finder.h) | 1                 |
| FreeBSD   (cddl/contrib/opensolaris/lib/libctf/common/libctf.h)       | 1                 |
| FreeBSD   (sys/cddl/contrib/opensolaris/uts/common/sys/ctf.h)         | 1                 |
| Total Files                                                         | 276               |

Importing this into Microsoft Excel, and generating a PivotTable, we can establish that the majority of the files were sourced from the IllumOS repository, with the remaining majority being sourced from FreeBSD - however, some were clearly bifurcated from either project's repository, for technical reasons (FreeBSD [revision 322773](https://svnweb.freebsd.org/base?view=revision&revision=322773) is called out, in at least one file, as a bug fix). Minor alterations, for formatting/style have been made, for this document. 

DTrace, itself was first imported in Mac OS X 10.5 (build 9A581, project version `dtrace-48`), and the `dtrace.plist` file calls out `on-src-20060828`, from the defunct OpenSolaris Website, as a source of DTrace source code. Whilst the 28/06/2006 release archive no longer seems to be available, the [initial public commit](https://github.com/illumos/illumos-gate/tree/7c478bd95313f5f23a4c958a745db2134aa03244) that lead to the launch of OpenSolaris is still present, in the IllumOS repository, therefore, it is possible to roughly determine the corresponding OpenSolaris release. (A list of ONNV - https://github.com/oetiker/illumos-omnios/blob/master/.hgtags)

For build 9A581, new contributions from Apple are listed as being from `/dev/null`, and code from `on-src-20060828` has mappings between the original Solaris codebase file paths, and Apple's Darwin codebase file paths, in the `FileOrigins` file.

Versions of ZFS have also been shipped, briefly, as part of Mac OS X 10.5-10.6, although the corresponding packages have mostly been removed from Apple's Website, except for [`zfs-59`](https://opensource.apple.com/source/zfs/zfs-59/). However, they have been mirrored, at the old [MacZFS project](https://code.google.com/archive/p/maczfs), along with a repository that contains history from the initial release of OpenSolaris, munged with Apple's changes. 

Portions of this ZFS code are derived from 4.3BSD, by way of Solaris.

### MkLinux
Based on https://www.funet.fi/index/mach/osfmach3/, http://ftp.mklinux.org/pub/mklinux-pre-R1/ppc/linuxppc-install/BootX%201.2/Sources/src/common/boot.c, BootX is same, in OSX?, https://macintoshgarden.org/apps/mklinux, https://archive.org/details/ioslogo 