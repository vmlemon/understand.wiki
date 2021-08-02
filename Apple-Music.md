# Introduction
## Client Versions
* 1.1.6.32 - bundled with MacOS 11.5, introduces Dolby Atmos, and ```MOVPKG```-encapsulated ALAC, for "Lossless" streaming/offline-listening
* 1.1.5 - bundled with MacOS 11.3.1

# File Formats
## ALAC (```MOVPKG``` Container)
Seems to be a derivative of HLS, adapted for on-disk storage of downloaded music contents. 

The structure of a typical ```MOVPKG``` package looks like this:
<pre>
root@Tysons-MacBook-Air ~ # tree Music/Music/Media.localized/Apple\ Music/Hideaki\ Tokunaga/Baton/09\ Okitegami.movpkg
Music/Music/Media.localized/Apple\ Music/Hideaki\ Tokunaga/Baton/09\ Okitegami.movpkg
├── 0-AGMVOX4WMV52D7AZFW6ZKHVXAEFUDJ4B-0
│   ├── StreamInfoBoot.xml
│   └── StreamInfoRoot.xml
├── 0-ZLT57PUJ242MAUUVXJW5DHH5PPKMQ6GA-0
│   ├── 0-ZLT57PUJ242MAUUVXJW5DHH5PPKMQ6GA-0.m3u8
│   ├── StreamInfoBoot.xml
│   ├── StreamInfoRoot.xml
│   ├── [0]_[1037]_[14.9537].frag
│   ├── [104.676]_[13018420]_[14.9537].frag
│   ├── [119.629]_[14973678]_[14.9537].frag
│   ├── [134.583]_[16918710]_[14.9537].frag
│   ├── [14.9536]_[1812005]_[14.9537].frag
│   ├── [149.536]_[18859480]_[14.9537].frag
│   ├── [164.49]_[20806391]_[14.9537].frag
│   ├── [179.444]_[22741624]_[14.9537].frag
│   ├── [194.397]_[24721247]_[14.9537].frag
│   ├── [209.351]_[26653433]_[14.9537].frag
│   ├── [224.305]_[28605748]_[14.9537].frag
│   ├── [239.258]_[30496410]_[14.9537].frag
│   ├── [254.212]_[32339477]_[14.9537].frag
│   ├── [269.166]_[34268057]_[14.9537].frag
│   ├── [284.119]_[36248600]_[14.9537].frag
│   ├── [29.9073]_[3585217]_[14.9537].frag
│   ├── [299.073]_[38224386]_[14.9537].frag
│   ├── [314.027]_[40217082]_[14.9537].frag
│   ├── [328.98]_[42149548]_[14.9537].frag
│   ├── [343.934]_[44090363]_[14.9537].frag
│   ├── [358.888]_[46007407]_[14.9537].frag
│   ├── [373.841]_[47819356]_[3.54541].frag
│   ├── [44.861]_[5420400]_[14.9537].frag
│   ├── [4M3MG5HA4DH6ZD5VUQIOM5LDS32BHVXB]_[0].initfrag
│   ├── [59.8146]_[7344882]_[14.9537].frag
│   ├── [74.7682]_[9246395]_[14.9537].frag
│   └── [89.7219]_[11105545]_[14.9537].frag
├── Data
│   ├── Playlist-master.m3u8-53F2C148-B59E-4745-A68C-7FEBCEFAB548.data
│   └── Playlist-master.m3u8-53F2C148-B59E-4745-A68C-7FEBCEFAB548.descriptor
├── boot.xml
└── root.xml

3 directories, 36 files
</pre>

The MacOS Finder reports these packages as of type "```HLS Media```", and can render album art, as a custom icon. It is unknown how this is populated, since the generic icon that appears in ```Get Info``` is that of an Apple TV-specific document, and no resource fork data is associated:
<pre>
tyson@Tysons-MacBook-Air ~ % xattr -l /Users/tyson/Music/Music/Media.localized/Apple\ Music/Anoraak\,\ LUXXURY\ \&\ Lauren\ Turk/Fire\ Inside\ -\ EP/01\ Fire\ Inside.movpkg 
com.apple.FinderInfo:
00000000  00 00 00 00 00 00 00 00 20 10 00 00 00 00 00 00  |........ .......|
00000010  00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  |................|
00000020
com.apple.metadata:com_apple_backup_excludeItem:
00000000  62 70 6C 69 73 74 30 30 5F 10 11 63 6F 6D 2E 61  |bplist00_..com.a|
00000010  70 70 6C 65 2E 62 61 63 6B 75 70 64 08 00 00 00  |pple.backupd....|
00000020  00 00 00 01 01 00 00 00 00 00 00 00 01 00 00 00  |................|
00000030  00 00 00 00 00 00 00 00 00 00 00 00 1C           |.............|
0000003d
com.apple.quarantine: 0082;00000000;com.apple.Music;
</pre> 


### Technical Parameters (Bitrates/Bit Depths/Sample Rates)
* Lossless (```Lossless Audio```)
1. 24-bit, 44.1kHz (common)
2. 16-bit, 44.1kHz (most common, equivalent to Compact Disc Digital Audio quality)

* Hi-Res Lossless
1. 24-bit, 96kHz (uncommon)

* AAC Audio
1. ```Purchased AAC audio file``` - typically 256 kbps, 44.100 kHz; serialised with the purchasing customer's name, as it appears on their payment card, in an iTunes-proprietary MPEG-4 atom
2. ```Apple Music AAC audio file``` - typically 256 kbps, 44.100 kHz, Low Complexity Profile (AAC-LC); will be encapsulated with FairPlay v2 DRM, when downloaded
