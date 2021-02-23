## Introduction
The Lenovo ChromeBook Duet is based on the MediaTek [Helio P60T](https://www.mediatek.com/products/smartphones/mediatek-helio-p60) ARM SoC (contains 8 usable cores, and an ARM Mali-family GPU, but not a cellular baseband, unlike its P60 sibling), and the "Kukui" board reference platform, which is shared by several other ChromeBooks from Lenovo. It has received several ChromeOS [updates](https://cros-updates-serving.appspot.com/), since its initial release.

The Duet is sold in several model variants (64GB, or 128GB non-replaceable eMMC, and regional SKUs, for different keyboard layouts), but always with 4GB of non-replaceable RAM, and a stylus is not included, although support for USI styluses is claimed, and generic capacitive styluses with rubberised tips are usable. Wacom PEnabled styluses will not function with the Duet, even as a generic replacement for a finger.

## USB-C
The Duet is compatible with USB Human Interface Devices (keyboard, and mice), USB Mass Storage devices, USB-C hubs, that feature DisplayPort Alternate Mode, and some RealTek Ethernet chipsets, via USB CDC Ethernet emulation. It does not support passive analogue audio dongles, like the TeraTec Connect C50, either directly, or through a USB-C hub.

PlayStation 3 clone controllers can be used, with the [HTML5 API Tester](https://gamepad-tester.com/) page, via USB, but Crostini will not allow passing them through, to virtualised Linux applications, and Bluetooth pairing is non-functional. 

PPSSPP, under the Android VM will identify these controllers, and allow using them for gameplay, and menu navigation, although input mapping seems to be unreliable (the on-screen joypad emulator widgets will change state, but only some presses will be passed through to the game engine), unless the controller buttons are manually remapped, in the Settings menu.

The Duet supports USB Power Delivery, and will report device connection events, in `dmesg`:
```
[127390.882856] PDLOG 2021/02/19 23:00:05.413 P0 SNK (not charging) Charger ??? 5000mV max 5000mV / 500mA
[127390.883179] PDLOG 2021/02/19 23:00:05.567 P0 SNK (not charging) Charger ??? 5000mV max 5000mV / 500mA
[127390.883635] PDLOG 2021/02/19 23:00:06.230 P0 SNK Charger ??? 975mV max 5000mV / 500mA
[127390.884090] PDLOG 2021/02/19 23:00:06.562 P0 SNK Charger ??? 4750mV max 5000mV / 2165mA
```
For example, with the supplied Lenovo 5C-42 AC adaptor, and a Samsung EP-TA200 AC adaptor:
```
[127882.402198] PDLOG 2021/02/19 23:08:15.371 P0 SNK (not charging) Charger ??? 5000mV max 5000mV / 500mA
[127882.403747] PDLOG 2021/02/19 23:08:15.988 P0 SNK (not charging) Charger ??? 5000mV max 5000mV / 500mA
[127882.404061] PDLOG 2021/02/19 23:08:16.649 P0 SNK Charger ??? 975mV max 5000mV / 500mA
[127882.404695] PDLOG 2021/02/19 23:08:16.979 P0 SNK Charger ??? 4650mV max 5000mV / 2165mA
[127882.405100] PDLOG 2021/02/19 23:08:37.207 P0 Disconnected
[128420.381080] mt6358-sound mt6358-sound: mt6358_codec_dai_hw_params(), substream->stream 1, rate 48000, number 0
[128420.382161] mt6358-sound mt6358-sound: mt6358_dmic_enable()
[128435.361239] PDLOG 2021/02/19 23:17:59.117 P0 SNK (not charging) Charger ??? 5000mV max 5000mV / 500mA
[128435.361713] PDLOG 2021/02/19 23:17:59.265 P0 SNK (not charging) Charger ??? 5000mV max 5000mV / 500mA
[128435.362174] PDLOG 2021/02/19 23:17:59.926 P0 SNK Charger ??? 950mV max 5000mV / 500mA
[128435.362907] PDLOG 2021/02/19 23:18:00.259 P0 SNK Charger ??? 4775mV max 5000mV / 2165mA
```
USB Power Delivery devices are not listed in the output of `lsusb`.

## `lshw` output (Developer Mode Shell)
```
localhost / # lshw 
localhost                   
    description: Computer
    product: MediaTek krane sku176 board
    width: 4294967295 bits
    capabilities: smp cp15_barrier setend swp
  *-core
       description: Motherboard
       physical id: 0
     *-cpu:0
          description: CPU
          product: cpu-map
          physical id: 0
          bus info: cpu@0
          size: 1131MHz
          capacity: 1989MHz
          capabilities: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid cpufreq
     *-cpu:1
          description: CPU
          product: cpu
          physical id: 1
          bus info: cpu@1
          size: 1131MHz
          capacity: 1989MHz
          capabilities: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid cpufreq
     *-cpu:2
          description: CPU
          product: cpu
          physical id: 2
          bus info: cpu@2
          size: 1131MHz
          capacity: 1989MHz
          capabilities: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid cpufreq
     *-cpu:3
          description: CPU
          product: cpu
          physical id: 3
          bus info: cpu@3
          size: 1131MHz
          capacity: 1989MHz
          capabilities: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid cpufreq
     *-cpu:4
          description: CPU
          product: cpu
          physical id: 4
          bus info: cpu@4
          size: 1586MHz
          capacity: 1989MHz
          capabilities: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid cpufreq
     *-cpu:5
          description: CPU
          product: cpu
          physical id: 5
          bus info: cpu@5
          size: 1586MHz
          capacity: 1989MHz
          capabilities: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid cpufreq
     *-cpu:6
          description: CPU
          product: cpu
          physical id: 6
          bus info: cpu@6
          size: 1989MHz
          capacity: 1989MHz
          capabilities: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid cpufreq
     *-cpu:7
          description: CPU
          product: cpu
          physical id: 7
          bus info: cpu@7
          size: 1989MHz
          capacity: 1989MHz
          capabilities: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid cpufreq
     *-cpu:8 DISABLED
          description: CPU
          product: cpu
          physical id: 8
          bus info: cpu@8
     *-cpu:9 DISABLED
          description: CPU
          product: idle-states
          physical id: 9
          bus info: cpu@9
     *-memory
          description: System memory
          physical id: a
          size: 3897MiB
  *-usbhost:0
       product: xHCI Host Controller
       vendor: Linux 4.19.155-10578-g5c9157f34b72 xhci-hcd
       physical id: 1
       bus info: usb@1
       logical name: usb1
       version: 4.19
       capabilities: usb-2.00
       configuration: driver=hub slots=1 speed=480Mbit/s
     *-usb
          description: USB hub
          product: USB2.0 Hub
          vendor: Genesys Logic, Inc.
          physical id: 1
          bus info: usb@1:1
          version: 60.60
          capabilities: usb-2.00
          configuration: driver=hub maxpower=100mA slots=4 speed=480Mbit/s
        *-usb
             description: Keyboard
             product: Hammer
             vendor: Google Inc.
             physical id: 1
             bus info: usb@1:1.1
             version: 1.00
             serial: 2d002d001457415434393720
             capabilities: usb-2.00
             configuration: driver=usbhid maxpower=100mA speed=12Mbit/s
  *-usbhost:1
       product: xHCI Host Controller
       vendor: Linux 4.19.155-10578-g5c9157f34b72 xhci-hcd
       physical id: 2
       bus info: usb@2
       logical name: usb2
       version: 4.19
       capabilities: usb-3.00
       configuration: speed=5000Mbit/s
  *-network:0
       description: Ethernet interface
       physical id: 3
       logical name: vetharc0
       serial: a2:00:87:ff:5d:85
       size: 10Gbit/s
       capabilities: ethernet physical
       configuration: autonegotiation=off broadcast=yes driver=veth driverversion=1.0 duplex=full link=yes multicast=yes port=twisted pair speed=10Gbit/s
  *-network:1
       description: Wireless interface
       physical id: 4
       logical name: wlan0
       serial: d8:12:65:38:aa:3b
       capabilities: ethernet physical wireless
       configuration: broadcast=yes driver=ath10k_sdio driverversion=4.19.155-10578-g5c9157f34b72 firmware=WLAN.RMH.4.4.1-00077 ip=192.168.43.219 link=yes multicast=yes wireless=IEEE 802.11
  *-network:2
       description: Ethernet interface
       physical id: 5
       logical name: arc_wlan0
       serial: fa:93:35:ff:a6:05
       capabilities: ethernet physical
       configuration: broadcast=yes driver=bridge driverversion=2.3 firmware=N/A ip=100.115.92.13 link=yes multicast=yes
  *-network:3
       description: Ethernet interface
       physical id: 6
       logical name: vethwlan0
       serial: fa:93:35:ff:a6:05
       size: 10Gbit/s
       capabilities: ethernet physical
       configuration: autonegotiation=off broadcast=yes driver=veth driverversion=1.0 duplex=full link=yes multicast=yes port=twisted pair speed=10Gbit/s
  *-network:4
       description: Ethernet interface
       physical id: 7
       logical name: vmtap0
       serial: 5a:05:29:d8:8d:42
       size: 10Mbit/s
       capabilities: ethernet physical
       configuration: autonegotiation=off broadcast=yes driver=tun driverversion=1.6 duplex=full ip=100.115.92.25 link=yes multicast=yes port=twisted pair speed=10Mbit/s
  *-network:5
       description: Ethernet interface
       physical id: 8
       logical name: arcbr0
       serial: a2:00:87:ff:5d:85
       capabilities: ethernet physical
       configuration: broadcast=yes driver=bridge driverversion=2.3 firmware=N/A ip=100.115.92.1 link=yes multicast=yes
```
## `lsusb -v` output (Keyboard Accessory, and Advent USB-C hub, with DisplayPort Alternative Mode Support)
```
bash-5.1$ sudo lsusb
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 008: ID 2109:0102  
Bus 001 Device 007: ID 05e3:0749 Genesys Logic, Inc. 
Bus 001 Device 006: ID 2109:2817  
Bus 001 Device 005: ID 0bda:8153 Realtek Semiconductor Corp. 
Bus 001 Device 004: ID 2109:2817  
Bus 001 Device 003: ID 18d1:503c Google Inc. 
Bus 001 Device 002: ID 05e3:0610 Genesys Logic, Inc. 4-port hub
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
bash-5.1$ sudo lsusb -v

Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               3.00
  bDeviceClass            9 Hub
  bDeviceSubClass         0 Unused
  bDeviceProtocol         3 
  bMaxPacketSize0         9
  idVendor           0x1d6b Linux Foundation
  idProduct          0x0003 3.0 root hub
  bcdDevice            4.19
  iManufacturer           3 Linux 4.19.155-10581-g8bdb5ed8e80c xhci-hcd
  iProduct                2 xHCI Host Controller
  iSerial                 1 11200000.xhci
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength           31
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xe0
      Self Powered
      Remote Wakeup
    MaxPower                0mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      0 Full speed (or root) hub
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0004  1x 4 bytes
        bInterval              12
        bMaxBurst               0
Hub Descriptor:
  bLength              12
  bDescriptorType      42
  nNbrPorts             0
  wHubCharacteristic 0x0009
    Per-port power switching
    Per-port overcurrent protection
  bPwrOn2PwrGood       10 * 2 milli seconds
  bHubContrCurrent      0 milli Ampere
  bHubDecLat          0.0 micro seconds
  wHubDelay             0 nano seconds
  DeviceRemovable    0x00
 Hub Port Status:
Binary Object Store Descriptor:
  bLength                 5
  bDescriptorType        15
  wTotalLength           15
  bNumDeviceCaps          1
  SuperSpeed USB Device Capability:
    bLength                10
    bDescriptorType        16
    bDevCapabilityType      3
    bmAttributes         0x00
    wSpeedsSupported   0x0008
      Device can operate at SuperSpeed (5Gbps)
    bFunctionalitySupport   3
      Lowest fully-functional device speed is SuperSpeed (5Gbps)
    bU1DevExitLat           0 micro seconds
    bU2DevExitLat           0 micro seconds
Device Status:     0x0001
  Self Powered

Bus 001 Device 008: ID 2109:0102  
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.01
  bDeviceClass           17 
  bDeviceSubClass         0 
  bDeviceProtocol         0 
  bMaxPacketSize0        64
  idVendor           0x2109 
  idProduct          0x0102 
  bcdDevice            7.03
  iManufacturer           1 VIA Technologies Inc.         
  iProduct                2 USB 2.0 BILLBOARD             
  iSerial                 3 0000000000000001
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength           18
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          4 http://help.vesa.org/dp-usb-type-c/
    bmAttributes         0x80
      (Bus Powered)
    MaxPower              500mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           0
      bInterfaceClass        17 
      bInterfaceSubClass      0 
      bInterfaceProtocol      0 
      iInterface              4 http://help.vesa.org/dp-usb-type-c/
Binary Object Store Descriptor:
  bLength                 5
  bDescriptorType        15
  wTotalLength           73
  bNumDeviceCaps          2
  Container ID Device Capability:
    bLength                20
    bDescriptorType        16
    bDevCapabilityType      4
    bReserved               0
    ContainerID             {00000000-0000-0000-0000-000000000000}
  Billboard Capability:
    bLength                    48
    bDescriptorType            16
    bDevCapabilityType         13
    iAddtionalInfoURL           4 http://help.vesa.org/dp-usb-type-c/
    bNumberOfAlternateModes     1
    bPreferredAlternateMode     0
    VCONN Power                 1 1.5W
    bmConfigured                03 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
    bcdVersion               1.10
    bAdditionalFailureInfo      0
    bReserved                   0
    Alternate Modes supported by Device Container:
    Alternate Mode 0 : Alternate Mode configuration successful
      wSVID[0]                    0xFF01
      bAlternateMode[0]           1
      iAlternateModeString[0]     4 http://help.vesa.org/dp-usb-type-c/
Device Status:     0x0000
  (Bus Powered)

Bus 001 Device 007: ID 05e3:0749 Genesys Logic, Inc. 
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.10
  bDeviceClass            0 (Defined at Interface level)
  bDeviceSubClass         0 
  bDeviceProtocol         0 
  bMaxPacketSize0        64
  idVendor           0x05e3 Genesys Logic, Inc.
  idProduct          0x0749 
  bcdDevice           15.35
  iManufacturer           3 Generic
  iProduct                4 USB3.0 Card Reader
  iSerial                 5 000000001535
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength           32
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0x80
      (Bus Powered)
    MaxPower              500mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           2
      bInterfaceClass         8 Mass Storage
      bInterfaceSubClass      6 SCSI
      bInterfaceProtocol     80 Bulk-Only
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0200  1x 512 bytes
        bInterval               0
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x02  EP 2 OUT
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0200  1x 512 bytes
        bInterval               0
Binary Object Store Descriptor:
  bLength                 5
  bDescriptorType        15
  wTotalLength           22
  bNumDeviceCaps          2
  USB 2.0 Extension Device Capability:
    bLength                 7
    bDescriptorType        16
    bDevCapabilityType      2
    bmAttributes   0x00000f0e
      Link Power Management (LPM) Supported
  SuperSpeed USB Device Capability:
    bLength                10
    bDescriptorType        16
    bDevCapabilityType      3
    bmAttributes         0x00
    wSpeedsSupported   0x000e
      Device can operate at Full Speed (12Mbps)
      Device can operate at High Speed (480Mbps)
      Device can operate at SuperSpeed (5Gbps)
    bFunctionalitySupport   1
      Lowest fully-functional device speed is Full Speed (12Mbps)
    bU1DevExitLat          10 micro seconds
    bU2DevExitLat        2047 micro seconds
Device Status:     0x0000
  (Bus Powered)

Bus 001 Device 006: ID 2109:2817  
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.10
  bDeviceClass            9 Hub
  bDeviceSubClass         0 Unused
  bDeviceProtocol         2 TT per port
  bMaxPacketSize0        64
  idVendor           0x2109 
  idProduct          0x2817 
  bcdDevice            2.13
  iManufacturer           1 VIA Labs, Inc.         
  iProduct                2 USB2.0 Hub             
  iSerial                 0 
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength           41
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xe0
      Self Powered
      Remote Wakeup
    MaxPower                0mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      1 Single TT
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0001  1x 1 bytes
        bInterval              12
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       1
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      2 TT per port
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0001  1x 1 bytes
        bInterval              12
Hub Descriptor:
  bLength               9
  bDescriptorType      41
  nNbrPorts             4
  wHubCharacteristic 0x00e9
    Per-port power switching
    Per-port overcurrent protection
    TT think time 32 FS bits
    Port indicators
  bPwrOn2PwrGood      175 * 2 milli seconds
  bHubContrCurrent    100 milli Ampere
  DeviceRemovable    0x00
  PortPwrCtrlMask    0xff
 Hub Port Status:
   Port 1: 0000.0100 power
   Port 2: 0000.0503 highspeed power enable connect
   Port 3: 0000.0503 highspeed power enable connect
   Port 4: 0000.0100 power
Binary Object Store Descriptor:
  bLength                 5
  bDescriptorType        15
  wTotalLength           42
  bNumDeviceCaps          3
  USB 2.0 Extension Device Capability:
    bLength                 7
    bDescriptorType        16
    bDevCapabilityType      2
    bmAttributes   0x00000006
      Link Power Management (LPM) Supported
  SuperSpeed USB Device Capability:
    bLength                10
    bDescriptorType        16
    bDevCapabilityType      3
    bmAttributes         0x00
    wSpeedsSupported   0x000e
      Device can operate at Full Speed (12Mbps)
      Device can operate at High Speed (480Mbps)
      Device can operate at SuperSpeed (5Gbps)
    bFunctionalitySupport   1
      Lowest fully-functional device speed is Full Speed (12Mbps)
    bU1DevExitLat           4 micro seconds
    bU2DevExitLat         231 micro seconds
  Container ID Device Capability:
    bLength                20
    bDescriptorType        16
    bDevCapabilityType      4
    bReserved               0
    ContainerID             {30eef35c-07d5-2549-b001-802d79434c30}
Device Status:     0x0001
  Self Powered

Bus 001 Device 005: ID 0bda:8153 Realtek Semiconductor Corp. 
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.10
  bDeviceClass            0 (Defined at Interface level)
  bDeviceSubClass         0 
  bDeviceProtocol         0 
  bMaxPacketSize0        64
  idVendor           0x0bda Realtek Semiconductor Corp.
  idProduct          0x8153 
  bcdDevice           30.00
  iManufacturer           1 Realtek
  iProduct                2 USB 10/100/1000 LAN
  iSerial                 6 000000001
  bNumConfigurations      2
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength           39
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xa0
      (Bus Powered)
      Remote Wakeup
    MaxPower              350mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           3
      bInterfaceClass       255 Vendor Specific Class
      bInterfaceSubClass    255 Vendor Specific Subclass
      bInterfaceProtocol      0 
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0200  1x 512 bytes
        bInterval               0
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x02  EP 2 OUT
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0200  1x 512 bytes
        bInterval               0
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x83  EP 3 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0002  1x 2 bytes
        bInterval               8
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength           80
    bNumInterfaces          2
    bConfigurationValue     2
    iConfiguration          0 
    bmAttributes         0xa0
      (Bus Powered)
      Remote Wakeup
    MaxPower              350mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         2 Communications
      bInterfaceSubClass      6 Ethernet Networking
      bInterfaceProtocol      0 
      iInterface              5 CDC Communications Control
      CDC Header:
        bcdCDC               1.10
      CDC Union:
        bMasterInterface        0
        bSlaveInterface         1 
      CDC Ethernet:
        iMacAddress                      3 00E04C35F05C
        bmEthernetStatistics    0x00000000
        wMaxSegmentSize               1514
        wNumberMCFilters            0x0000
        bNumberPowerFilters              0
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x83  EP 3 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0010  1x 16 bytes
        bInterval               8
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       0
      bNumEndpoints           0
      bInterfaceClass        10 CDC Data
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      0 
      iInterface              0 
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       1
      bNumEndpoints           2
      bInterfaceClass        10 CDC Data
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      0 
      iInterface              4 Ethernet Data
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0200  1x 512 bytes
        bInterval               0
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x02  EP 2 OUT
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0200  1x 512 bytes
        bInterval               0
Binary Object Store Descriptor:
  bLength                 5
  bDescriptorType        15
  wTotalLength           22
  bNumDeviceCaps          2
  USB 2.0 Extension Device Capability:
    bLength                 7
    bDescriptorType        16
    bDevCapabilityType      2
    bmAttributes   0x00000006
      Link Power Management (LPM) Supported
  SuperSpeed USB Device Capability:
    bLength                10
    bDescriptorType        16
    bDevCapabilityType      3
    bmAttributes         0x02
      Latency Tolerance Messages (LTM) Supported
    wSpeedsSupported   0x000e
      Device can operate at Full Speed (12Mbps)
      Device can operate at High Speed (480Mbps)
      Device can operate at SuperSpeed (5Gbps)
    bFunctionalitySupport   2
      Lowest fully-functional device speed is High Speed (480Mbps)
    bU1DevExitLat          10 micro seconds
    bU2DevExitLat        2047 micro seconds
Device Status:     0x0000
  (Bus Powered)

Bus 001 Device 004: ID 2109:2817  
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.10
  bDeviceClass            9 Hub
  bDeviceSubClass         0 Unused
  bDeviceProtocol         2 TT per port
  bMaxPacketSize0        64
  idVendor           0x2109 
  idProduct          0x2817 
  bcdDevice            2.13
  iManufacturer           1 VIA Labs, Inc.         
  iProduct                2 USB2.0 Hub             
  iSerial                 0 
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength           41
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xe0
      Self Powered
      Remote Wakeup
    MaxPower                0mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      1 Single TT
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0001  1x 1 bytes
        bInterval              12
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       1
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      2 TT per port
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0001  1x 1 bytes
        bInterval              12
Hub Descriptor:
  bLength               9
  bDescriptorType      41
  nNbrPorts             4
  wHubCharacteristic 0x00e9
    Per-port power switching
    Per-port overcurrent protection
    TT think time 32 FS bits
    Port indicators
  bPwrOn2PwrGood      175 * 2 milli seconds
  bHubContrCurrent    100 milli Ampere
  DeviceRemovable    0x00
  PortPwrCtrlMask    0xff
 Hub Port Status:
   Port 1: 0000.0503 highspeed power enable connect
   Port 2: 0000.0503 highspeed power enable connect
   Port 3: 0000.0100 power
   Port 4: 0000.0100 power
Binary Object Store Descriptor:
  bLength                 5
  bDescriptorType        15
  wTotalLength           42
  bNumDeviceCaps          3
  USB 2.0 Extension Device Capability:
    bLength                 7
    bDescriptorType        16
    bDevCapabilityType      2
    bmAttributes   0x00000006
      Link Power Management (LPM) Supported
  SuperSpeed USB Device Capability:
    bLength                10
    bDescriptorType        16
    bDevCapabilityType      3
    bmAttributes         0x00
    wSpeedsSupported   0x000e
      Device can operate at Full Speed (12Mbps)
      Device can operate at High Speed (480Mbps)
      Device can operate at SuperSpeed (5Gbps)
    bFunctionalitySupport   1
      Lowest fully-functional device speed is Full Speed (12Mbps)
    bU1DevExitLat           4 micro seconds
    bU2DevExitLat         231 micro seconds
  Container ID Device Capability:
    bLength                20
    bDescriptorType        16
    bDevCapabilityType      4
    bReserved               0
    ContainerID             {30eef35c-07d5-2549-b001-802d79434c30}
Device Status:     0x0001
  Self Powered

Bus 001 Device 003: ID 18d1:503c Google Inc. 
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            0 (Defined at Interface level)
  bDeviceSubClass         0 
  bDeviceProtocol         0 
  bMaxPacketSize0        64
  idVendor           0x18d1 Google Inc.
  idProduct          0x503c 
  bcdDevice            1.00
  iManufacturer           1 Google Inc.
  iProduct                2 Hammer
  iSerial                 3 2d002d001457415434393720
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength          105
    bNumInterfaces          4
    bConfigurationValue     1
    iConfiguration          4 RW:masterball_v2.0.2462-32925f316
    bmAttributes         0xa0
      (Bus Powered)
      Remote Wakeup
    MaxPower              100mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         3 Human Interface Device
      bInterfaceSubClass      1 Boot Interface Subclass
      bInterfaceProtocol      1 Keyboard
      iInterface              0 
        HID Device Descriptor:
          bLength                 9
          bDescriptorType        33
          bcdHID               1.00
          bCountryCode            0 Not supported
          bNumDescriptors         1
          bDescriptorType        34 Report
          wDescriptorLength      74
         Report Descriptors: 
           ** UNAVAILABLE **
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x82  EP 2 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0009  1x 9 bytes
        bInterval              16
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       0
      bNumEndpoints           2
      bInterfaceClass       255 Vendor Specific Class
      bInterfaceSubClass     83 
      bInterfaceProtocol    255 
      iInterface              6 Firmware update
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval              10
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x01  EP 1 OUT
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               0
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        2
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         3 Human Interface Device
      bInterfaceSubClass      0 No Subclass
      bInterfaceProtocol      0 None
      iInterface              0 
        HID Device Descriptor:
          bLength                 9
          bDescriptorType        33
          bcdHID               1.00
          bCountryCode            0 Not supported
          bNumDescriptors         1
          bDescriptorType        34 Report
          wDescriptorLength     532
         Report Descriptors: 
           ** UNAVAILABLE **
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x83  EP 3 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x002c  1x 44 bytes
        bInterval               2
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        3
      bAlternateSetting       0
      bNumEndpoints           2
      bInterfaceClass       255 Vendor Specific Class
      bInterfaceSubClass     82 
      bInterfaceProtocol      1 
      iInterface              5 I2C
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x84  EP 4 IN
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval              10
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x04  EP 4 OUT
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               0
Device Status:     0x0000
  (Bus Powered)

Bus 001 Device 002: ID 05e3:0610 Genesys Logic, Inc. 4-port hub
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            9 Hub
  bDeviceSubClass         0 Unused
  bDeviceProtocol         2 TT per port
  bMaxPacketSize0        64
  idVendor           0x05e3 Genesys Logic, Inc.
  idProduct          0x0610 4-port hub
  bcdDevice           60.60
  iManufacturer           0 
  iProduct                1 USB2.0 Hub
  iSerial                 0 
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength           41
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xe0
      Self Powered
      Remote Wakeup
    MaxPower              100mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      1 Single TT
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0001  1x 1 bytes
        bInterval               0
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       1
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      2 TT per port
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0001  1x 1 bytes
        bInterval               0
Hub Descriptor:
  bLength               9
  bDescriptorType      41
  nNbrPorts             4
  wHubCharacteristic 0x00ed
    Per-port power switching
    Compound device
    Per-port overcurrent protection
    TT think time 32 FS bits
    Port indicators
  bPwrOn2PwrGood       50 * 2 milli seconds
  bHubContrCurrent    100 milli Ampere
  DeviceRemovable    0x1c
  PortPwrCtrlMask    0xff
 Hub Port Status:
   Port 1: 0000.0103 power enable connect
   Port 2: 0000.0503 highspeed power enable connect
   Port 3: 0000.0100 power
   Port 4: 0000.0100 power
Device Qualifier (for other device speed):
  bLength                10
  bDescriptorType         6
  bcdUSB               2.00
  bDeviceClass            9 Hub
  bDeviceSubClass         0 Unused
  bDeviceProtocol         0 Full speed (or root) hub
  bMaxPacketSize0        64
  bNumConfigurations      1
Device Status:     0x0001
  Self Powered

Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            9 Hub
  bDeviceSubClass         0 Unused
  bDeviceProtocol         1 Single TT
  bMaxPacketSize0        64
  idVendor           0x1d6b Linux Foundation
  idProduct          0x0002 2.0 root hub
  bcdDevice            4.19
  iManufacturer           3 Linux 4.19.155-10581-g8bdb5ed8e80c xhci-hcd
  iProduct                2 xHCI Host Controller
  iSerial                 1 11200000.xhci
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength           25
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xe0
      Self Powered
      Remote Wakeup
    MaxPower                0mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      0 Full speed (or root) hub
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0004  1x 4 bytes
        bInterval              12
Hub Descriptor:
  bLength               9
  bDescriptorType      41
  nNbrPorts             1
  wHubCharacteristic 0x0009
    Per-port power switching
    Per-port overcurrent protection
    TT think time 8 FS bits
  bPwrOn2PwrGood       10 * 2 milli seconds
  bHubContrCurrent      0 milli Ampere
  DeviceRemovable    0x00
  PortPwrCtrlMask    0xff
 Hub Port Status:
   Port 1: 0000.0503 highspeed power enable connect
Device Status:     0x0001
  Self Powered
```

## `lsusb -v` output (Keyboard Accessory Disconnected)
```
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               3.00
  bDeviceClass            9 Hub
  bDeviceSubClass         0 Unused
  bDeviceProtocol         3 
  bMaxPacketSize0         9
  idVendor           0x1d6b Linux Foundation
  idProduct          0x0003 3.0 root hub
  bcdDevice            4.19
  iManufacturer           3 Linux 4.19.155-10578-g5c9157f34b72 xhci-hcd
  iProduct                2 xHCI Host Controller
  iSerial                 1 11200000.xhci
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength           31
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xe0
      Self Powered
      Remote Wakeup
    MaxPower                0mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      0 Full speed (or root) hub
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0004  1x 4 bytes
        bInterval              12
        bMaxBurst               0
Hub Descriptor:
  bLength              12
  bDescriptorType      42
  nNbrPorts             0
  wHubCharacteristic 0x0009
    Per-port power switching
    Per-port overcurrent protection
  bPwrOn2PwrGood       10 * 2 milli seconds
  bHubContrCurrent      0 milli Ampere
  bHubDecLat          0.0 micro seconds
  wHubDelay             0 nano seconds
  DeviceRemovable    0x00
 Hub Port Status:
Binary Object Store Descriptor:
  bLength                 5
  bDescriptorType        15
  wTotalLength           15
  bNumDeviceCaps          1
  SuperSpeed USB Device Capability:
    bLength                10
    bDescriptorType        16
    bDevCapabilityType      3
    bmAttributes         0x00
    wSpeedsSupported   0x0008
      Device can operate at SuperSpeed (5Gbps)
    bFunctionalitySupport   3
      Lowest fully-functional device speed is SuperSpeed (5Gbps)
    bU1DevExitLat           0 micro seconds
    bU2DevExitLat           0 micro seconds
Device Status:     0x0001
  Self Powered

Bus 001 Device 002: ID 05e3:0610 Genesys Logic, Inc. 4-port hub
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            9 Hub
  bDeviceSubClass         0 Unused
  bDeviceProtocol         2 TT per port
  bMaxPacketSize0        64
  idVendor           0x05e3 Genesys Logic, Inc.
  idProduct          0x0610 4-port hub
  bcdDevice           60.60
  iManufacturer           0 
  iProduct                1 USB2.0 Hub
  iSerial                 0 
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength           41
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xe0
      Self Powered
      Remote Wakeup
    MaxPower              100mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      1 Single TT
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0001  1x 1 bytes
        bInterval               0
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       1
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      2 TT per port
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0001  1x 1 bytes
        bInterval               0
Hub Descriptor:
  bLength               9
  bDescriptorType      41
  nNbrPorts             4
  wHubCharacteristic 0x00ed
    Per-port power switching
    Compound device
    Per-port overcurrent protection
    TT think time 32 FS bits
    Port indicators
  bPwrOn2PwrGood       50 * 2 milli seconds
  bHubContrCurrent    100 milli Ampere
  DeviceRemovable    0x1c
  PortPwrCtrlMask    0xff
 Hub Port Status:
   Port 1: 0000.0100 power
   Port 2: 0000.0100 power
   Port 3: 0000.0100 power
   Port 4: 0000.0100 power
Device Qualifier (for other device speed):
  bLength                10
  bDescriptorType         6
  bcdUSB               2.00
  bDeviceClass            9 Hub
  bDeviceSubClass         0 Unused
  bDeviceProtocol         0 Full speed (or root) hub
  bMaxPacketSize0        64
  bNumConfigurations      1
Device Status:     0x0001
  Self Powered

Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            9 Hub
  bDeviceSubClass         0 Unused
  bDeviceProtocol         1 Single TT
  bMaxPacketSize0        64
  idVendor           0x1d6b Linux Foundation
  idProduct          0x0002 2.0 root hub
  bcdDevice            4.19
  iManufacturer           3 Linux 4.19.155-10578-g5c9157f34b72 xhci-hcd
  iProduct                2 xHCI Host Controller
  iSerial                 1 11200000.xhci
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength           25
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xe0
      Self Powered
      Remote Wakeup
    MaxPower                0mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      0 Full speed (or root) hub
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0004  1x 4 bytes
        bInterval              12
Hub Descriptor:
  bLength               9
  bDescriptorType      41
  nNbrPorts             1
  wHubCharacteristic 0x0009
    Per-port power switching
    Per-port overcurrent protection
    TT think time 8 FS bits
  bPwrOn2PwrGood       10 * 2 milli seconds
  bHubContrCurrent      0 milli Ampere
  DeviceRemovable    0x00
  PortPwrCtrlMask    0xff
 Hub Port Status:
   Port 1: 0000.0507 highspeed power suspend enable connect
Device Status:     0x0001
  Self Powered
```

## `lsusb -v` output (Keyboard Accessory Connected - German Variant)
```
localhost / # lsusb 
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 005: ID 18d1:503c Google Inc. 
Bus 001 Device 002: ID 05e3:0610 Genesys Logic, Inc. 4-port hub
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
localhost / # lsusb -v

Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               3.00
  bDeviceClass            9 Hub
  bDeviceSubClass         0 Unused
  bDeviceProtocol         3 
  bMaxPacketSize0         9
  idVendor           0x1d6b Linux Foundation
  idProduct          0x0003 3.0 root hub
  bcdDevice            4.19
  iManufacturer           3 Linux 4.19.155-10578-g5c9157f34b72 xhci-hcd
  iProduct                2 xHCI Host Controller
  iSerial                 1 11200000.xhci
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength           31
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xe0
      Self Powered
      Remote Wakeup
    MaxPower                0mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      0 Full speed (or root) hub
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0004  1x 4 bytes
        bInterval              12
        bMaxBurst               0
Hub Descriptor:
  bLength              12
  bDescriptorType      42
  nNbrPorts             0
  wHubCharacteristic 0x0009
    Per-port power switching
    Per-port overcurrent protection
  bPwrOn2PwrGood       10 * 2 milli seconds
  bHubContrCurrent      0 milli Ampere
  bHubDecLat          0.0 micro seconds
  wHubDelay             0 nano seconds
  DeviceRemovable    0x00
 Hub Port Status:
Binary Object Store Descriptor:
  bLength                 5
  bDescriptorType        15
  wTotalLength           15
  bNumDeviceCaps          1
  SuperSpeed USB Device Capability:
    bLength                10
    bDescriptorType        16
    bDevCapabilityType      3
    bmAttributes         0x00
    wSpeedsSupported   0x0008
      Device can operate at SuperSpeed (5Gbps)
    bFunctionalitySupport   3
      Lowest fully-functional device speed is SuperSpeed (5Gbps)
    bU1DevExitLat           0 micro seconds
    bU2DevExitLat           0 micro seconds
Device Status:     0x0001
  Self Powered

Bus 001 Device 005: ID 18d1:503c Google Inc. 
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            0 (Defined at Interface level)
  bDeviceSubClass         0 
  bDeviceProtocol         0 
  bMaxPacketSize0        64
  idVendor           0x18d1 Google Inc.
  idProduct          0x503c 
  bcdDevice            1.00
  iManufacturer           1 Google Inc.
  iProduct                2 Hammer
  iSerial                 3 2d002d001457415434393720
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength          105
    bNumInterfaces          4
    bConfigurationValue     1
    iConfiguration          4 RW:masterball_v2.0.2462-32925f316
    bmAttributes         0xa0
      (Bus Powered)
      Remote Wakeup
    MaxPower              100mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         3 Human Interface Device
      bInterfaceSubClass      1 Boot Interface Subclass
      bInterfaceProtocol      1 Keyboard
      iInterface              0 
        HID Device Descriptor:
          bLength                 9
          bDescriptorType        33
          bcdHID               1.00
          bCountryCode            0 Not supported
          bNumDescriptors         1
          bDescriptorType        34 Report
          wDescriptorLength      74
         Report Descriptors: 
           ** UNAVAILABLE **
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x82  EP 2 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0009  1x 9 bytes
        bInterval              16
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       0
      bNumEndpoints           2
      bInterfaceClass       255 Vendor Specific Class
      bInterfaceSubClass     83 
      bInterfaceProtocol    255 
      iInterface              6 Firmware update
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval              10
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x01  EP 1 OUT
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               0
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        2
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         3 Human Interface Device
      bInterfaceSubClass      0 No Subclass
      bInterfaceProtocol      0 None
      iInterface              0 
        HID Device Descriptor:
          bLength                 9
          bDescriptorType        33
          bcdHID               1.00
          bCountryCode            0 Not supported
          bNumDescriptors         1
          bDescriptorType        34 Report
          wDescriptorLength     532
         Report Descriptors: 
           ** UNAVAILABLE **
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x83  EP 3 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x002c  1x 44 bytes
        bInterval               2
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        3
      bAlternateSetting       0
      bNumEndpoints           2
      bInterfaceClass       255 Vendor Specific Class
      bInterfaceSubClass     82 
      bInterfaceProtocol      1 
      iInterface              5 I2C
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x84  EP 4 IN
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval              10
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x04  EP 4 OUT
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               0
Device Status:     0x0000
  (Bus Powered)

Bus 001 Device 002: ID 05e3:0610 Genesys Logic, Inc. 4-port hub
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            9 Hub
  bDeviceSubClass         0 Unused
  bDeviceProtocol         2 TT per port
  bMaxPacketSize0        64
  idVendor           0x05e3 Genesys Logic, Inc.
  idProduct          0x0610 4-port hub
  bcdDevice           60.60
  iManufacturer           0 
  iProduct                1 USB2.0 Hub
  iSerial                 0 
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength           41
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xe0
      Self Powered
      Remote Wakeup
    MaxPower              100mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      1 Single TT
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0001  1x 1 bytes
        bInterval               0
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       1
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      2 TT per port
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0001  1x 1 bytes
        bInterval               0
Hub Descriptor:
  bLength               9
  bDescriptorType      41
  nNbrPorts             4
  wHubCharacteristic 0x00ed
    Per-port power switching
    Compound device
    Per-port overcurrent protection
    TT think time 32 FS bits
    Port indicators
  bPwrOn2PwrGood       50 * 2 milli seconds
  bHubContrCurrent    100 milli Ampere
  DeviceRemovable    0x1c
  PortPwrCtrlMask    0xff
 Hub Port Status:
   Port 1: 0000.0103 power enable connect
   Port 2: 0000.0100 power
   Port 3: 0000.0100 power
   Port 4: 0000.0100 power
Device Qualifier (for other device speed):
  bLength                10
  bDescriptorType         6
  bcdUSB               2.00
  bDeviceClass            9 Hub
  bDeviceSubClass         0 Unused
  bDeviceProtocol         0 Full speed (or root) hub
  bMaxPacketSize0        64
  bNumConfigurations      1
Device Status:     0x0001
  Self Powered

Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            9 Hub
  bDeviceSubClass         0 Unused
  bDeviceProtocol         1 Single TT
  bMaxPacketSize0        64
  idVendor           0x1d6b Linux Foundation
  idProduct          0x0002 2.0 root hub
  bcdDevice            4.19
  iManufacturer           3 Linux 4.19.155-10578-g5c9157f34b72 xhci-hcd
  iProduct                2 xHCI Host Controller
  iSerial                 1 11200000.xhci
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength           25
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xe0
      Self Powered
      Remote Wakeup
    MaxPower                0mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 Unused
      bInterfaceProtocol      0 Full speed (or root) hub
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0004  1x 4 bytes
        bInterval              12
Hub Descriptor:
  bLength               9
  bDescriptorType      41
  nNbrPorts             1
  wHubCharacteristic 0x0009
    Per-port power switching
    Per-port overcurrent protection
    TT think time 8 FS bits
  bPwrOn2PwrGood       10 * 2 milli seconds
  bHubContrCurrent      0 milli Ampere
  DeviceRemovable    0x00
  PortPwrCtrlMask    0xff
 Hub Port Status:
   Port 1: 0000.0503 highspeed power enable connect
Device Status:     0x0001
  Self Powered
```

## ```dmesg``` output (Inside Crostini, after several hours of use)
```
tysonkey@penguin:~$ dmesg
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x410fd092]
[    0.000000] Linux version 5.4.74-10576-gb6cc41974db3 (chrome-bot@chromeos-ci-full-us-east1-d-x32-3-tpcw) (Chromium OS 11.0_pre399094_p20200824-r11 clang version 11.0.0 (/var/tmp/portage/sys-devel/llvm-11.0_pre399094_p20200824-r11/work/llvm-11.0_pre399094_p20200824/clang 83080a294ad7d145d758821bcf4354ad0cb7d299)) #1 SMP PREEMPT Sun Nov 8 15:01:15 PST 2020
[    0.000000] random: fast init done
[    0.000000] Machine model: linux,dummy-virt
[    0.000000] earlycon: uart8250 at MMIO 0x00000000000003f8 (options '')
[    0.000000] printk: bootconsole [uart8250] enabled
[    0.000000] On node 0 totalpages: 748032
[    0.000000]   DMA32 zone: 8192 pages used for memmap
[    0.000000]   DMA32 zone: 0 pages reserved
[    0.000000]   DMA32 zone: 524288 pages, LIFO batch:63
[    0.000000]   Normal zone: 3496 pages used for memmap
[    0.000000]   Normal zone: 223744 pages, LIFO batch:63
[    0.000000] psci: probing for conduit method from DT.
[    0.000000] psci: PSCIv1.0 detected in firmware.
[    0.000000] psci: Using standard PSCI v0.2 function IDs
[    0.000000] psci: Trusted OS migration not required
[    0.000000] psci: SMC Calling Convention v1.1
[    0.000000] percpu: Embedded 20 pages/cpu s50280 r0 d31640 u81920
[    0.000000] pcpu-alloc: s50280 r0 d31640 u81920 alloc=20*4096
[    0.000000] pcpu-alloc: [0] 0 [0] 1 [0] 2 [0] 3 [0] 4 [0] 5 [0] 6 [0] 7 
[    0.000000] Detected VIPT I-cache on CPU0
[    0.000000] CPU features: detected: GIC system register CPU interface
[    0.000000] CPU features: detected: ARM erratum 858921
[    0.000000] CPU features: kernel page table isolation forced ON by KASLR
[    0.000000] CPU features: detected: Kernel page table isolation (KPTI)
[    0.000000] CPU features: detected: Branch predictor hardening
[    0.000000] Speculative Store Bypass Disable mitigation not required
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 736344
[    0.000000] Kernel command line: panic=-1 console=hvc0 earlycon=uart8250,mmio,0x3f8 snd_intel8x0.inside_vm=1 snd_intel8x0.ac97_clock=48000 root=/dev/vda ro
[    0.000000] Dentry cache hash table entries: 524288 (order: 10, 4194304 bytes, linear)
[    0.000000] Inode-cache hash table entries: 262144 (order: 9, 2097152 bytes, linear)
[    0.000000] mem auto-init: stack:off, heap alloc:off, heap free:off
[    0.000000] software IO TLB: mapped [mem 0xfbfff000-0xfffff000] (64MB)
[    0.000000] Memory: 2847016K/2992128K available (9726K kernel code, 754K rwdata, 1984K rodata, 2048K init, 738K bss, 145112K reserved, 0K cma-reserved)
[    0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=8, Nodes=1
[    0.000000] rcu: Preemptible hierarchical RCU implementation.
[    0.000000]  Tasks RCU enabled.
[    0.000000] rcu: RCU calculated value of scheduler-enlistment delay is 100 jiffies.
[    0.000000] NR_IRQS: 64, nr_irqs: 64, preallocated irqs: 0
[    0.000000] GICv3: 32 SPIs implemented
[    0.000000] GICv3: 0 Extended SPIs implemented
[    0.000000] GICv3: Distributor has no Range Selector support
[    0.000000] GICv3: 16 PPIs implemented
[    0.000000] GICv3: no VLPI support, no direct LPI support
[    0.000000] GICv3: CPU0: found redistributor 0 region 0:0x000000003fef0000
[    0.000000] random: get_random_bytes called from start_kernel+0x1c8/0x30c with crng_init=1
[    0.000000] arch_timer: Enabling local workaround for ARM erratum 858921
[    0.000000] arch_timer: CPU0: Trapping CNTVCT access
[    0.000000] arch_timer: cp15 timer(s) running at 13.00MHz (virt).
[    0.000000] clocksource: arch_sys_counter: mask: 0xffffffffffffff max_cycles: 0x2ff89eacb, max_idle_ns: 440795202429 ns
[    0.000016] sched_clock: 56 bits at 13MHz, resolution 76ns, wraps every 4398046511101ns
[    0.007156] Calibrating delay loop (skipped), value calculated using timer frequency.. 26.00 BogoMIPS (lpj=13000)
[    0.015957] pid_max: default: 32768 minimum: 301
[    0.020051] LSM: Security Framework initializing
[    0.024120] Yama: becoming mindful.
[    0.027298] Chromium OS LSM: enabled
[    0.027301] SELinux:  Initializing.
[    0.033491] Mount-cache hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    0.039992] Mountpoint-cache hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    0.049430] ASID allocator initialised with 32768 entries
[    0.054299] rcu: Hierarchical SRCU implementation.
[    0.059656] smp: Bringing up secondary CPUs ...
[    0.090094] Detected VIPT I-cache on CPU1
[    0.090158] GICv3: CPU1: found redistributor 1 region 0:0x000000003ff10000
[    0.090416] arch_timer: Enabling local workaround for ARM erratum 858921
[    0.090453] arch_timer: CPU1: Trapping CNTVCT access
[    0.090461] CPU1: Booted secondary processor 0x0000000001 [0x410fd092]
[    0.129012] Detected VIPT I-cache on CPU2
[    0.129076] GICv3: CPU2: found redistributor 2 region 0:0x000000003ff30000
[    0.129261] arch_timer: Enabling local workaround for ARM erratum 858921
[    0.129295] arch_timer: CPU2: Trapping CNTVCT access
[    0.129302] CPU2: Booted secondary processor 0x0000000002 [0x410fd092]
[    0.169349] Detected VIPT I-cache on CPU3
[    0.169423] GICv3: CPU3: found redistributor 3 region 0:0x000000003ff50000
[    0.169612] arch_timer: Enabling local workaround for ARM erratum 858921
[    0.169643] arch_timer: CPU3: Trapping CNTVCT access
[    0.169650] CPU3: Booted secondary processor 0x0000000003 [0x410fd092]
[    0.195154] Detected VIPT I-cache on CPU4
[    0.195229] GICv3: CPU4: found redistributor 4 region 0:0x000000003ff70000
[    0.195371] arch_timer: Enabling local workaround for ARM erratum 858921
[    0.195396] arch_timer: CPU4: Trapping CNTVCT access
[    0.195402] CPU4: Booted secondary processor 0x0000000004 [0x410fd092]
[    0.236164] Detected VIPT I-cache on CPU5
[    0.236252] GICv3: CPU5: found redistributor 5 region 0:0x000000003ff90000
[    0.236404] arch_timer: Enabling local workaround for ARM erratum 858921
[    0.236433] arch_timer: CPU5: Trapping CNTVCT access
[    0.236441] CPU5: Booted secondary processor 0x0000000005 [0x410fd092]
[    0.265036] Detected VIPT I-cache on CPU6
[    0.265144] GICv3: CPU6: found redistributor 6 region 0:0x000000003ffb0000
[    0.265310] arch_timer: Enabling local workaround for ARM erratum 858921
[    0.265343] arch_timer: CPU6: Trapping CNTVCT access
[    0.265350] CPU6: Booted secondary processor 0x0000000006 [0x410fd092]
[    0.302864] Detected VIPT I-cache on CPU7
[    0.302977] GICv3: CPU7: found redistributor 7 region 0:0x000000003ffd0000
[    0.303111] arch_timer: Enabling local workaround for ARM erratum 858921
[    0.303140] arch_timer: CPU7: Trapping CNTVCT access
[    0.303147] CPU7: Booted secondary processor 0x0000000007 [0x410fd092]
[    0.303703] smp: Brought up 1 node, 8 CPUs
[    0.497629] SMP: Total of 8 processors activated.
[    0.501630] CPU features: detected: 32-bit EL0 Support
[    0.505991] CPU features: detected: CRC32 instructions
[    0.513939] CPU: All CPU(s) started at EL1
[    0.528572] alternatives: patching kernel code
[    0.534524] devtmpfs: initialized
[    0.539167] Registered cp15_barrier emulation handler
[    0.544929] Registered setend emulation handler
[    0.549478] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 1911260446275000 ns
[    0.557819] futex hash table entries: 2048 (order: 5, 131072 bytes, linear)
[    0.564385] xor: measuring software checksum speed
[    0.578628]    8regs     :  6944.000 MB/sec
[    0.592343]    32regs    :  7680.000 MB/sec
[    0.606048]    arm64_neon:  6216.000 MB/sec
[    0.609717] xor: using function: 32regs (7680.000 MB/sec)
[    0.614944] NET: Registered protocol family 16
[    0.620328] DMA: preallocated 256 KiB pool for atomic allocations
[    0.625599] audit: initializing netlink subsys (disabled)
[    0.630651] audit: type=2000 audit(0.334:1): state=initialized audit_enabled=0 res=1
[    0.639470] cpuidle: using governor ladder
[    0.643754] cpuidle: using governor menu
[    0.647365] hw-breakpoint: found 6 breakpoint and 4 watchpoint registers.
[    0.653510] Serial: AMBA PL011 UART driver
[    0.662120] HugeTLB registered 1.00 GiB page size, pre-allocated 0 pages
[    0.668038] HugeTLB registered 32.0 MiB page size, pre-allocated 0 pages
[    0.673758] HugeTLB registered 2.00 MiB page size, pre-allocated 0 pages
[    0.679519] HugeTLB registered 64.0 KiB page size, pre-allocated 0 pages
[    0.687736] cryptd: max_cpu_qlen set to 1000
[    0.697343] raid6: using algorithm neonx8 gen() 0 MB/s
[    0.703544] raid6: .... xor() 0 MB/s, rmw enabled
[    0.708691] raid6: using neon recovery algorithm
[    0.714272] iommu: Default domain type: Translated 
[    0.719380] SCSI subsystem initialized
[    0.723361] libata version 3.00 loaded.
[    0.723482] usbcore: registered new interface driver usbfs
[    0.728690] usbcore: registered new interface driver hub
[    0.733652] usbcore: registered new device driver usb
[    0.738350] Advanced Linux Sound Architecture Driver Initialized.
[    0.772151] clocksource: Switched to clocksource arch_sys_counter
[    0.780095] NET: Registered protocol family 2
[    0.785814] tcp_listen_portaddr_hash hash table entries: 2048 (order: 4, 81920 bytes, linear)
[    0.795704] TCP established hash table entries: 32768 (order: 6, 262144 bytes, linear)
[    0.804795] TCP bind hash table entries: 32768 (order: 8, 1048576 bytes, linear)
[    0.814657] TCP: Hash tables configured (established 32768 bind 32768)
[    0.821320] UDP hash table entries: 2048 (order: 5, 196608 bytes, linear)
[    0.828295] UDP-Lite hash table entries: 2048 (order: 5, 196608 bytes, linear)
[    0.835341] NET: Registered protocol family 1
[    0.841187] RPC: Registered named UNIX socket transport module.
[    0.846604] RPC: Registered udp transport module.
[    0.850695] RPC: Registered tcp transport module.
[    0.854766] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    0.860352] PCI: CLS 0 bytes, default 64
[    0.867068] hw perfevents: enabled with armv8_pmuv3 PMU driver, 7 counters available
[    0.886095] workingset: timestamp_bits=46 max_order=20 bucket_order=0
[    0.896395] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    0.902261] fuse: init (API version 7.32)
[    0.906553] 9p: Installing v9fs 9p2000 file system support
[    0.911852] alt_syscall: table 'read_write_test' available.
[    0.916705] alt_syscall: table 'android' available.
[    0.921039] alt_syscall: table 'android_permissive' available.
[    0.926173] alt_syscall: table 'third_party' available.
[    0.930776] alt_syscall: table 'third_party_permissive' available.
[    0.936098] alt_syscall: table 'complete' available.
[    0.940522] alt_syscall: table 'complete_permissive' available.
[    0.951872] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 248)
[    0.958620] io scheduler mq-deadline registered
[    0.962592] io scheduler kyber registered
[    0.967331] PCI: OF: PROBE_ONLY enabled
[    0.970641] pci-host-generic 10000.pci: host bridge /pci ranges:
[    0.975884] pci-host-generic 10000.pci:   MEM 0x01010000..0x0110ffff -> 0x01010000
[    0.982937] pci-host-generic 10000.pci:   MEM 0x136a00000..0xfffffffffffffffe -> 0x136a00000
[    0.990252] pci-host-generic 10000.pci: ECAM at [mem 0x00010000-0x0100ffff] for [bus 00]
[    0.997389] pci-host-generic 10000.pci: PCI host bridge to bus 0000:00
[    1.002961] pci_bus 0000:00: root bus resource [bus 00]
[    1.007433] pci_bus 0000:00: root bus resource [mem 0x01010000-0x0110ffff]
[    1.013330] pci_bus 0000:00: root bus resource [mem 0x136a00000-0xfffffffffffffffe]
[    1.019915] pci 0000:00:00.0: [8086:1237] type 00 class 0x060000
[    1.026187] pci 0000:00:01.0: [1af4:1043] type 00 class 0xffff00
[    1.032117] pci 0000:00:01.0: reg 0x10: [mem 0x01010000-0x01017fff]
[    1.042053] pci 0000:00:02.0: [1af4:1042] type 00 class 0xffff00
[    1.047996] pci 0000:00:02.0: reg 0x10: [mem 0x01018000-0x0101ffff]
[    1.058652] pci 0000:00:03.0: [1af4:1042] type 00 class 0xffff00
[    1.064670] pci 0000:00:03.0: reg 0x10: [mem 0x01020000-0x01027fff]
[    1.075173] pci 0000:00:04.0: [1af4:1042] type 00 class 0xffff00
[    1.081171] pci 0000:00:04.0: reg 0x10: [mem 0x01028000-0x0102ffff]
[    1.091166] pci 0000:00:05.0: [1af4:1044] type 00 class 0xffff00
[    1.097478] pci 0000:00:05.0: reg 0x10: [mem 0x01030000-0x01037fff]
[    1.108390] pci 0000:00:06.0: [1af4:1045] type 00 class 0xffff00
[    1.114420] pci 0000:00:06.0: reg 0x10: [mem 0x01038000-0x0103ffff]
[    1.124332] pci 0000:00:07.0: [1af4:1041] type 00 class 0xffff00
[    1.130331] pci 0000:00:07.0: reg 0x10: [mem 0x01040000-0x01047fff]
[    1.140801] pci 0000:00:08.0: [1af4:107f] type 00 class 0xffff00
[    1.146740] pci 0000:00:08.0: reg 0x10: [mem 0x01048000-0x0104ffff]
[    1.156589] pci 0000:00:09.0: [1af4:1053] type 00 class 0xffff00
[    1.163085] pci 0000:00:09.0: reg 0x10: [mem 0x01050000-0x01057fff]
[    1.173437] pci 0000:00:0a.0: [8086:2415] type 00 class 0x040300
[    1.179279] pci 0000:00:0a.0: reg 0x10: [mem 0x01058000-0x010580ff]
[    1.184934] pci 0000:00:0a.0: reg 0x14: [mem 0x01059000-0x010593ff]
[    1.192234] pci 0000:00:0b.0: [1b73:1000] type 00 class 0x0c0330
[    1.197962] pci 0000:00:0b.0: reg 0x10: [mem 0x01060000-0x0106ffff]
[    1.205528] pci 0000:00:00.0: Limiting direct PCI/PCI transfers
[    1.210980] pci 0000:00:0b.0: enabling device (0000 -> 0002)
[    1.216776] pci 0000:00:01.0: attach allowed to drvr virtio-pci [trusted device]
[    1.223824] virtio-pci 0000:00:01.0: enabling device (0000 -> 0002)
[    1.232254] pci 0000:00:02.0: attach allowed to drvr virtio-pci [trusted device]
[    1.239078] virtio-pci 0000:00:02.0: enabling device (0000 -> 0002)
[    1.247948] pci 0000:00:03.0: attach allowed to drvr virtio-pci [trusted device]
[    1.254519] virtio-pci 0000:00:03.0: enabling device (0000 -> 0002)
[    1.262923] pci 0000:00:04.0: attach allowed to drvr virtio-pci [trusted device]
[    1.269583] virtio-pci 0000:00:04.0: enabling device (0000 -> 0002)
[    1.277969] pci 0000:00:05.0: attach allowed to drvr virtio-pci [trusted device]
[    1.284673] virtio-pci 0000:00:05.0: enabling device (0000 -> 0002)
[    1.293191] pci 0000:00:06.0: attach allowed to drvr virtio-pci [trusted device]
[    1.299893] virtio-pci 0000:00:06.0: enabling device (0000 -> 0002)
[    1.308185] pci 0000:00:07.0: attach allowed to drvr virtio-pci [trusted device]
[    1.314842] virtio-pci 0000:00:07.0: enabling device (0000 -> 0002)
[    1.323637] pci 0000:00:08.0: attach allowed to drvr virtio-pci [trusted device]
[    1.331209] virtio-pci 0000:00:08.0: enabling device (0000 -> 0002)
[    1.339597] pci 0000:00:09.0: attach allowed to drvr virtio-pci [trusted device]
[    1.346411] virtio-pci 0000:00:09.0: enabling device (0000 -> 0002)
[    1.363179] Serial: 8250/16550 driver, 4 ports, IRQ sharing disabled
[    1.369763] 3f8.U6_16550A: ttyS0 at MMIO 0x3f8 (irq = 6, base_baud = 115200) is a 16550A
[    1.377328] 2f8.U6_16550A: ttyS1 at MMIO 0x2f8 (irq = 7, base_baud = 115200) is a 16550A
[    1.385118] 3e8.U6_16550A: ttyS2 at MMIO 0x3e8 (irq = 6, base_baud = 115200) is a 16550A
[    1.393248] 2e8.U6_16550A: ttyS3 at MMIO 0x2e8 (irq = 7, base_baud = 115200) is a 16550A
[    1.408909] printk: console [hvc0] enabled
[    1.412483] printk: bootconsole [uart8250] disabled
[    1.417445] virtio_rng virtio4: virtio: device uses modern interface but does not have VIRTIO_F_VERSION_1
[    1.417880] virtio_rng: probe of virtio4 failed with error -22
[    1.418581] cacheinfo: Unable to detect cache hierarchy for CPU 0
[    1.437249] loop: module loaded
[    1.447660] virtio_blk virtio1: [vda] 291976 512-byte logical blocks (149 MB/143 MiB)
[    1.466627] virtio_blk virtio2: [vdb] 68728 512-byte logical blocks (35.2 MB/33.6 MiB)
[    1.483076] virtio_blk virtio3: [vdc] 43301744 512-byte logical blocks (22.2 GB/20.6 GiB)
[    1.498216] tun: Universal TUN/TAP device driver, 1.6
[    1.504139] pci 0000:00:0b.0: attach allowed to drvr xhci_hcd [trusted device]
[    1.505238] xhci_hcd 0000:00:0b.0: xHCI Host Controller
[    1.505493] xhci_hcd 0000:00:0b.0: new USB bus registered, assigned bus number 1
[    1.509969] xhci_hcd 0000:00:0b.0: hcc params 0x30000501 hci version 0x110 quirks 0x0000000000080452
[    1.513332] hub 1-0:1.0: USB hub found
[    1.514183] hub 1-0:1.0: 8 ports detected
[    1.517218] xhci_hcd 0000:00:0b.0: xHCI Host Controller
[    1.517317] xhci_hcd 0000:00:0b.0: new USB bus registered, assigned bus number 2
[    1.517490] xhci_hcd 0000:00:0b.0: Host supports USB 3.0 SuperSpeed
[    1.517825] usb usb2: We don't know the algorithms for LPM for this host, disabling LPM.
[    1.518379] hub 2-0:1.0: USB hub found
[    1.518864] hub 2-0:1.0: 8 ports detected
[    1.521790] usbcore: registered new interface driver cdc_acm
[    1.521934] cdc_acm: USB Abstract Control Model driver for USB modems and ISDN adapters
[    1.522117] usbcore: registered new interface driver usb-storage
[    1.522266] usbcore: registered new interface driver usbserial_generic
[    1.522353] usbserial: USB Serial support registered for generic
[    1.522442] usbcore: registered new interface driver ch341
[    1.522518] usbserial: USB Serial support registered for ch341-uart
[    1.522728] usbcore: registered new interface driver cp210x
[    1.522859] usbserial: USB Serial support registered for cp210x
[    1.523053] usbcore: registered new interface driver ftdi_sio
[    1.524433] usbserial: USB Serial support registered for FTDI USB Serial Device
[    1.524667] usbcore: registered new interface driver keyspan
[    1.524832] usbserial: USB Serial support registered for Keyspan - (without firmware)
[    1.524998] usbserial: USB Serial support registered for Keyspan 1 port adapter
[    1.525171] usbserial: USB Serial support registered for Keyspan 2 port adapter
[    1.525324] usbserial: USB Serial support registered for Keyspan 4 port adapter
[    1.525499] usbcore: registered new interface driver pl2303
[    1.525571] usbserial: USB Serial support registered for pl2303
[    1.525670] usbcore: registered new interface driver usb_serial_simple
[    1.525786] usbserial: USB Serial support registered for carelink
[    1.525894] usbserial: USB Serial support registered for zio
[    1.525973] usbserial: USB Serial support registered for funsoft
[    1.526054] usbserial: USB Serial support registered for flashloader
[    1.526132] usbserial: USB Serial support registered for google
[    1.526222] usbserial: USB Serial support registered for libtransistor
[    1.526415] usbserial: USB Serial support registered for vivopay
[    1.526517] usbserial: USB Serial support registered for moto_modem
[    1.526598] usbserial: USB Serial support registered for motorola_tetra
[    1.526701] usbserial: USB Serial support registered for novatel_gps
[    1.526819] usbserial: USB Serial support registered for hp4x
[    1.526898] usbserial: USB Serial support registered for suunto
[    1.526976] usbserial: USB Serial support registered for siemens_mpi
[    1.527558] rtc-pl030 2000.rtc: registered as rtc0
[    1.527835] IR NEC protocol handler initialized
[    1.528150] IR RC5(x/sz) protocol handler initialized
[    1.528259] IR RC6 protocol handler initialized
[    1.528370] IR JVC protocol handler initialized
[    1.528438] IR Sony protocol handler initialized
[    1.528495] IR SANYO protocol handler initialized
[    1.528551] IR Sharp protocol handler initialized
[    1.528606] IR MCE Keyboard/mouse protocol handler initialized
[    1.528674] IR XMP protocol handler initialized
[    1.529159] device-mapper: ioctl: 4.41.0-ioctl (2019-09-16) initialised: dm-devel@redhat.com
[    1.529835] device-mapper: verity-chromeos: dm-verity-chromeos registered
[    1.530056] hidraw: raw HID events driver (C) Jiri Kosina
[    1.530711] usbcore: registered new interface driver usbhid
[    1.530962] usbhid: USB HID core driver
[    1.531920] pci 0000:00:0a.0: attach allowed to drvr snd_intel8x0 [trusted device]
[    1.532540] snd_intel8x0 0000:00:0a.0: enabling device (0000 -> 0002)
[    1.532805] snd_intel8x0 0000:00:0a.0: enable (forced) VM optimization
[    1.820315] GACT probability NOT on
[    1.822340] xt_time: kernel timezone is -0000
[    1.822657] IPVS: Registered protocols (TCP, UDP)
[    1.822848] IPVS: Connection hash table configured (size=4096, memory=64Kbytes)
[    1.822993] IPVS: Each connection entry needs 304 bytes at least
[    1.823197] IPVS: ipvs loaded.
[    1.823261] IPVS: [rr] scheduler registered.
[    1.824202] ipt_CLUSTERIP: ClusterIP Version 0.8 loaded successfully
[    1.824953] Initializing XFRM netlink socket
[    1.825878] NET: Registered protocol family 10
[    1.833430] Segment Routing with IPv6
[    1.834601] NET: Registered protocol family 17
[    1.834863] Bridge firewalling registered
[    1.835179] 8021q: 802.1Q VLAN Support v1.8
[    1.835538] 9pnet: Installing 9P2000 support
[    1.836063] NET: Registered protocol family 40
[    1.844457] Btrfs loaded, crc32c=crc32c-generic
[    1.845650] rtc-pl030 2000.rtc: setting system clock to 2021-02-17T09:08:15 UTC (1613552895)
[    1.846042] ALSA device list:
[    1.846147]   #0: Intel 82801AA-ICH with unknown codec at irq 19
[    1.855562] EXT4-fs (vda): mounted filesystem without journal. Opts: (null)
[    1.856496] VFS: Mounted root (ext4 filesystem) readonly on device 254:0.
[    1.861933] devtmpfs: mounted
[    1.864645] Freeing unused kernel memory: 2048K
[    1.865931] Run /sbin/init as init process
[    2.168960] maitred: Starting system log collector
[    2.184396] maitred: system log collector started
[    2.184814] maitred: Starting vsock remote shell daemon
[    2.210027] maitred: vsock remote shell daemon started
[    2.211134] vm_syslog: Bound socket fd 9 at /dev/log
[    2.214545] maitred: Server listening on port 8888
[    2.214929] maitred: Using startup listener port: 7777
[    2.227702] maitred: Received network configuration request
[    2.229440] maitred: Set IPv4 address for interface eth0 to 100.115.92.26
[    2.229766] maitred: Set IPv4 netmask for interface eth0 to 255.255.255.252
[    2.230420] maitred: Set interface eth0 up and running
[    2.246663] EXT4-fs (vdb): mounted filesystem without journal. Opts: 
[    2.302816] BTRFS: device fsid 9e73bc95-98bf-4c9e-8799-50839d68dccb devid 1 transid 4981 /dev/vdc
[    2.312451] BTRFS info (device vdc): turning on discard
[    2.312993] BTRFS info (device vdc): disk space caching is enabled
[    2.313209] BTRFS info (device vdc): has skinny extents
[    2.465944] BTRFS info (device vdc): new size for /dev/vdc is 22170492928
[    4.041824] random: crng init done
[    7.836325] maitred: <unknown process> (283) exited with status 0
[    9.263527] maitred: <unknown process> (284) killed by signal 9
[    9.543098] maitred: <unknown process> (340) exited with status 0
[   10.873601] lxdbr0: port 1(vethec697e62) entered blocking state
[   10.874577] lxdbr0: port 1(vethec697e62) entered disabled state
[   10.876003] device vethec697e62 entered promiscuous mode
[   11.110244] cgroup: lxd (373) created nested cgroup for controller "memory" which has incomplete hierarchy support. Nested cgroups may change behavior in the future.
[   11.110556] cgroup: "memory" requires setting use_hierarchy to 1 on the root
[   11.116764] cgroup: cgroup: disabling cgroup2 socket matching due to net_prio or net_cls activation
[   11.135955] eth0: renamed from veth9d8899b1
[   11.148908] IPv6: ADDRCONF(NETDEV_CHANGE): eth0: link becomes ready
[   11.149716] IPv6: ADDRCONF(NETDEV_CHANGE): vethec697e62: link becomes ready
[   11.151406] lxdbr0: port 1(vethec697e62) entered blocking state
[   11.154432] lxdbr0: port 1(vethec697e62) entered forwarding state
[   11.686338] new mount options do not match the existing superblock, will be ignored
[25780.769453] hrtimer: interrupt took 3047847 ns
[25883.851534] nf_conntrack: default automatic helper assignment has been turned off for security reasons and CT-based  firewall rule not found. Use the iptables CT target to attach helpers instead.
[36306.714439] maitred: Received request to prepare to suspend.
[37795.888382] maitred: Recieved request to set time to 1613590689s, 636194us
[37795.890871] maitred: Successfully set time.
[37795.909741] maitred: Received request to update VM resolv.conf
[37798.437617] maitred: Received request to update VM resolv.conf
[37798.437960] maitred: Host sent empty nameservers list; using default
[37803.821906] maitred: Received request to update VM resolv.conf
[37803.846419] maitred: Received OnHostNetworkChanged request
[53657.862030] maitred: Received request to update VM resolv.conf
[53657.975935] maitred: Host sent empty nameservers list; using default
[53678.024686] maitred: Received request to update VM resolv.conf
[53678.046201] maitred: Received OnHostNetworkChanged request
[53710.805208] maitred: Received request to update VM resolv.conf
[53710.805628] maitred: Host sent empty nameservers list; using default
[53721.439426] maitred: Received request to update VM resolv.conf
[53721.456751] maitred: Received OnHostNetworkChanged request
[53869.881257] maitred: Received request to prepare to suspend.
[59944.020116] rcu: INFO: rcu_preempt self-detected stall on CPU
[59944.020569] rcu:     2-...!: (1 ticks this GP) idle=77a/1/0x4000000000000002 softirq=160366/160366 fqs=0 
[59944.020816]  (t=40681932 jiffies g=733565 q=31)
[59944.021034] rcu: rcu_preempt kthread starved for 40681933 jiffies! g733565 f0x0 RCU_GP_WAIT_FQS(5) ->state=0x402 ->cpu=7
[59944.021284] rcu: RCU grace-period kthread stack dump:
[59944.021448] rcu_preempt     I    0    10      2 0x00000008
[59944.042934] Call trace:
[59944.046961]  __switch_to+0x208/0x258
[59944.055420]  __schedule+0x470/0x618
[59944.057654]  schedule+0x88/0xb8
[59944.057897]  schedule_timeout+0x88/0xec
[59944.058177]  rcu_gp_kthread+0x4dc/0x890
[59944.058419]  kthread+0x13c/0x168
[59944.058695]  ret_from_fork+0x10/0x18
[59944.060486] Task dump for CPU 2:
[59944.071375] systemd-udevd   R  running task        0   443    382 0x00000a02
[59944.072345] Call trace:
[59944.072849]  dump_backtrace+0x0/0x13c
[59944.073631]  show_stack+0x14/0x1c
[59944.074247]  sched_show_task+0xf8/0x104
[59944.074965]  dump_cpu_task+0x40/0x4c
[59944.075437]  rcu_dump_cpu_stacks+0xa0/0xf4
[59944.075970]  rcu_sched_clock_irq+0x6b8/0x95c
[59944.076716]  update_process_times+0x2c/0xac
[59944.077380]  tick_sched_handle+0x4c/0x58
[59944.078027]  tick_sched_timer+0x48/0x88
[59944.079011]  __hrtimer_run_queues+0xe4/0x190
[59944.079752]  hrtimer_interrupt+0xe8/0x224
[59944.081555]  arch_timer_handler_virt+0x34/0x40
[59944.082952]  handle_percpu_devid_irq+0x7c/0x128
[59944.084060]  __handle_domain_irq+0x84/0xc4
[59944.084803]  gic_handle_irq+0xc4/0x168
[59944.092675]  el0_irq_naked+0x4c/0x54
[59944.134186] maitred: Recieved request to set time to 1613648022s, 200125us
[59944.138131] maitred: Successfully set time.
[59944.161376] maitred: Received request to update VM resolv.conf
[59944.171279] maitred: Received request to update VM resolv.conf
[59944.174121] maitred: Host sent empty nameservers list; using default
[59946.788829] maitred: Received request to prepare to suspend.
[59949.243997] maitred: Recieved request to set time to 1613648027s, 412512us
[59949.244846] maitred: Successfully set time.
[59949.247566] maitred: Received request to update VM resolv.conf
[59949.247833] maitred: Host sent empty nameservers list; using default
[59950.874350] maitred: Received request to update VM resolv.conf
[59950.882638] maitred: Received OnHostNetworkChanged request
[60034.409793] maitred: Received request to update VM resolv.conf
[60034.720845] maitred: Host sent empty nameservers list; using default
[60042.810257] maitred: Received request to update VM resolv.conf
[60044.098571] maitred: Received OnHostNetworkChanged request
[69774.669775] maitred: Received request to prepare to suspend.
[69784.307873] maitred: Recieved request to set time to 1613657857s, 515434us
[69784.317633] maitred: Successfully set time.
[69784.330962] maitred: Received request to update VM resolv.conf
[74450.645832] maitred: Received request to prepare to suspend.
[74713.911198] rcu: INFO: rcu_preempt detected stalls on CPUs/tasks:
[74713.911558] rcu:     1-...!: (1 ticks this GP) idle=934/0/0x0 softirq=284391/284391 fqs=1 
[74713.911756]  (detected by 7, t=263098 jiffies, g=1344709, q=126)
[74713.911931] Task dump for CPU 1:
[74713.912030] swapper/1       R  running task        0     0      1 0x0000000a
[74713.912217] Call trace:
[74713.913312]  __switch_to+0x208/0x258
[74713.913820]  hrtimer_start_range_ns+0x204/0x250
[74713.914334] rcu: rcu_preempt kthread starved for 263096 jiffies! g1344709 f0x0 RCU_GP_WAIT_FQS(5) ->state=0x0 ->cpu=1
[74713.914619] rcu: RCU grace-period kthread stack dump:
[74713.915060] rcu_preempt     R  running task        0    10      2 0x00000008
[74713.915282] Call trace:
[74713.915366]  __switch_to+0x208/0x258
[74713.915613]  __schedule+0x470/0x618
[74713.915727]  schedule+0x88/0xb8
[74713.915854]  schedule_timeout+0x88/0xec
[74713.915959]  rcu_gp_kthread+0x4dc/0x890
[74713.916100]  kthread+0x13c/0x168
[74713.916207]  ret_from_fork+0x10/0x18
[74713.969550] maitred: Recieved request to set time to 1613662784s, 837340us
[74713.995584] maitred: Successfully set time.
[74714.009274] maitred: Received request to update VM resolv.conf
[74714.019003] maitred: Received request to update VM resolv.conf
[74714.019443] maitred: Host sent empty nameservers list; using default
[74719.709502] maitred: Received request to update VM resolv.conf
[74719.736615] maitred: Received OnHostNetworkChanged request
[77284.377029] maitred: Received request to prepare to suspend.
[78215.393886] rcu: INFO: rcu_preempt self-detected stall on CPU
[78215.395834] rcu:     2-...!: (8 GPs behind) idle=532/0/0x1 softirq=290540/290541 fqs=0 
[78215.396039]  (t=930853 jiffies g=1354213 q=13)
[78215.396167] rcu: rcu_preempt kthread starved for 930853 jiffies! g1354213 f0x0 RCU_GP_WAIT_FQS(5) ->state=0x402 ->cpu=3
[78215.396408] rcu: RCU grace-period kthread stack dump:
[78215.396560] rcu_preempt     I    0    10      2 0x00000008
[78215.396690] Call trace:
[78215.396777]  __switch_to+0x208/0x258
[78215.396884]  __schedule+0x470/0x618
[78215.396999]  schedule+0x88/0xb8
[78215.397099]  schedule_timeout+0x88/0xec
[78215.397202]  rcu_gp_kthread+0x4dc/0x890
[78215.397299]  kthread+0x13c/0x168
[78215.404677]  ret_from_fork+0x10/0x18
[78215.405686] Task dump for CPU 2:
[78215.409871] swapper/2       R  running task        0     0      1 0x0000000a
[78215.412244] Call trace:
[78215.413549]  dump_backtrace+0x0/0x13c
[78215.416821]  show_stack+0x14/0x1c
[78215.417468]  sched_show_task+0xf8/0x104
[78215.418040]  dump_cpu_task+0x40/0x4c
[78215.418457]  rcu_dump_cpu_stacks+0xa0/0xf4
[78215.419030]  rcu_sched_clock_irq+0x6b8/0x95c
[78215.419711]  update_process_times+0x2c/0xac
[78215.420157]  tick_sched_handle+0x4c/0x58
[78215.420234]  tick_sched_timer+0x48/0x88
[78215.420335]  __hrtimer_run_queues+0xe4/0x190
[78215.420451]  hrtimer_interrupt+0xe8/0x224
[78215.420699]  arch_timer_handler_virt+0x34/0x40
[78215.421007]  handle_percpu_devid_irq+0x7c/0x128
[78215.421149]  __handle_domain_irq+0x84/0xc4
[78215.421253]  gic_handle_irq+0xc4/0x168
[78215.421356]  el1_irq+0xb8/0x180
[78215.421464]  arch_cpu_idle+0x10/0x18
[78215.421846]  cpu_startup_entry+0x20/0x24
[78215.422124]  secondary_start_kernel+0x148/0x154
[78215.423830] Task dump for CPU 3:
[78215.426578] swapper/3       R  running task        0     0      1 0x0000000a
[78215.427269] Call trace:
[78215.427409]  __switch_to+0x208/0x258
[78215.427943]  0x0
[78215.428191] Task dump for CPU 7:
[78215.428679] grpc_global_tim R  running task        0   167    158 0x00400000
[78215.428875] Call trace:
[78215.429180]  __switch_to+0x208/0x258
[78215.429348]  0xffffffff
[78215.430978] maitred: Recieved request to set time to 1613666285s, 13168us
[78215.441042] maitred: Successfully set time.
[78215.453465] maitred: Received request to update VM resolv.conf
[78215.464873] maitred: Received request to update VM resolv.conf
[78215.465496] maitred: Host sent empty nameservers list; using default
[78220.730860] maitred: Received request to update VM resolv.conf
[78220.822744] maitred: Received OnHostNetworkChanged request
[83757.189307] maitred: Received request to prepare to suspend.
[83904.317208] rcu: INFO: rcu_preempt self-detected stall on CPU
[83904.331053] rcu:     1-...!: (1 ticks this GP) idle=a8e/0/0x1 softirq=289863/289863 fqs=1 
[83904.333157]  (t=146908 jiffies g=1369209 q=38)
[83904.348467] Task dump for CPU 1:
[83904.348893] swapper/1       R  running task        0     0      1 0x0000000a
[83904.349232] Call trace:
[83904.349750]  dump_backtrace+0x0/0x13c
[83904.351600] maitred: Recieved request to set time to 1613671971s, 154183us
[83904.352812]  show_stack+0x14/0x1c
[83904.352880]  sched_show_task+0xf8/0x104
[83904.352922]  dump_cpu_task+0x40/0x4c
[83904.360593]  rcu_dump_cpu_stacks+0xa0/0xf4
[83904.360836]  rcu_sched_clock_irq+0x6b8/0x95c
[83904.362462]  update_process_times+0x2c/0xac
[83904.364176]  tick_sched_handle+0x4c/0x58
[83904.364550]  tick_sched_timer+0x48/0x88
[83904.364806]  __hrtimer_run_queues+0xe4/0x190
[83904.365205]  hrtimer_interrupt+0xe8/0x224
[83904.365578]  arch_timer_handler_virt+0x34/0x40
[83904.365838]  handle_percpu_devid_irq+0x7c/0x128
[83904.365983]  __handle_domain_irq+0x84/0xc4
[83904.366108]  gic_handle_irq+0xc4/0x168
[83904.366228]  el1_irq+0xb8/0x180
[83904.366350]  arch_cpu_idle+0x10/0x18
[83904.366473]  cpu_startup_entry+0x20/0x24
[83904.368915]  secondary_start_kernel+0x148/0x154
[83904.391981] maitred: Successfully set time.
[83904.408703] maitred: Received request to update VM resolv.conf
[83904.449499] maitred: Received request to update VM resolv.conf
[83904.454125] maitred: Host sent empty nameservers list; using default
[83910.864872] maitred: Received request to update VM resolv.conf
[83910.898465] maitred: Received OnHostNetworkChanged request
[84590.582090] maitred: Received request to prepare to suspend.
[84684.342685] maitred: Recieved request to set time to 1613672750s, 811260us
[84684.348828] maitred: Successfully set time.
[84684.354141] maitred: Received request to update VM resolv.conf
[84685.118304] maitred: Received request to update VM resolv.conf
[84685.127198] maitred: Host sent empty nameservers list; using default
[84690.343222] maitred: Received request to update VM resolv.conf
[84690.359518] maitred: Received OnHostNetworkChanged request
[87731.031331] maitred: Received request to prepare to suspend.
[88039.990327] rcu: INFO: rcu_preempt self-detected stall on CPU
[88039.990580] rcu:     1-...!: (1 GPs behind) idle=232/0/0x1 softirq=293612/293613 fqs=0 
[88039.990866]  (t=308788 jiffies g=1388429 q=45)
[88039.991161] rcu: rcu_preempt kthread starved for 308789 jiffies! g1388429 f0x0 RCU_GP_WAIT_FQS(5) ->state=0x0 ->cpu=4
[88039.991530] rcu: RCU grace-period kthread stack dump:
[88039.991722] rcu_preempt     I    0    10      2 0x00000008
[88039.991880] Call trace:
[88039.992278]  __switch_to+0x208/0x258
[88039.992492]  __schedule+0x470/0x618
[88039.992576]  schedule+0x88/0xb8
[88039.992804]  schedule_timeout+0x88/0xec
[88039.993153]  rcu_gp_kthread+0x4dc/0x890
[88039.993325]  kthread+0x13c/0x168
[88039.993451]  ret_from_fork+0x10/0x18
[88039.993672] Task dump for CPU 0:
[88039.993797] swapper/0       R  running task        0     0      0 0x0000000a
[88039.994011] Call trace:
[88039.994123]  __switch_to+0x208/0x258
[88039.994241] Task dump for CPU 1:
[88039.994375] swapper/1       R  running task        0     0      1 0x0000000a
[88039.994595] Call trace:
[88039.994681]  dump_backtrace+0x0/0x13c
[88039.994796]  show_stack+0x14/0x1c
[88039.994942]  sched_show_task+0xf8/0x104
[88039.995065]  dump_cpu_task+0x40/0x4c
[88039.995180]  rcu_dump_cpu_stacks+0xa0/0xf4
[88039.995363]  rcu_sched_clock_irq+0x6b8/0x95c
[88039.995549]  update_process_times+0x2c/0xac
[88039.996357]  tick_sched_handle+0x4c/0x58
[88039.996871]  tick_sched_timer+0x48/0x88
[88039.997018]  __hrtimer_run_queues+0xe4/0x190
[88039.999635]  hrtimer_interrupt+0xe8/0x224
[88040.000285]  arch_timer_handler_virt+0x34/0x40
[88040.000716]  handle_percpu_devid_irq+0x7c/0x128
[88040.000987]  __handle_domain_irq+0x84/0xc4
[88040.001234]  gic_handle_irq+0xc4/0x168
[88040.002444]  el1_irq+0xb8/0x180
[88040.002766]  arch_cpu_idle+0x10/0x18
[88040.003950]  cpu_startup_entry+0x20/0x24
[88040.004186]  secondary_start_kernel+0x148/0x154
[88040.004945] Task dump for CPU 2:
[88040.005161] swapper/2       R  running task        0     0      1 0x0000000a
[88040.005850] Call trace:
[88040.010358]  __switch_to+0x208/0x258
[88040.010780]  hrtimer_start_range_ns+0x204/0x250
[88040.010995] Task dump for CPU 3:
[88040.011156] avahi-daemon    S    0   456    382 0x00000a00
[88040.011396] Call trace:
[88040.011524]  __switch_to+0x208/0x258
[88040.011682]  0xffffffc000000019
[88040.011827] Task dump for CPU 5:
[88040.011984] tremplin        R  running task        0   346    158 0x00400200
[88040.012291] Call trace:
[88040.012398]  __switch_to+0x208/0x258
[88040.012561]  0xffffffff
[88040.016372] Task dump for CPU 6:
[88040.016685] kworker/u16:1   R  running task        0 13906      2 0x00000208
[88040.017092] Workqueue: writeback wb_workfn (flush-btrfs-2)
[88040.017452] Call trace:
[88040.017571]  __switch_to+0x208/0x258
[88040.017772]  0x539af6404b2fe00
[88040.061828] maitred: Recieved request to set time to 1613676104s, 946009us
[88040.067326] maitred: Successfully set time.
[88040.095676] maitred: Received request to update VM resolv.conf
[88040.111867] maitred: Received request to update VM resolv.conf
[88040.122681] maitred: Host sent empty nameservers list; using default
[88045.214016] maitred: Received request to update VM resolv.conf
[88045.238151] maitred: Received OnHostNetworkChanged request
[88394.705166] maitred: Received request to prepare to suspend.
[88402.790690] maitred: Recieved request to set time to 1613676467s, 546330us
[88402.800617] maitred: Successfully set time.
[88402.818140] maitred: Received request to update VM resolv.conf
[88402.960503] maitred: Received request to update VM resolv.conf
[88402.961245] maitred: Host sent empty nameservers list; using default
[88403.331897] maitred: Received request to prepare to suspend.
[88405.485003] maitred: Recieved request to set time to 1613676470s, 247800us
[88405.488411] maitred: Successfully set time.
[88405.490711] maitred: Received request to update VM resolv.conf
[88405.491253] maitred: Host sent empty nameservers list; using default
[88408.713881] maitred: Recieved request to set time to 1613676473s, 458325us
[88408.719887] maitred: Successfully set time.
[88408.730415] maitred: Received request to update VM resolv.conf
[88408.732077] maitred: Host sent empty nameservers list; using default
[88410.021894] maitred: Received request to update VM resolv.conf
[88410.061117] maitred: Received OnHostNetworkChanged request
[88611.907726] maitred: Received request to prepare to suspend.
[88612.180499] maitred: Recieved request to set time to 1613676676s, 839757us
[88612.183065] maitred: Successfully set time.
[88612.189228] maitred: Received request to update VM resolv.conf
[88613.513029] maitred: Received request to prepare to suspend.
[88616.124678] maitred: Recieved request to set time to 1613676680s, 783184us
[88616.128742] maitred: Successfully set time.
[88616.134729] maitred: Received request to update VM resolv.conf
[88616.699134] maitred: Received request to prepare to suspend.
[88619.925602] maitred: Recieved request to set time to 1613676684s, 565399us
[88619.943070] maitred: Successfully set time.
[88619.948339] maitred: Received request to update VM resolv.conf
[88620.028341] maitred: Received request to update VM resolv.conf
[88620.029378] maitred: Host sent empty nameservers list; using default
[88625.405793] maitred: Received request to update VM resolv.conf
[88625.418884] maitred: Received OnHostNetworkChanged request
[91310.446095] maitred: Received request to prepare to suspend.
[91467.313693] maitred: Recieved request to set time to 1613679530s, 503213us
[91467.319861] maitred: Successfully set time.
[91467.344648] maitred: Received request to update VM resolv.conf
[91468.566464] maitred: Received request to update VM resolv.conf
[91468.568928] maitred: Host sent empty nameservers list; using default
[91474.838624] maitred: Received request to update VM resolv.conf
[91474.846689] maitred: Received OnHostNetworkChanged request
[95152.767465] maitred: Received request to prepare to suspend.
[96549.941509] rcu: INFO: rcu_preempt self-detected stall on CPU
[96549.941699] rcu: INFO: rcu_preempt detected stalls on CPUs/tasks:
[96549.941904] rcu:     3-...!: (7 ticks this GP) idle=cb6/1/0x4000000000000002 softirq=307984/307988 fqs=2 
[96549.942345]  (t=1397004 jiffies g=1470809 q=30)
[96549.942448] rcu:     3-...!: (7 ticks this GP) idle=cb6/1/0x4000000000000002 softirq=307984/307988 fqs=2 
[96549.943408] rcu: rcu_preempt kthread starved for 1396995 jiffies! g1470809 f0x0 RCU_GP_WAIT_FQS(5) ->state=0x402 ->cpu=7
[96549.943411] rcu: RCU grace-period kthread stack dump:
[96549.943414] rcu_preempt     I    0    10      2 0x00000008
[96549.943450] Call trace:
[96549.943677]  __switch_to+0x208/0x258
[96549.943788]  __schedule+0x470/0x618
[96549.943791]  schedule+0x88/0xb8
[96549.943794]  schedule_timeout+0x88/0xec
[96549.943849]  rcu_gp_kthread+0x4dc/0x890
[96549.943883]  kthread+0x13c/0x168
[96549.943888]  ret_from_fork+0x10/0x18
[96549.946691] Task dump for CPU 3:
[96549.946699]  (detected by 1, t=1397006 jiffies, g=1470809, q=30)
[96549.946914] sshd            R  running task        0 14548    551 0x00000a00
[96549.947133] Call trace:
[96549.947197]  dump_backtrace+0x0/0x13c
[96549.948058]  show_stack+0x14/0x1c
[96549.948393]  sched_show_task+0xf8/0x104
[96549.948586]  dump_cpu_task+0x40/0x4c
[96549.948747]  rcu_dump_cpu_stacks+0xa0/0xf4
[96549.949023]  rcu_sched_clock_irq+0x6b8/0x95c
[96549.949305]  update_process_times+0x2c/0xac
[96549.949529]  tick_sched_handle+0x4c/0x58
[96549.949655]  tick_sched_timer+0x48/0x88
[96549.949826]  __hrtimer_run_queues+0xe4/0x190
[96549.950015]  hrtimer_interrupt+0xe8/0x224
[96549.950358]  arch_timer_handler_virt+0x34/0x40
[96549.950538]  handle_percpu_devid_irq+0x7c/0x128
[96549.951036]  __handle_domain_irq+0x84/0xc4
[96549.951515]  gic_handle_irq+0xc4/0x168
[96549.951592]  el0_irq_naked+0x4c/0x54
[96549.952007] Task dump for CPU 3:
[96549.952158] sshd            R  running task        0 14548    551 0x00000a02
[96549.952375] Call trace:
[96549.952452]  __switch_to+0x208/0x258
[96549.954962] rcu: rcu_preempt kthread starved for 1397007 jiffies! g1470809 f0x0 RCU_GP_WAIT_FQS(5) ->state=0x0 ->cpu=7
[96549.955526] rcu: RCU grace-period kthread stack dump:
[96549.955665] rcu_preempt     R  running task        0    10      2 0x00000008
[96549.956127] Call trace:
[96549.956382]  __switch_to+0x208/0x258
[96549.956652]  __schedule+0x470/0x618
[96549.956940]  schedule+0x88/0xb8
[96549.957135]  schedule_timeout+0x88/0xec
[96549.958023]  rcu_gp_kthread+0x4dc/0x890
[96549.958691]  kthread+0x13c/0x168
[96549.958996]  ret_from_fork+0x10/0x18
[96549.981500] maitred: Recieved request to set time to 1613684611s, 405436us
[96550.033499] maitred: Successfully set time.
[96550.048437] maitred: Received request to update VM resolv.conf
[96550.363264] maitred: Received request to update VM resolv.conf
[96550.364885] maitred: Host sent empty nameservers list; using default
[96555.930629] maitred: Received request to update VM resolv.conf
[96556.142058] maitred: Received OnHostNetworkChanged request
[105212.417627] maitred: Received request to update VM resolv.conf
[105212.446724] maitred: Host sent empty nameservers list; using default
[105219.863167] maitred: Received request to update VM resolv.conf
[105219.867557] maitred: Received OnHostNetworkChanged request
[108822.700119] virtio_balloon virtio5: Out of puff! Can't get 1 pages
[111843.590215] maitred: Received request to prepare to suspend.
[112479.258390] rcu: INFO: rcu_preempt self-detected stall on CPU
[112479.258781] rcu:    7-...!: (13 ticks this GP) idle=cfa/1/0x4000000000000004 softirq=366138/366139 fqs=0 
[112479.258903]         (t=35184372 jiffies g=1723041 q=5)
[112479.258974] rcu: rcu_preempt kthread starved for 35184372 jiffies! g1723041 f0x0 RCU_GP_WAIT_FQS(5) ->state=0x402 ->cpu=3
[112479.259124] rcu: RCU grace-period kthread stack dump:
[112479.259747] rcu_preempt     I    0    10      2 0x00000008
[112479.259855] Call trace:
[112479.260194]  __switch_to+0x208/0x258
[112479.261315]  __schedule+0x470/0x618
[112479.261376]  schedule+0x88/0xb8
[112479.261426]  schedule_timeout+0x88/0xec
[112479.261530]  rcu_gp_kthread+0x4dc/0x890
[112479.261618]  kthread+0x13c/0x168
[112479.261676]  ret_from_fork+0x10/0x18
[112479.262044] Task dump for CPU 4:
[112479.262195] lxd             R  running task        0   246    215 0x00400000
[112479.262556] Call trace:
[112479.264189]  __switch_to+0x208/0x258
[112479.264258]  0xffffffe7f08a4000
[112479.264434] Task dump for CPU 7:
[112479.264502] sshd            R  running task        0 14948  14942 0x00000a02
[112479.264640] Call trace:
[112479.264686]  dump_backtrace+0x0/0x13c
[112479.264949]  show_stack+0x14/0x1c
[112479.265072]  sched_show_task+0xf8/0x104
[112479.265133]  dump_cpu_task+0x40/0x4c
[112479.265201]  rcu_dump_cpu_stacks+0xa0/0xf4
[112479.265289]  rcu_sched_clock_irq+0x6b8/0x95c
[112479.265397]  update_process_times+0x2c/0xac
[112479.265554]  tick_sched_handle+0x4c/0x58
[112479.265619]  tick_sched_timer+0x48/0x88
[112479.265675]  __hrtimer_run_queues+0xe4/0x190
[112479.265745]  hrtimer_interrupt+0xe8/0x224
[112479.274654]  arch_timer_handler_virt+0x34/0x40
[112479.275215]  handle_percpu_devid_irq+0x7c/0x128
[112479.275756]  __handle_domain_irq+0x84/0xc4
[112479.275881]  gic_handle_irq+0xc4/0x168
[112479.276053]  el1_irq+0xb8/0x180
[112479.276172]  do_raw_spin_lock+0x10/0xe0
[112479.276409]  _raw_spin_lock_bh+0x1c/0x24
[112479.276707]  nf_nat_setup_info+0x708/0x7c8
[112479.276954]  __nf_nat_alloc_null_binding+0x60/0x84
[112479.277228]  nf_nat_inet_fn+0x124/0x1a8
[112479.277614]  nf_nat_ipv4_fn+0x64/0x74
[112479.277897]  nf_nat_ipv4_out+0x18/0xc8
[112479.278378]  nf_hook_slow+0x48/0xd0
[112479.278747]  ip_output+0x120/0x190
[112479.287284]  __ip_queue_xmit+0x390/0x3cc
[112479.288439]  ip_queue_xmit+0x10/0x18
[112479.288683]  __tcp_transmit_skb+0x6ec/0x8c4
[112479.289173]  __tcp_send_ack+0xd0/0x110
[112479.289636]  tcp_send_ack+0x10/0x18
[112479.291024]  tcp_delack_timer_handler+0xc4/0x13c
[112479.291765]  tcp_delack_timer+0x98/0xc4
[112479.296320]  call_timer_fn+0x20/0xa8
[112479.296855]  __run_timers+0x17c/0x210
[112479.297326]  run_timer_softirq+0x20/0x40
[112479.298859]  __do_softirq+0xd4/0x208
[112479.299143]  irq_exit+0x9c/0xa0
[112479.299264]  __handle_domain_irq+0x8c/0xc4
[112479.299366]  gic_handle_irq+0xc4/0x168
[112479.299494]  el1_irq+0xb8/0x180
[112479.299723]  test_range_bit+0xf0/0x15c
[112479.299832]  __do_readpage+0x410/0x784
[112479.299932]  extent_readpages+0x15c/0x238
[112479.300281]  btrfs_readpages+0x18/0x20
[112479.304356]  read_pages+0x68/0x148
[112479.305059]  __do_page_cache_readahead+0xb4/0x198
[112479.308809]  filemap_fault+0x308/0x5fc
[112479.319626]  __do_fault+0x3c/0x178
[112479.319818]  handle_mm_fault+0xf2c/0x117c
[112479.320124]  do_page_fault+0x22c/0x3ec
[112479.320315]  do_translation_fault+0x38/0x4c
[112479.320449]  do_mem_abort+0x3c/0xa4
[112479.320559]  do_el0_ia_bp_hardening+0x9c/0xbc
[112479.320709]  el0_ia+0x18/0x1c
[112479.334638] maitred: Recieved request to set time to 1613735717s, 446754us
[112479.344561] maitred: Successfully set time.
[112479.367741] maitred: Received request to update VM resolv.conf
[112479.379784] maitred: Received request to update VM resolv.conf
[112479.380808] maitred: Host sent empty nameservers list; using default
[112495.862407] maitred: Received request to prepare to suspend.
[113665.995594] rcu: INFO: rcu_preempt self-detected stall on CPU
[113665.995747] rcu: INFO: rcu_preempt self-detected stall on CPU
[113665.996440] rcu:    5-...!: (1 ticks this GP) idle=e26/0/0x1 softirq=367632/367632 fqs=0 
[113665.996675]         (t=1164506 jiffies g=1726701 q=11)
[113665.996682] rcu:    3-...!: (7 GPs behind) idle=e42/0/0x1 softirq=358343/358344 fqs=0 
[113665.999960]         (t=1164506 jiffies g=1726701 q=11)
[113666.000193] rcu: rcu_preempt kthread starved for 1164508 jiffies! g1726701 f0x0 RCU_GP_WAIT_FQS(5) ->state=0x0 ->cpu=6
[113666.001230] rcu: rcu_preempt kthread starved for 1164508 jiffies! g1726701 f0x0 RCU_GP_WAIT_FQS(5) ->state=0x0 ->cpu=6
[113666.001402] rcu: RCU grace-period kthread stack dump:
[113666.001406] rcu_preempt     R  running task        0    10      2 0x00000008
[113666.003697] Call trace:
[113666.006804]  __switch_to+0x208/0x258
[113666.006914]  __schedule+0x470/0x618
[113666.007261] rcu: RCU grace-period kthread stack dump:
[113666.007520]  schedule+0x88/0xb8
[113666.007524]  schedule_timeout+0x88/0xec
[113666.007592]  rcu_gp_kthread+0x4dc/0x890
[113666.007626]  kthread+0x13c/0x168
[113666.007637]  ret_from_fork+0x10/0x18
[113666.007788] rcu_preempt     R  running task        0    10      2 0x00000008
[113666.007880] Task dump for CPU 0:
[113666.007883] kworker/0:1     R  running task        0 16659      2 0x00000208
[113666.008134] Workqueue: events_freezable update_balloon_size_func
[113666.026517] Call trace:
[113666.027048] Call trace:
[113666.027177]  __switch_to+0x208/0x258
[113666.027184]  __schedule+0x470/0x618
[113666.027186]  preempt_schedule_irq+0x4c/0x78
[113666.027188]  arm64_preempt_schedule_irq+0x1c/0x24
[113666.027190]  el1_irq+0xd0/0x180
[113666.027194]  vp_notify+0x14/0x18
[113666.027196]  tell_host+0x58/0xe8
[113666.027197]  update_balloon_size_func+0x1e4/0x270
[113666.027352]  process_one_work+0x174/0x2a4
[113666.027362]  worker_thread+0x238/0x3e4
[113666.027524]  __switch_to+0x208/0x258
[113666.027529]  __schedule+0x470/0x618
[113666.027532]  schedule+0x88/0xb8
[113666.027535]  schedule_timeout+0x88/0xec
[113666.027539]  rcu_gp_kthread+0x4dc/0x890
[113666.027543]  kthread+0x13c/0x168
[113666.027546]  ret_from_fork+0x10/0x18
[113666.045131]  kthread+0x13c/0x168
[113666.045749]  ret_from_fork+0x10/0x18
[113666.045943] Task dump for CPU 3:
[113666.046354] swapper/3       R  running task        0     0      1 0x0000000a
[113666.047709] Call trace:
[113666.047867]  __switch_to+0x208/0x258
[113666.048034]  0x1
[113666.048136] Task dump for CPU 5:
[113666.049480] swapper/5       R  running task        0     0      1 0x0000002a
[113666.049769] Call trace:
[113666.049900]  dump_backtrace+0x0/0x13c
[113666.050354]  show_stack+0x14/0x1c
[113666.050941]  sched_show_task+0xf8/0x104
[113666.051328]  dump_cpu_task+0x40/0x4c
[113666.054157]  rcu_dump_cpu_stacks+0xa0/0xf4
[113666.055057]  rcu_sched_clock_irq+0x6b8/0x95c
[113666.055579]  update_process_times+0x2c/0xac
[113666.056110]  tick_sched_handle+0x4c/0x58
[113666.057121]  tick_sched_timer+0x48/0x88
[113666.057574]  __hrtimer_run_queues+0xe4/0x190
[113666.059377]  hrtimer_interrupt+0xe8/0x224
[113666.063520]  arch_timer_handler_virt+0x34/0x40
[113666.065748]  handle_percpu_devid_irq+0x7c/0x128
[113666.072899]  __handle_domain_irq+0x84/0xc4
[113666.073959]  gic_handle_irq+0xc4/0x168
[113666.075120]  el1_irq+0xb8/0x180
[113666.076230]  arch_cpu_idle+0x10/0x18
[113666.077530]  cpu_startup_entry+0x20/0x24
[113666.078721]  secondary_start_kernel+0x148/0x154
[113666.079756] Task dump for CPU 3:
[113666.079978] swapper/3       R  running task        0     0      1 0x0000000a
[113666.080573] Call trace:
[113666.080660]  dump_backtrace+0x0/0x13c
[113666.080769]  show_stack+0x14/0x1c
[113666.080872]  sched_show_task+0xf8/0x104
[113666.080975]  dump_cpu_task+0x40/0x4c
[113666.081080]  rcu_dump_cpu_stacks+0xa0/0xf4
[113666.081184]  rcu_sched_clock_irq+0x6b8/0x95c
[113666.081372]  update_process_times+0x2c/0xac
[113666.081512]  tick_sched_handle+0x4c/0x58
[113666.081645]  tick_sched_timer+0x48/0x88
[113666.081760]  __hrtimer_run_queues+0xe4/0x190
[113666.081893]  hrtimer_interrupt+0xe8/0x224
[113666.082006]  arch_timer_handler_virt+0x34/0x40
[113666.082146]  handle_percpu_devid_irq+0x7c/0x128
[113666.082287]  __handle_domain_irq+0x84/0xc4
[113666.082420]  gic_handle_irq+0xc4/0x168
[113666.082561]  el1_irq+0xb8/0x180
[113666.082671]  arch_cpu_idle+0x10/0x18
[113666.082788]  cpu_startup_entry+0x20/0x24
[113666.082893]  secondary_start_kernel+0x148/0x154
[113666.083030] Task dump for CPU 5:
[113666.083131] swapper/5       R  running task        0     0      1 0x0000002a
[113666.083315] Call trace:
[113666.083412]  __switch_to+0x208/0x258
[113667.069790] maitred: Recieved request to set time to 1613736904s, 167059us
[113667.079057] maitred: Successfully set time.
[113667.083250] maitred: Received request to update VM resolv.conf
[113667.090684] maitred: Received request to update VM resolv.conf
[113667.091131] maitred: Host sent empty nameservers list; using default
[113694.157092] maitred: Received request to update VM resolv.conf
[113694.189687] maitred: Received OnHostNetworkChanged request
[113806.028950] maitred: Received request to update VM resolv.conf
[113806.029782] maitred: Host sent empty nameservers list; using default
[113863.846544] maitred: Received request to update VM resolv.conf
[113863.869427] maitred: Received OnHostNetworkChanged request
[114295.887307] maitred: Received request to prepare to suspend.
[115850.038513] rcu: INFO: rcu_preempt detected stalls on CPUs/tasks:
[115850.038638] rcu: INFO: rcu_preempt detected stalls on CPUs/tasks:
[115850.038802] rcu:    2-...!: (1 GPs behind) idle=612/1/0x4000000000000002 softirq=373620/373620 fqs=1 
[115850.039466]         (detected by 6, t=1554054 jiffies, g=1731381, q=29)
[115850.039613] rcu:    2-...!: (1 GPs behind) idle=612/1/0x4000000000000002 softirq=373620/373620 fqs=2 
[115850.039618]         (detected by 5, t=1554054 jiffies, g=1731381, q=29)
[115850.044539] Task dump for CPU 2:
[115850.044732] kworker/2:0     R  running task        0 16307      2 0x0000022a
[115850.045208] Workqueue:  0x0 (events)
[115850.045420] Call trace:
[115850.045561]  __switch_to+0x208/0x258
[115850.045706]  0xffffffe7f08a4000
[115850.045859] Task dump for CPU 2:
[115850.048825] kworker/2:0     R  running task        0 16307      2 0x0000022a
[115850.049284] Workqueue:  0x0 (events)
[115850.050111] Call trace:
[115850.050331]  __switch_to+0x208/0x258
[115850.050667]  0xffffffe7f08a4000
[115850.052955] maitred: Recieved request to set time to 1613739087s, 886707us
[115850.060241] maitred: Successfully set time.
[115850.067479] maitred: Received request to update VM resolv.conf
[115850.068297] maitred: Host sent empty nameservers list; using default
[115860.883551] maitred: Received request to prepare to suspend.
[120181.373286] maitred: Recieved request to set time to 1613743419s, 134842us
[120181.382397] maitred: Successfully set time.
[120181.413441] maitred: Received request to update VM resolv.conf
[120181.420089] maitred: Host sent empty nameservers list; using default
[120204.716661] maitred: Received request to update VM resolv.conf
[120204.744252] maitred: Received OnHostNetworkChanged request
[120286.219763] maitred: Received request to update VM resolv.conf
[120286.228007] maitred: Host sent empty nameservers list; using default
[120290.384686] maitred: Received request to update VM resolv.conf
[120290.398764] maitred: Received OnHostNetworkChanged request
[122494.595413] maitred: Received request to prepare to suspend.
[123825.527504] maitred: Recieved request to set time to 1613747028s, 91457us
[123825.554428] maitred: Successfully set time.
[123825.609275] maitred: Received request to update VM resolv.conf
[123825.616691] maitred: Received request to update VM resolv.conf
[123825.617228] maitred: Host sent empty nameservers list; using default
[123825.800690] maitred: Received request to prepare to suspend.
[123952.774214] maitred: Recieved request to set time to 1613747155s, 342115us
[123952.799065] maitred: Successfully set time.
[123952.803320] maitred: Received request to update VM resolv.conf
[123952.804290] maitred: Host sent empty nameservers list; using default
[123954.742975] maitred: Received request to prepare to suspend.
[129849.841542] maitred: Recieved request to set time to 1613753052s, 424849us
[129849.847239] maitred: Successfully set time.
[129849.854409] maitred: Received request to update VM resolv.conf
[129849.856383] maitred: Host sent empty nameservers list; using default
[129856.407549] maitred: Received request to update VM resolv.conf
[129856.417861] maitred: Received OnHostNetworkChanged request
[130846.965302] maitred: Received request to update VM resolv.conf
[130846.976635] maitred: Host sent empty nameservers list; using default
[130852.311906] maitred: Received request to update VM resolv.conf
[130852.329298] maitred: Received OnHostNetworkChanged request
[141132.116355] virtio_balloon virtio5: Out of puff! Can't get 1 pages
[144819.911898] maitred: Received request to prepare to suspend.
[144956.707862] maitred: Recieved request to set time to 1613768157s, 315850us
[144956.709159] maitred: Successfully set time.
[144956.749938] maitred: Received request to update VM resolv.conf
[144956.764847] maitred: Received request to update VM resolv.conf
[144956.765310] maitred: Host sent empty nameservers list; using default
[144960.487967] maitred: Received request to update VM resolv.conf
[144960.502307] maitred: Received OnHostNetworkChanged request
[144962.399761] maitred: Received request to update VM resolv.conf
[145064.542609] maitred: Received request to update VM resolv.conf
[145064.561591] maitred: Host sent empty nameservers list; using default
[145067.726329] maitred: Received request to update VM resolv.conf
[145067.739782] maitred: Received OnHostNetworkChanged request
```

## ```dmesg``` output (Native Developer Mode Shell, after several hours)
```
# dmesg
[105845.885542] ath: Country alpha2 being used: DE
[105845.885545] ath: Regpair used: 0x37
[105845.885549] ath: regdomain 0x8114 dynamically updated by country element
[105845.907329] wlan0: dropped frame to 00:09:4f:bd:fb:05 (unauthorized port)
[105901.022848] wlan0: deauthenticating from 00:09:4f:bd:fb:05 by local choice (Reason: 3=DEAUTH_LEAVING)
[105901.044813] wlan0: authenticate with 1a:4e:16:b4:4a:bb
[105901.095195] wlan0: send auth to 1a:4e:16:b4:4a:bb (try 1/3)
[105902.460813] wlan0: send auth to 1a:4e:16:b4:4a:bb (try 2/3)
[105903.079938] wlan0: authenticated
[105903.184287] wlan0: associate with 1a:4e:16:b4:4a:bb (try 1/3)
[105903.192037] wlan0: RX AssocResp from 1a:4e:16:b4:4a:bb (capab=0x401 status=0 aid=1)
[105903.195840] wlan0: associated
[106067.640661] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 5644800
[106067.640679] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 44100, format 10
[106067.640686] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 44100, format 10
[106067.640940] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x1
[106067.641010] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[106067.641021] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[106097.651869] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[106097.651897] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[106097.651911] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x8
[106097.950053] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 5644800
[106097.950072] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 44100, format 10
[106097.950078] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 44100, format 10
[106097.950413] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x1
[106097.950505] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[106097.950523] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[106113.030434] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[106113.030461] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[106113.030472] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x8
[106208.810064] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 5644800
[106208.810092] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 44100, format 10
[106208.810103] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 44100, format 10
[106208.810828] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x1
[106208.810924] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[106208.810942] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[106224.091278] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[106224.091305] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[106224.091318] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x8
[106241.143465] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 5644800
[106241.143486] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 44100, format 10
[106241.143496] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 44100, format 10
[106241.143978] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x1
[106241.144061] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[106241.144078] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[106256.363399] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[106256.363423] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[106256.363433] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x8
[106306.308730] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 5644800
[106306.308756] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 44100, format 10
[106306.308766] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 44100, format 10
[106306.309292] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x1
[106306.309383] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[106306.309401] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[106414.133536] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[106414.133558] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[106414.133567] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x8
[106684.539390] low_mem_check: 3 callbacks suppressed
[106684.539397] entering low_mem (avail RAM = 206844 kB, avail swap 827388 kB, avail file 0 kB, anon mem: 1447540 kB)
[106691.734785] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 6144000
[106691.734815] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 48000, format 10
[106691.734833] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 48000, format 10
[106691.735636] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x1
[106691.735731] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[106691.735762] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[106852.981595] low_mem_check: 1 callbacks suppressed
[106852.981603] entering low_mem (avail RAM = 206708 kB, avail swap 826836 kB, avail file 0 kB, anon mem: 1450472 kB)
[106854.772777] low_mem_check: 5 callbacks suppressed
[106854.772785] entering low_mem (avail RAM = 206660 kB, avail swap 820896 kB, avail file 1436 kB, anon mem: 1453752 kB)
[106857.141156] low_mem_check: 1 callbacks suppressed
[106857.141163] entering low_mem (avail RAM = 206776 kB, avail swap 766904 kB, avail file 11420 kB, anon mem: 1405780 kB)
[106858.933047] low_mem_check: 1 callbacks suppressed
[106858.933053] entering low_mem (avail RAM = 206688 kB, avail swap 773368 kB, avail file 13348 kB, anon mem: 1403580 kB)
[106859.973963] low_mem_check: 9 callbacks suppressed
[106859.973970] entering low_mem (avail RAM = 206644 kB, avail swap 781084 kB, avail file 0 kB, anon mem: 1413816 kB)
[106862.078418] low_mem_check: 1 callbacks suppressed
[106862.078430] entering low_mem (avail RAM = 206500 kB, avail swap 824952 kB, avail file 264 kB, anon mem: 1440104 kB)
[106867.705118] low_mem_check: 6 callbacks suppressed
[106867.705124] entering low_mem (avail RAM = 206628 kB, avail swap 781716 kB, avail file 0 kB, anon mem: 1416828 kB)
[106870.246743] low_mem_check: 5 callbacks suppressed
[106870.246750] entering low_mem (avail RAM = 206664 kB, avail swap 782044 kB, avail file 0 kB, anon mem: 1411824 kB)
[106873.023662] low_mem_check: 1 callbacks suppressed
[106873.023670] entering low_mem (avail RAM = 206668 kB, avail swap 783836 kB, avail file 0 kB, anon mem: 1404908 kB)
[107347.044674] low_mem_check: 1 callbacks suppressed
[107347.044682] entering low_mem (avail RAM = 206528 kB, avail swap 812124 kB, avail file 0 kB, anon mem: 1434064 kB)
[107348.377380] low_mem_check: 1 callbacks suppressed
[107348.377386] entering low_mem (avail RAM = 206300 kB, avail swap 765912 kB, avail file 0 kB, anon mem: 1368588 kB)
[107449.036058] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[107449.036081] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[107449.036089] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x8
[107464.197606] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 6144000
[107464.197635] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 48000, format 10
[107464.197650] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 48000, format 10
[107464.198099] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x1
[107464.198186] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[107464.198205] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[107484.199681] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[107484.199704] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[107484.199712] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x8
[108197.648517] low_mem_check: 3 callbacks suppressed
[108197.648522] entering low_mem (avail RAM = 206708 kB, avail swap 817228 kB, avail file 2404 kB, anon mem: 1612772 kB)
[108921.692705] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 6144000
[108921.692725] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 48000, format 10
[108921.692734] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 48000, format 10
[108921.693038] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x1
[108921.693103] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[108921.693117] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[108936.051074] low_mem_check: 10 callbacks suppressed
[108936.051083] entering low_mem (avail RAM = 206844 kB, avail swap 825096 kB, avail file 0 kB, anon mem: 1507492 kB)
[108937.130556] low_mem_check: 1 callbacks suppressed
[108937.130562] entering low_mem (avail RAM = 206760 kB, avail swap 825352 kB, avail file 0 kB, anon mem: 1506564 kB)
[108938.544953] low_mem_check: 5 callbacks suppressed
[108938.544961] entering low_mem (avail RAM = 206832 kB, avail swap 826376 kB, avail file 0 kB, anon mem: 1505552 kB)
[108940.670032] low_mem_check: 4 callbacks suppressed
[108940.670040] entering low_mem (avail RAM = 206720 kB, avail swap 826888 kB, avail file 0 kB, anon mem: 1502300 kB)
[108941.695191] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[108941.695218] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[108941.695230] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x8
[108950.639848] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 6144000
[108950.639872] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 48000, format 10
[108950.639880] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 48000, format 10
[108950.640337] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x1
[108950.640424] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[108950.640443] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[108970.643197] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[108970.643230] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[108970.643298] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x8
[109105.434810] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 6144000
[109105.434828] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 48000, format 10
[109105.434836] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 48000, format 10
[109105.435136] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x1
[109105.435232] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[109105.435272] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[109137.809035] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[109137.809058] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[109137.809067] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x8
[109289.328380] low_mem_check: 1 callbacks suppressed
[109289.328386] entering low_mem (avail RAM = 206768 kB, avail swap 825972 kB, avail file 0 kB, anon mem: 1517412 kB)
[109373.140280] low_mem_check: 1 callbacks suppressed
[109373.140285] entering low_mem (avail RAM = 206452 kB, avail swap 825820 kB, avail file 0 kB, anon mem: 1538588 kB)
[109377.373723] low_mem_check: 4 callbacks suppressed
[109377.373728] entering low_mem (avail RAM = 206712 kB, avail swap 793048 kB, avail file 6988 kB, anon mem: 1490208 kB)
[109381.801822] low_mem_check: 1 callbacks suppressed
[109381.801828] entering low_mem (avail RAM = 206748 kB, avail swap 812748 kB, avail file 3564 kB, anon mem: 1525552 kB)
[109557.250870] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 6144000
[109557.250903] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 48000, format 10
[109557.250912] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 48000, format 10
[109557.251502] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x1
[109557.251592] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[109557.251608] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[109617.689842] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[109617.689888] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[109617.689902] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x8
[109673.210088] low_mem_check: 14 callbacks suppressed
[109673.210094] entering low_mem (avail RAM = 206840 kB, avail swap 827368 kB, avail file 0 kB, anon mem: 1583372 kB)
[109677.443598] low_mem_check: 4 callbacks suppressed
[109677.443604] entering low_mem (avail RAM = 206692 kB, avail swap 771420 kB, avail file 0 kB, anon mem: 1525636 kB)
[109685.112519] low_mem_check: 8 callbacks suppressed
[109685.112526] entering low_mem (avail RAM = 206832 kB, avail swap 788876 kB, avail file 5992 kB, anon mem: 1536192 kB)
[109686.339935] low_mem_check: 1 callbacks suppressed
[109686.339942] entering low_mem (avail RAM = 206620 kB, avail swap 816940 kB, avail file 0 kB, anon mem: 1568836 kB)
[109737.381370] low_mem_check: 5 callbacks suppressed
[109737.381376] entering low_mem (avail RAM = 206840 kB, avail swap 827620 kB, avail file 0 kB, anon mem: 1585484 kB)
[109739.044556] low_mem_check: 7 callbacks suppressed
[109739.044562] entering low_mem (avail RAM = 206736 kB, avail swap 812636 kB, avail file 0 kB, anon mem: 1583660 kB)
[109741.701732] low_mem_check: 1 callbacks suppressed
[109741.701738] entering low_mem (avail RAM = 206648 kB, avail swap 822108 kB, avail file 0 kB, anon mem: 1582824 kB)
[109743.195863] low_mem_check: 3 callbacks suppressed
[109743.195871] entering low_mem (avail RAM = 206712 kB, avail swap 803252 kB, avail file 0 kB, anon mem: 1563928 kB)
[109747.302544] low_mem_check: 7 callbacks suppressed
[109747.302549] entering low_mem (avail RAM = 206720 kB, avail swap 805300 kB, avail file 0 kB, anon mem: 1563020 kB)
[109781.077649] low_mem_check: 2 callbacks suppressed
[109781.077655] entering low_mem (avail RAM = 206844 kB, avail swap 827384 kB, avail file 0 kB, anon mem: 1595192 kB)
[109797.125103] low_mem_check: 1 callbacks suppressed
[109797.125113] entering low_mem (avail RAM = 206776 kB, avail swap 808364 kB, avail file 0 kB, anon mem: 1535956 kB)
[109804.036219] low_mem_check: 3 callbacks suppressed
[109804.036225] entering low_mem (avail RAM = 206836 kB, avail swap 809132 kB, avail file 0 kB, anon mem: 1530684 kB)
[109852.529402] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 6144000
[109852.529427] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 48000, format 10
[109852.529437] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 48000, format 10
[109852.529809] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x1
[109852.529914] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[109852.529929] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[109873.047558] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[109873.047581] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[109873.047591] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x8
[109898.059682] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 6144000
[109898.059706] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 48000, format 10
[109898.059717] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 48000, format 10
[109898.060300] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x1
[109898.060393] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[109898.060409] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[109898.754221] low_mem_check: 3 callbacks suppressed
[109898.754227] entering low_mem (avail RAM = 206840 kB, avail swap 827368 kB, avail file 0 kB, anon mem: 1595128 kB)
[109900.298139] low_mem_check: 8 callbacks suppressed
[109900.298147] entering low_mem (avail RAM = 206800 kB, avail swap 791016 kB, avail file 6728 kB, anon mem: 1561948 kB)
[109901.829122] low_mem_check: 1 callbacks suppressed
[109901.829128] entering low_mem (avail RAM = 206612 kB, avail swap 785228 kB, avail file 10308 kB, anon mem: 1567200 kB)
[109902.845485] low_mem_check: 1 callbacks suppressed
[109902.845493] entering low_mem (avail RAM = 206760 kB, avail swap 806244 kB, avail file 5200 kB, anon mem: 1572864 kB)
[109904.171353] low_mem_check: 1 callbacks suppressed
[109904.171360] entering low_mem (avail RAM = 206684 kB, avail swap 808248 kB, avail file 4624 kB, anon mem: 1574664 kB)
[109907.132043] low_mem_check: 4 callbacks suppressed
[109907.132050] entering low_mem (avail RAM = 206776 kB, avail swap 796536 kB, avail file 5512 kB, anon mem: 1546372 kB)
[109910.046341] low_mem_check: 15 callbacks suppressed
[109910.046346] entering low_mem (avail RAM = 206640 kB, avail swap 781756 kB, avail file 11204 kB, anon mem: 1534912 kB)
[109915.858520] low_mem_check: 5 callbacks suppressed
[109915.858526] entering low_mem (avail RAM = 206628 kB, avail swap 748532 kB, avail file 19496 kB, anon mem: 1514968 kB)
[109917.787018] low_mem_check: 7 callbacks suppressed
[109917.787023] entering low_mem (avail RAM = 206844 kB, avail swap 750204 kB, avail file 16 kB, anon mem: 1502080 kB)
[109918.727359] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[109918.727378] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[109918.727386] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x8
[109918.940206] low_mem_check: 3 callbacks suppressed
[109918.940212] entering low_mem (avail RAM = 206596 kB, avail swap 754732 kB, avail file 17916 kB, anon mem: 1516144 kB)
[109918.947523] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 5644800
[109918.947543] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 44100, format 10
[109918.947555] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 44100, format 10
[109918.947884] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x1
[109918.947962] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[109918.947984] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[109920.016319] low_mem_check: 1 callbacks suppressed
[109920.016325] entering low_mem (avail RAM = 206700 kB, avail swap 759596 kB, avail file 0 kB, anon mem: 1496692 kB)
[109922.645497] entering low_mem (avail RAM = 206672 kB, avail swap 767244 kB, avail file 0 kB, anon mem: 1497236 kB)
[109924.033056] low_mem_check: 3 callbacks suppressed
[109924.033061] entering low_mem (avail RAM = 206684 kB, avail swap 768524 kB, avail file 6884 kB, anon mem: 1510520 kB)
[109933.442672] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[109933.442701] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[109933.442715] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x8
[109941.293948] low_mem_check: 2 callbacks suppressed
[109941.293954] entering low_mem (avail RAM = 206516 kB, avail swap 728232 kB, avail file 24456 kB, anon mem: 1496620 kB)
[109942.959982] low_mem_check: 2 callbacks suppressed
[109942.959988] entering low_mem (avail RAM = 206680 kB, avail swap 728160 kB, avail file 21552 kB, anon mem: 1494032 kB)
[109944.096209] low_mem_check: 1 callbacks suppressed
[109944.096215] entering low_mem (avail RAM = 206332 kB, avail swap 725848 kB, avail file 24872 kB, anon mem: 1492380 kB)
[109959.285080] low_mem_check: 5 callbacks suppressed
[109959.285086] entering low_mem (avail RAM = 205136 kB, avail swap 715000 kB, avail file 26388 kB, anon mem: 1499692 kB)
[109966.160655] low_mem_check: 1 callbacks suppressed
[109966.160660] entering low_mem (avail RAM = 206576 kB, avail swap 767952 kB, avail file 14588 kB, anon mem: 1534664 kB)
[109970.228935] low_mem_check: 1 callbacks suppressed
[109970.228942] entering low_mem (avail RAM = 206608 kB, avail swap 753568 kB, avail file 18216 kB, anon mem: 1523856 kB)
[109974.800933] low_mem_check: 2 callbacks suppressed
[109974.800939] entering low_mem (avail RAM = 206452 kB, avail swap 752908 kB, avail file 18228 kB, anon mem: 1529068 kB)
[109975.969505] low_mem_check: 3 callbacks suppressed
[109975.969510] entering low_mem (avail RAM = 206752 kB, avail swap 750876 kB, avail file 0 kB, anon mem: 1525892 kB)
[109979.947246] low_mem_check: 4 callbacks suppressed
[109979.947297] entering low_mem (avail RAM = 206840 kB, avail swap 750876 kB, avail file 0 kB, anon mem: 1523808 kB)
[109984.426681] low_mem_check: 3 callbacks suppressed
[109984.426687] entering low_mem (avail RAM = 206716 kB, avail swap 751900 kB, avail file 16384 kB, anon mem: 1512344 kB)
[109987.401898] low_mem_check: 1 callbacks suppressed
[109987.401907] entering low_mem (avail RAM = 205772 kB, avail swap 752388 kB, avail file 17676 kB, anon mem: 1526256 kB)
[110197.765029] low_mem_check: 1 callbacks suppressed
[110197.765034] entering low_mem (avail RAM = 206844 kB, avail swap 827388 kB, avail file 0 kB, anon mem: 1534584 kB)
[110234.744065] low_mem_check: 1 callbacks suppressed
[110234.744072] entering low_mem (avail RAM = 206792 kB, avail swap 804852 kB, avail file 0 kB, anon mem: 1514776 kB)
[110267.648790] low_mem_check: 5 callbacks suppressed
[110267.648796] entering low_mem (avail RAM = 206812 kB, avail swap 827500 kB, avail file 0 kB, anon mem: 1536204 kB)
[110306.156783] low_mem_check: 2 callbacks suppressed
[110306.156788] entering low_mem (avail RAM = 206844 kB, avail swap 827388 kB, avail file 0 kB, anon mem: 1520072 kB)
[110327.276716] low_mem_check: 1 callbacks suppressed
[110327.276722] entering low_mem (avail RAM = 206768 kB, avail swap 826364 kB, avail file 0 kB, anon mem: 1504024 kB)
[110345.438761] low_mem_check: 5 callbacks suppressed
[110345.438767] entering low_mem (avail RAM = 205472 kB, avail swap 821892 kB, avail file 0 kB, anon mem: 1501844 kB)
[110350.053147] low_mem_check: 3 callbacks suppressed
[110350.053156] entering low_mem (avail RAM = 206640 kB, avail swap 821984 kB, avail file 0 kB, anon mem: 1506608 kB)
[110353.010028] low_mem_check: 3 callbacks suppressed
[110353.010033] entering low_mem (avail RAM = 206548 kB, avail swap 823520 kB, avail file 0 kB, anon mem: 1492208 kB)
[110355.084465] low_mem_check: 3 callbacks suppressed
[110355.084471] entering low_mem (avail RAM = 206528 kB, avail swap 826120 kB, avail file 0 kB, anon mem: 1502460 kB)
[110357.645832] entering low_mem (avail RAM = 206684 kB, avail swap 814936 kB, avail file 0 kB, anon mem: 1488564 kB)
[110358.755762] low_mem_check: 1 callbacks suppressed
[110358.755774] entering low_mem (avail RAM = 206668 kB, avail swap 815192 kB, avail file 0 kB, anon mem: 1487972 kB)
[110360.156077] low_mem_check: 4 callbacks suppressed
[110360.156083] entering low_mem (avail RAM = 206372 kB, avail swap 765240 kB, avail file 0 kB, anon mem: 1450240 kB)
[110362.558439] binder: undelivered transaction 12045378, process died.
[110383.156994] low_mem_check: 7 callbacks suppressed
[110383.157002] entering low_mem (avail RAM = 206752 kB, avail swap 769980 kB, avail file 3480 kB, anon mem: 1431380 kB)
[110384.168337] entering low_mem (avail RAM = 206708 kB, avail swap 769980 kB, avail file 3108 kB, anon mem: 1434668 kB)
[110386.446658] low_mem_check: 6 callbacks suppressed
[110386.446665] entering low_mem (avail RAM = 206624 kB, avail swap 770492 kB, avail file 3196 kB, anon mem: 1433212 kB)
[110394.406207] low_mem_check: 1 callbacks suppressed
[110394.406215] entering low_mem (avail RAM = 206768 kB, avail swap 778172 kB, avail file 12228 kB, anon mem: 1447228 kB)
[110396.007122] low_mem_check: 2 callbacks suppressed
[110396.007129] entering low_mem (avail RAM = 206696 kB, avail swap 793276 kB, avail file 8380 kB, anon mem: 1458076 kB)
[110400.117827] low_mem_check: 7 callbacks suppressed
[110400.117833] entering low_mem (avail RAM = 206796 kB, avail swap 813272 kB, avail file 0 kB, anon mem: 1461176 kB)
[110401.708223] low_mem_check: 6 callbacks suppressed
[110401.708229] entering low_mem (avail RAM = 206736 kB, avail swap 807280 kB, avail file 0 kB, anon mem: 1426500 kB)
[110403.632523] low_mem_check: 4 callbacks suppressed
[110403.632530] entering low_mem (avail RAM = 206692 kB, avail swap 792944 kB, avail file 8456 kB, anon mem: 1416396 kB)
[110410.720646] low_mem_check: 5 callbacks suppressed
[110410.720653] entering low_mem (avail RAM = 206432 kB, avail swap 708280 kB, avail file 29364 kB, anon mem: 1357804 kB)
[110411.731862] low_mem_check: 2 callbacks suppressed
[110411.731867] entering low_mem (avail RAM = 206800 kB, avail swap 698568 kB, avail file 29720 kB, anon mem: 1337932 kB)
[110445.537884] low_mem_check: 14 callbacks suppressed
[110445.537889] entering low_mem (avail RAM = 206328 kB, avail swap 728584 kB, avail file 24184 kB, anon mem: 1374700 kB)
[110446.919517] binder: undelivered transaction 12054923, process died.
[110447.055488] low_mem_check: 6 callbacks suppressed
[110447.055495] entering low_mem (avail RAM = 206820 kB, avail swap 725736 kB, avail file 8292 kB, anon mem: 1350456 kB)
[110447.761074] binder: 1333:1406 transaction failed 29189/-22, size 12760-0 line 3000
[110448.081418] low_mem_check: 13 callbacks suppressed
[110448.081424] entering low_mem (avail RAM = 206708 kB, avail swap 725812 kB, avail file 22268 kB, anon mem: 1355548 kB)
[110451.272537] low_mem_check: 1 callbacks suppressed
[110451.272572] entering low_mem (avail RAM = 206392 kB, avail swap 731612 kB, avail file 23492 kB, anon mem: 1362244 kB)
[110454.260322] low_mem_check: 1 callbacks suppressed
[110454.260327] entering low_mem (avail RAM = 206824 kB, avail swap 730908 kB, avail file 0 kB, anon mem: 1352748 kB)
[110475.171433] low_mem_check: 1 callbacks suppressed
[110475.171440] entering low_mem (avail RAM = 205432 kB, avail swap 738148 kB, avail file 17812 kB, anon mem: 1355020 kB)
[110495.080842] low_mem_check: 6 callbacks suppressed
[110495.080849] entering low_mem (avail RAM = 206724 kB, avail swap 743356 kB, avail file 20888 kB, anon mem: 1375348 kB)
[110498.652305] low_mem_check: 1 callbacks suppressed
[110498.652311] entering low_mem (avail RAM = 206684 kB, avail swap 766112 kB, avail file 7948 kB, anon mem: 1382108 kB)
[110704.626338] low_mem_check: 1 callbacks suppressed
[110704.626343] entering low_mem (avail RAM = 206844 kB, avail swap 827380 kB, avail file 0 kB, anon mem: 1520044 kB)
[110705.666321] low_mem_check: 4 callbacks suppressed
[110705.666326] entering low_mem (avail RAM = 206788 kB, avail swap 810844 kB, avail file 0 kB, anon mem: 1500816 kB)
[110707.272551] low_mem_check: 6 callbacks suppressed
[110707.272557] entering low_mem (avail RAM = 206668 kB, avail swap 799996 kB, avail file 0 kB, anon mem: 1503556 kB)
[110708.547023] low_mem_check: 1 callbacks suppressed
[110708.547030] entering low_mem (avail RAM = 206732 kB, avail swap 776660 kB, avail file 0 kB, anon mem: 1474320 kB)
[110709.694660] low_mem_check: 3 callbacks suppressed
[110709.694668] entering low_mem (avail RAM = 206720 kB, avail swap 777848 kB, avail file 0 kB, anon mem: 1479036 kB)
[110709.791851] binder: 2443:2520 transaction failed 29189/-22, size 12760-0 line 3000
[110711.033787] low_mem_check: 3 callbacks suppressed
[110711.033793] entering low_mem (avail RAM = 206820 kB, avail swap 776328 kB, avail file 3464 kB, anon mem: 1471820 kB)
[110714.633453] low_mem_check: 1 callbacks suppressed
[110714.633459] entering low_mem (avail RAM = 206836 kB, avail swap 742940 kB, avail file 3532 kB, anon mem: 1449736 kB)
[110717.535993] low_mem_check: 4 callbacks suppressed
[110717.535998] entering low_mem (avail RAM = 206796 kB, avail swap 770004 kB, avail file 14296 kB, anon mem: 1466156 kB)
[110723.725117] low_mem_check: 6 callbacks suppressed
[110723.725122] entering low_mem (avail RAM = 206844 kB, avail swap 827388 kB, avail file 0 kB, anon mem: 1523088 kB)
[110731.059512] low_mem_check: 1 callbacks suppressed
[110731.059519] entering low_mem (avail RAM = 206784 kB, avail swap 814676 kB, avail file 3180 kB, anon mem: 1509120 kB)
[110733.163581] low_mem_check: 4 callbacks suppressed
[110733.163588] entering low_mem (avail RAM = 206608 kB, avail swap 798932 kB, avail file 0 kB, anon mem: 1522340 kB)
[110734.511533] low_mem_check: 16 callbacks suppressed
[110734.511538] entering low_mem (avail RAM = 206836 kB, avail swap 765780 kB, avail file 15392 kB, anon mem: 1516832 kB)
[110735.806362] low_mem_check: 3 callbacks suppressed
[110735.806367] entering low_mem (avail RAM = 206636 kB, avail swap 772568 kB, avail file 0 kB, anon mem: 1508016 kB)
[110750.581184] low_mem_check: 11 callbacks suppressed
[110750.581190] entering low_mem (avail RAM = 206844 kB, avail swap 827380 kB, avail file 0 kB, anon mem: 1554588 kB)
[110751.751385] low_mem_check: 1 callbacks suppressed
[110751.751392] entering low_mem (avail RAM = 206360 kB, avail swap 695096 kB, avail file 0 kB, anon mem: 1394224 kB)
[110754.940763] low_mem_check: 2 callbacks suppressed
[110754.940770] entering low_mem (avail RAM = 206800 kB, avail swap 724280 kB, avail file 7632 kB, anon mem: 1380592 kB)
[110778.940584] low_mem_check: 1 callbacks suppressed
[110778.940590] entering low_mem (avail RAM = 206828 kB, avail swap 803136 kB, avail file 6044 kB, anon mem: 1469468 kB)
[110780.641621] low_mem_check: 3 callbacks suppressed
[110780.641627] entering low_mem (avail RAM = 206748 kB, avail swap 757932 kB, avail file 2268 kB, anon mem: 1443348 kB)
[110781.854087] low_mem_check: 1 callbacks suppressed
[110781.854095] entering low_mem (avail RAM = 206812 kB, avail swap 758020 kB, avail file 17308 kB, anon mem: 1453688 kB)
[110783.624858] binder: 3919:4131 transaction failed 29189/-22, size 12760-0 line 3000
[110783.846946] low_mem_check: 4 callbacks suppressed
[110783.846953] entering low_mem (avail RAM = 206836 kB, avail swap 752216 kB, avail file 18784 kB, anon mem: 1447972 kB)
[110787.818172] low_mem_check: 3 callbacks suppressed
[110787.818178] entering low_mem (avail RAM = 206724 kB, avail swap 754840 kB, avail file 7740 kB, anon mem: 1455304 kB)
[110920.181896] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 6144000
[110920.181916] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 48000, format 10
[110920.181926] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 48000, format 10
[110920.183024] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x1
[110920.183089] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[110920.183109] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[110940.183102] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[110940.183126] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[110940.183138] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x8
[112023.319966] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 5644800
[112023.319983] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 44100, format 10
[112023.319990] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 44100, format 10
[112023.320229] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x1
[112023.320326] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[112023.320345] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[112035.675593] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[112035.675628] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[112035.675645] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x8
[112173.879510] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 6144000
[112173.879528] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 48000, format 10
[112173.879534] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 48000, format 10
[112173.879969] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x1
[112173.880071] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[112173.880104] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[112193.962678] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[112193.962710] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[112193.962725] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x8
[112682.019712] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 6144000
[112682.019732] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 48000, format 10
[112682.019739] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 48000, format 10
[112682.020079] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x1
[112682.020169] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[112682.020187] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[112695.462095] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[112695.462117] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[112695.462125] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x8
[112701.827053] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 6144000
[112701.827072] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 48000, format 10
[112701.827079] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 48000, format 10
[112701.827666] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x1
[112701.827734] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[112701.827746] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[112721.911430] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[112721.911450] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[112721.911458] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x8
[112734.401654] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 5644800
[112734.401672] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 44100, format 10
[112734.401680] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 44100, format 10
[112734.402097] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x1
[112734.402170] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[112734.402189] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[112754.447175] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[112754.447198] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[112754.447209] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x8
[112785.278297] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 5644800
[112785.278321] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 44100, format 10
[112785.278333] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 44100, format 10
[112785.278675] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x1
[112785.278757] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[112785.278774] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[112805.328243] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[112805.328303] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[112805.328319] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x8
[113093.484095] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 5644800
[113093.484114] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 44100, format 10
[113093.484121] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 44100, format 10
[113093.484856] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x1
[113093.484937] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[113093.484951] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[113113.531987] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[113113.532007] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[113113.532015] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x8
[115256.015567] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 6144000
[115256.015589] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 48000, format 10
[115256.015598] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 48000, format 10
[115256.015893] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x1
[115256.015950] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[115256.015970] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[115813.588617] low_mem_check: 1 callbacks suppressed
[115813.588624] entering low_mem (avail RAM = 206760 kB, avail swap 827036 kB, avail file 0 kB, anon mem: 1531548 kB)
[117460.292897] low_mem_check: 1 callbacks suppressed
[117460.292903] entering low_mem (avail RAM = 206844 kB, avail swap 827388 kB, avail file 0 kB, anon mem: 1554580 kB)
[117461.974254] low_mem_check: 2 callbacks suppressed
[117461.974709] entering low_mem (avail RAM = 206804 kB, avail swap 797052 kB, avail file 0 kB, anon mem: 1510800 kB)
[117464.464825] low_mem_check: 2 callbacks suppressed
[117464.464833] entering low_mem (avail RAM = 206480 kB, avail swap 779096 kB, avail file 0 kB, anon mem: 1490516 kB)
[117465.434630] binder: release 3919:4131 transaction 12136420 out, still active
[117465.434649] binder: undelivered TRANSACTION_COMPLETE
[117466.374119] binder: 4089:19912 transaction failed 29189/0, size 2360-16 line 2932
[117466.374133] binder: send failed reply for transaction 12136420, target dead
[117467.986303] low_mem_check: 5 callbacks suppressed
[117467.986310] entering low_mem (avail RAM = 206824 kB, avail swap 733628 kB, avail file 23420 kB, anon mem: 1464680 kB)
[117470.486407] low_mem_check: 4 callbacks suppressed
[117470.486413] entering low_mem (avail RAM = 206788 kB, avail swap 737184 kB, avail file 22492 kB, anon mem: 1472260 kB)
[117471.674328] low_mem_check: 9 callbacks suppressed
[117471.674336] entering low_mem (avail RAM = 206692 kB, avail swap 737512 kB, avail file 18864 kB, anon mem: 1473352 kB)
[117472.978653] low_mem_check: 2 callbacks suppressed
[117472.978660] entering low_mem (avail RAM = 206756 kB, avail swap 738952 kB, avail file 22020 kB, anon mem: 1481280 kB)
[117474.086809] low_mem_check: 6 callbacks suppressed
[117474.086815] entering low_mem (avail RAM = 206620 kB, avail swap 738660 kB, avail file 14116 kB, anon mem: 1471252 kB)
[117475.757150] low_mem_check: 6 callbacks suppressed
[117475.757157] entering low_mem (avail RAM = 205776 kB, avail swap 763492 kB, avail file 14904 kB, anon mem: 1500664 kB)
[117476.849582] low_mem_check: 3 callbacks suppressed
[117476.849588] entering low_mem (avail RAM = 206704 kB, avail swap 788684 kB, avail file 0 kB, anon mem: 1495376 kB)
[117478.452733] low_mem_check: 4 callbacks suppressed
[117478.452741] entering low_mem (avail RAM = 206828 kB, avail swap 827572 kB, avail file 0 kB, anon mem: 1549156 kB)
[117481.090334] low_mem_check: 6 callbacks suppressed
[117481.090340] entering low_mem (avail RAM = 206684 kB, avail swap 780664 kB, avail file 0 kB, anon mem: 1493620 kB)
[117485.594786] low_mem_check: 1 callbacks suppressed
[117485.594792] entering low_mem (avail RAM = 206584 kB, avail swap 742216 kB, avail file 21032 kB, anon mem: 1466388 kB)
[117491.393830] low_mem_check: 2 callbacks suppressed
[117491.393835] entering low_mem (avail RAM = 206448 kB, avail swap 821972 kB, avail file 956 kB, anon mem: 1526168 kB)
[118074.405220] low_mem_check: 15 callbacks suppressed
[118074.405231] entering low_mem (avail RAM = 206812 kB, avail swap 826988 kB, avail file 0 kB, anon mem: 1534904 kB)
[118228.394782] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[118228.394807] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[118228.394819] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x8
[118483.304357] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 6144000
[118483.304383] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 48000, format 10
[118483.304396] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 48000, format 10
[118483.304805] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x1
[118483.304887] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[118483.304904] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[118716.569754] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[118716.569790] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[118716.569806] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x8
[119050.946103] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 5644800
[119050.946128] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 44100, format 10
[119050.946141] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 44100, format 10
[119050.946742] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x1
[119050.946841] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[119050.946869] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[119071.004633] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[119071.004667] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[119071.004684] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL1, event 0x8
[119309.547845] binder: 29484:29635 transaction failed 29189/-22, size 12164-0 line 3000
[119309.714569] binder: release 29484:29635 transaction 12158199 out, still active
[119309.714586] binder: undelivered TRANSACTION_COMPLETE
[119310.389474] binder: 4089:13266 transaction failed 29189/0, size 2360-16 line 2932
[119310.389492] binder: send failed reply for transaction 12158199, target dead
[119313.283903] binder_alloc: 3923: binder_alloc_buf, no vma
[119313.283921] binder: 4089:13266 transaction failed 29189/-3, size 76-0 line 3152
[119454.120319] low_mem_check: 9 callbacks suppressed
[119454.120331] entering low_mem (avail RAM = 205884 kB, avail swap 813700 kB, avail file 2204 kB, anon mem: 1565036 kB)
[119455.473406] low_mem_check: 1 callbacks suppressed
[119455.473414] entering low_mem (avail RAM = 206824 kB, avail swap 720828 kB, avail file 26620 kB, anon mem: 1472836 kB)
[119457.133703] entering low_mem (avail RAM = 206776 kB, avail swap 713688 kB, avail file 0 kB, anon mem: 1456188 kB)
[119459.959335] binder: 3983:4198 transaction failed 29189/-22, size 12760-0 line 3000
[119462.149627] low_mem_check: 2 callbacks suppressed
[119462.149633] entering low_mem (avail RAM = 204668 kB, avail swap 713284 kB, avail file 22836 kB, anon mem: 1467136 kB)
[119475.184786] low_mem_check: 3 callbacks suppressed
[119475.184793] entering low_mem (avail RAM = 206724 kB, avail swap 742452 kB, avail file 18276 kB, anon mem: 1492504 kB)
[119505.229523] low_mem_check: 2 callbacks suppressed
[119505.229533] entering low_mem (avail RAM = 206700 kB, avail swap 740516 kB, avail file 19700 kB, anon mem: 1490472 kB)
[119524.108620] low_mem_check: 2 callbacks suppressed
[119524.108625] entering low_mem (avail RAM = 204452 kB, avail swap 740428 kB, avail file 19348 kB, anon mem: 1495616 kB)
[119525.274196] low_mem_check: 4 callbacks suppressed
[119525.274204] entering low_mem (avail RAM = 206692 kB, avail swap 741452 kB, avail file 17000 kB, anon mem: 1490940 kB)
[119526.758575] low_mem_check: 6 callbacks suppressed
[119526.758586] entering low_mem (avail RAM = 206616 kB, avail swap 743244 kB, avail file 18876 kB, anon mem: 1489752 kB)
[119554.479725] low_mem_check: 1 callbacks suppressed
[119554.479731] entering low_mem (avail RAM = 205244 kB, avail swap 748356 kB, avail file 15092 kB, anon mem: 1497564 kB)
[119566.067250] low_mem_check: 1 callbacks suppressed
[119566.067256] entering low_mem (avail RAM = 206824 kB, avail swap 749296 kB, avail file 8340 kB, anon mem: 1506872 kB)
[119567.726399] low_mem_check: 2 callbacks suppressed
[119567.726405] entering low_mem (avail RAM = 206780 kB, avail swap 752408 kB, avail file 0 kB, anon mem: 1508856 kB)
[119815.136958] low_mem_check: 1 callbacks suppressed
[119815.136965] entering low_mem (avail RAM = 206796 kB, avail swap 746240 kB, avail file 20236 kB, anon mem: 1495964 kB)
[119865.998032] low_mem_check: 1 callbacks suppressed
[119865.998038] entering low_mem (avail RAM = 206828 kB, avail swap 728996 kB, avail file 0 kB, anon mem: 1472824 kB)
[119871.243762] low_mem_check: 1 callbacks suppressed
[119871.243769] entering low_mem (avail RAM = 206672 kB, avail swap 710320 kB, avail file 26432 kB, anon mem: 1449204 kB)
[119872.275136] low_mem_check: 3 callbacks suppressed
[119872.275143] entering low_mem (avail RAM = 206724 kB, avail swap 710320 kB, avail file 29144 kB, anon mem: 1461764 kB)
[119874.711858] low_mem_check: 7 callbacks suppressed
[119874.711864] entering low_mem (avail RAM = 206712 kB, avail swap 754156 kB, avail file 18176 kB, anon mem: 1502848 kB)
[119876.155398] low_mem_check: 3 callbacks suppressed
[119876.155405] entering low_mem (avail RAM = 206624 kB, avail swap 756352 kB, avail file 0 kB, anon mem: 1511088 kB)
[119877.257638] low_mem_check: 1 callbacks suppressed
[119877.257644] entering low_mem (avail RAM = 206764 kB, avail swap 808520 kB, avail file 1632 kB, anon mem: 1517664 kB)
[119895.288781] PM: suspend entry (deep)
[119895.288799] PM: Syncing filesystems ... done.
[119895.687846] PM: Preparing system for sleep (deep)
[119895.710351] Freezing user space processes ... (elapsed 0.003 seconds) done.
[119895.713996] OOM killer disabled.
[119895.714001] Freezing remaining freezable tasks ... (elapsed 0.074 seconds) done.
[119895.788769] PM: Suspending system (deep)
[119895.789690] input input12: calling input_dev_suspend+0x0/0x50 @ 7219, parent: 0003:18D1:503C.0005
[119895.789709] input input12: input_dev_suspend+0x0/0x50 returned 0 after 3 usecs
[119895.789739] input input11: calling input_dev_suspend+0x0/0x50 @ 7219, parent: 0003:18D1:503C.0004
[119895.789752] input input11: input_dev_suspend+0x0/0x50 returned 0 after 0 usecs
[119895.789867] usb 1-1.1: calling usb_dev_suspend+0x0/0x2c @ 7083, parent: 1-1
[119895.789877] cros-ec-pd-update cros-ec-pd-update.24.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-dev.18.auto
[119895.789890] cros-ec-pd-update cros-ec-pd-update.24.auto: platform_pm_suspend+0x0/0x60 returned 0 after 3 usecs
[119895.789901] cros-ec-sysfs cros-ec-sysfs.23.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-dev.18.auto
[119895.789909] cros-ec-sysfs cros-ec-sysfs.23.auto: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.789922] cros-ec-pd-sysfs cros-ec-pd-sysfs.22.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-dev.18.auto
[119895.789930] cros-ec-pd-sysfs cros-ec-pd-sysfs.22.auto: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.789941] platform cros-ec-lightbar.21.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-dev.18.auto
[119895.789953] usb 1-1.1: usb_dev_suspend+0x0/0x2c returned 0 after 1 usecs
[119895.789958] platform cros-ec-lightbar.21.auto: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.789968] cros-ec-debugfs cros-ec-debugfs.20.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-dev.18.auto
[119895.789980] cros-ec-debugfs cros-ec-debugfs.20.auto: platform_pm_suspend+0x0/0x60 returned 0 after 2 usecs
[119895.789992] cros-ec-chardev cros-ec-chardev.19.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-dev.18.auto
[119895.790005] cros-ec-chardev cros-ec-chardev.19.auto: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.790026] cros-ec-dev cros-ec-dev.18.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: 10500000.scp.cros-ec-rpmsg.13.-1
[119895.790039] cros-ec-dev cros-ec-dev.18.auto: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.790091] mtk-cam-p1 1a000000.camisp: calling mtk_isp_pm_suspend+0x0/0x1cc [mtk_cam_isp] @ 7219, parent: soc
[119895.790106] mtk-cam-p1 1a000000.camisp: mtk_isp_pm_suspend+0x0/0x1cc [mtk_cam_isp] returned 0 after 1 usecs
[119895.790162] mtk-jpeg 17030000.venc_jpg: calling mtk_jpeg_suspend+0x0/0x34 [mtk_jpeg] @ 7219, parent: soc
[119895.790178] mtk-jpeg 17030000.venc_jpg: mtk_jpeg_suspend+0x0/0x34 [mtk_jpeg] returned 0 after 3 usecs
[119895.790224] mtk-fd-4.0 1502b000.fd: calling mtk_fd_suspend+0x0/0x80 [mtk_fd] @ 7219, parent: soc
[119895.790237] mtk-fd-4.0 1502b000.fd: mtk_fd_suspend+0x0/0x80 [mtk_fd] returned 0 after 0 usecs
[119895.790298] mtk-cam-dip 15022000.dip: calling mtk_dip_pm_suspend+0x0/0x170 [mtk_dip] @ 7219, parent: soc
[119895.790314] mtk-cam-dip 15022000.dip: mtk_dip_pm_suspend+0x0/0x170 [mtk_dip] returned 0 after 0 usecs
[119895.790337] mtk-mdp3 14001000.mdp_rdma0: calling mdp_suspend+0x0/0x138 [mtk_mdp3] @ 7219, parent: soc
[119895.790353] mtk-mdp3 14001000.mdp_rdma0: mdp_suspend+0x0/0x138 [mtk_mdp3] returned 0 after 1 usecs
[119895.790372] cros-ec-rpmsg 10500000.scp.cros-ec-rpmsg.13.-1: calling cros_ec_rpmsg_suspend+0x0/0x28 [cros_ec_rpmsg] @ 7219, parent: 10500000.scp
[119895.791003] cros-ec-rpmsg 10500000.scp.cros-ec-rpmsg.13.-1: cros_ec_rpmsg_suspend+0x0/0x28 [cros_ec_rpmsg] returned 0 after 587 usecs
[119895.791082] rfkill rfkill1: calling rfkill_suspend+0x0/0x34 @ 7219, parent: hci0
[119895.791096] rfkill rfkill1: rfkill_suspend+0x0/0x34 returned 0 after 2 usecs
[119895.791150] rfkill rfkill0: calling rfkill_suspend+0x0/0x34 @ 7219, parent: phy0
[119895.791162] rfkill rfkill0: rfkill_suspend+0x0/0x34 returned 0 after 0 usecs
[119895.791206] ov8856 2-0010: calling ov8856_suspend+0x0/0x4c [ov8856] @ 7083, parent: i2c-2
[119895.791215] cros-ec-ring cros-ec-ring.17.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-sensorhub.1.auto
[119895.791225] cros-ec-ring cros-ec-ring.17.auto: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.791240] cros-ec-activity cros-ec-activity.16.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-sensorhub.1.auto
[119895.791249] cros-ec-activity cros-ec-activity.16.auto: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.791262] cros-ec-sync cros-ec-sync.15.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-sensorhub.1.auto
[119895.791270] ov8856 2-0010: ov8856_suspend+0x0/0x4c [ov8856] returned 0 after 1 usecs
[119895.791330] dw9768 2-000c: calling pm_runtime_force_suspend+0x0/0xb4 @ 7083, parent: i2c-2
[119895.791342] ov02a10 4-003d: calling pm_runtime_force_suspend+0x0/0xb4 @ 2738, parent: i2c-4
[119895.791351] cros-ec-sync cros-ec-sync.15.auto: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.791357] ov02a10 4-003d: pm_runtime_force_suspend+0x0/0xb4 returned 0 after 0 usecs
[119895.791367] cros-ec-light-prox cros-ec-light.14.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-sensorhub.1.auto
[119895.791399] ieee80211 phy0: calling wiphy_suspend+0x0/0x364 [cfg80211] @ 2738, parent: mmc1:0001:1
[119895.791404] cros-ec-light-prox cros-ec-light.14.auto: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.791416] wlan0: deauthenticating from 1a:4e:16:b4:4a:bb by local choice (Reason: 3=DEAUTH_LEAVING)
[119895.791423] cros-ec-sensors cros-ec-gyro.13.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-sensorhub.1.auto
[119895.791432] cros-ec-sensors cros-ec-gyro.13.auto: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.791445] cros-ec-sensors cros-ec-accel.12.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-sensorhub.1.auto
[119895.791454] cros-ec-sensors cros-ec-accel.12.auto: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.791491] dw9768 2-000c: pm_runtime_force_suspend+0x0/0xb4 returned 0 after 0 usecs
[119895.791497] platform regulatory.0: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.791507] platform regulatory.0: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.791532] input input9: calling input_dev_suspend+0x0/0x50 @ 7219, parent: 11012000.spi:ec@0:cbas
[119895.791546] input input9: input_dev_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.791605] platform SVS_GPU.0: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.791617] platform SVS_GPU.0: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.791631] usb 1-1: calling usb_dev_suspend+0x0/0x2c @ 329, parent: usb1
[119895.791637] platform SVS_CCI.0: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.791646] platform SVS_CCI.0: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.791659] platform SVS_CPU_BIG.0: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.791667] platform SVS_CPU_BIG.0: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.791680] platform SVS_CPU_LITTLE.0: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.791693] platform SVS_CPU_LITTLE.0: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.791713] input input6: calling input_dev_suspend+0x0/0x50 @ 7219, parent: wifi_wakeup
[119895.791725] input input6: input_dev_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.791754] mali 13040000.mali: calling kbase_device_suspend+0x0/0x58 @ 7219, parent: soc
[119895.791869] mali 13040000.mali: kbase_device_suspend+0x0/0x58 returned 0 after 99 usecs
[119895.791904] panel-boe-tv101wum-nl6 14014000.dsi.0: calling pm_generic_suspend+0x0/0x48 @ 7219, parent: 14014000.dsi
[119895.791917] panel-boe-tv101wum-nl6 14014000.dsi.0: pm_generic_suspend+0x0/0x48 returned 0 after 0 usecs
[119895.791967] mtk-iommu 10205000.iommu: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.791979] mtk-iommu 10205000.iommu: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.792003] backlight backlight_lcd0: calling backlight_suspend+0x0/0x8c @ 7219, parent: backlight_lcd0
[119895.792016] backlight backlight_lcd0: backlight_suspend+0x0/0x8c returned 0 after 0 usecs
[119895.792033] pwm-backlight backlight_lcd0: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.792046] pwm-backlight backlight_lcd0: platform_pm_suspend+0x0/0x60 returned 0 after 1 usecs
[119895.792083] input input5: calling input_dev_suspend+0x0/0x50 @ 7219, parent: card0
[119895.792095] input input5: input_dev_suspend+0x0/0x50 returned 0 after 0 usecs
[119895.792114] sound pcmC0D7p: calling do_pcm_suspend+0x0/0x34 @ 7219, parent: card0
[119895.792125] sound pcmC0D7p: do_pcm_suspend+0x0/0x34 returned 0 after 0 usecs
[119895.792140] sound pcmC0D6c: calling do_pcm_suspend+0x0/0x34 @ 7219, parent: card0
[119895.792151] sound pcmC0D6c: do_pcm_suspend+0x0/0x34 returned 0 after 0 usecs
[119895.792165] sound pcmC0D5c: calling do_pcm_suspend+0x0/0x34 @ 7219, parent: card0
[119895.792176] sound pcmC0D5c: do_pcm_suspend+0x0/0x34 returned 0 after 0 usecs
[119895.792190] sound pcmC0D4c: calling do_pcm_suspend+0x0/0x34 @ 7219, parent: card0
[119895.792201] sound pcmC0D4c: do_pcm_suspend+0x0/0x34 returned 0 after 0 usecs
[119895.792216] sound pcmC0D3c: calling do_pcm_suspend+0x0/0x34 @ 7219, parent: card0
[119895.792226] sound pcmC0D3c: do_pcm_suspend+0x0/0x34 returned 0 after 0 usecs
[119895.792241] sound pcmC0D2p: calling do_pcm_suspend+0x0/0x34 @ 7219, parent: card0
[119895.792252] sound pcmC0D2p: do_pcm_suspend+0x0/0x34 returned 0 after 0 usecs
[119895.792300] sound pcmC0D1p: calling do_pcm_suspend+0x0/0x34 @ 7219, parent: card0
[119895.792312] sound pcmC0D1p: do_pcm_suspend+0x0/0x34 returned 0 after 0 usecs
[119895.792328] sound pcmC0D0p: calling do_pcm_suspend+0x0/0x34 @ 7219, parent: card0
[119895.792339] sound pcmC0D0p: do_pcm_suspend+0x0/0x34 returned 0 after 0 usecs
[119895.792416] mt6358-sound mt6358-sound: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: 1000d000.pwrap:mt6358
[119895.792428] mt6358-sound mt6358-sound: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.792456] mt8183_mt6358_ts3a227 mt8183-sound: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.793012] mt8183_mt6358_ts3a227 mt8183-sound: platform_pm_suspend+0x0/0x60 returned 0 after 529 usecs
[119895.793068] cros-ec-pd-update cros-ec-pd-update.10.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-dev.0.auto
[119895.793083] cros-ec-pd-update cros-ec-pd-update.10.auto: platform_pm_suspend+0x0/0x60 returned 0 after 2 usecs
[119895.793100] generic-adc-thermal tboard_thermistor2: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.793112] generic-adc-thermal tboard_thermistor2: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.793128] generic-adc-thermal tboard_thermistor1: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.793140] generic-adc-thermal tboard_thermistor1: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.793166] hdmi-audio-codec hdmi-audio-codec.11.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: 3-005c
[119895.793179] hdmi-audio-codec hdmi-audio-codec.11.auto: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.793213] mediatek-drm 14000000.dispsys: calling mtk_drm_sys_suspend+0x0/0x44 @ 7219, parent: soc
[119895.793243] it6505_dptx 3-005c: calling it6505_bridge_suspend+0x0/0x28 @ 31677, parent: i2c-3
[119895.793316] it6505_dptx 3-005c: it6505_bridge_suspend+0x0/0x28 returned 0 after 49 usecs
[119895.793364] mediatek-drm 14000000.dispsys: mtk_drm_sys_suspend+0x0/0x44 returned 0 after 134 usecs
[119895.793395] mtk-scpsys 10006000.syscon: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.793408] mtk-scpsys 10006000.syscon: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.793441] snd-soc-dummy snd-soc-dummy: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.793453] snd-soc-dummy snd-soc-dummy: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.793490] mediatek-cci-devfreq cci: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.793502] mediatek-cci-devfreq cci: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.793525] input input4: calling input_dev_suspend+0x0/0x50 @ 7219, parent: 11012000.spi:ec@0:keyboard-controller
[119895.793537] input input4: input_dev_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.793556] input input3: calling input_dev_suspend+0x0/0x50 @ 7219, parent: 11012000.spi:ec@0:keyboard-controller
[119895.793568] input input3: input_dev_suspend+0x0/0x50 returned 0 after 0 usecs
[119895.793586] cros-ec-keyb 11012000.spi:ec@0:keyboard-controller: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: spi2.0
[119895.793599] cros-ec-keyb 11012000.spi:ec@0:keyboard-controller: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.793617] extcon-usbc-cros-ec 11012000.spi:ec@0:extcon@0: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: spi2.0
[119895.793629] extcon-usbc-cros-ec 11012000.spi:ec@0:extcon@0: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.793647] cbas_ec 11012000.spi:ec@0:cbas: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: spi2.0
[119895.793660] cbas_ec 11012000.spi:ec@0:cbas: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.793717] sbs-battery 12-000b: calling sbs_suspend+0x0/0x8c @ 7083, parent: i2c-12
[119895.793733] sbs-battery 12-000b: sbs_suspend+0x0/0x8c returned 0 after 1 usecs
[119895.793780] cros-ec-i2c-tunnel 11012000.spi:ec@0:i2c-tunnel: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: spi2.0
[119895.793795] cros-ec-i2c-tunnel 11012000.spi:ec@0:i2c-tunnel: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.793812] cros-ec-sysfs cros-ec-sysfs.9.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-dev.0.auto
[119895.793824] cros-ec-sysfs cros-ec-sysfs.9.auto: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.793841] cros-ec-pd-sysfs cros-ec-pd-sysfs.8.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-dev.0.auto
[119895.793853] cros-ec-pd-sysfs cros-ec-pd-sysfs.8.auto: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.793870] platform cros-ec-lightbar.7.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-dev.0.auto
[119895.793881] platform cros-ec-lightbar.7.auto: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.793898] cros-ec-debugfs cros-ec-debugfs.6.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-dev.0.auto
[119895.793913] cros-ec-debugfs cros-ec-debugfs.6.auto: platform_pm_suspend+0x0/0x60 returned 0 after 3 usecs
[119895.793929] cros-ec-chardev cros-ec-chardev.5.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-dev.0.auto
[119895.793942] cros-ec-chardev cros-ec-chardev.5.auto: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.793958] cros-usbpd-notify cros-usbpd-notify.4.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-dev.0.auto
[119895.793970] cros-usbpd-notify cros-usbpd-notify.4.auto: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.793987] cros-usbpd-logger cros-usbpd-logger.3.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-dev.0.auto
[119895.794002] cros-usbpd-logger cros-usbpd-logger.3.auto: platform_pm_suspend+0x0/0x60 returned 0 after 2 usecs
[119895.794021] cros-usbpd-charger cros-usbpd-charger.2.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-dev.0.auto
[119895.794034] cros-usbpd-charger cros-usbpd-charger.2.auto: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.794054] cros-ec-sensorhub cros-ec-sensorhub.1.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: cros-ec-dev.0.auto
[119895.794586] cros-ec-sensorhub cros-ec-sensorhub.1.auto: platform_pm_suspend+0x0/0x60 returned 0 after 504 usecs
[119895.794615] cros-ec-dev cros-ec-dev.0.auto: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: spi2.0
[119895.794628] cros-ec-dev cros-ec-dev.0.auto: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.794653] input input1: calling input_dev_suspend+0x0/0x50 @ 7219, parent: 0018:27C6:0E30.0001
[119895.794666] input input1: input_dev_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.794685] input input0: calling input_dev_suspend+0x0/0x50 @ 7219, parent: 0018:27C6:0E30.0001
[119895.794697] input input0: input_dev_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.794969] mmcblk mmc0:0001: calling mmc_bus_suspend+0x0/0x60 @ 331, parent: mmc0
[119895.794999] i2c_hid 0-005d: calling i2c_hid_suspend+0x0/0xf0 @ 328, parent: i2c-0
[119895.795268] i2c_hid 0-005d: i2c_hid_suspend+0x0/0xf0 returned 0 after 242 usecs
[119895.814951] mmcblk mmc0:0001: mmc_bus_suspend+0x0/0x60 returned 0 after 19471 usecs
[119895.881515] mmc1: queuing unknown CIS tuple 0x01 (3 bytes)
[119895.890890] mmc1: queuing unknown CIS tuple 0x1a (5 bytes)
[119895.895117] mmc1: queuing unknown CIS tuple 0x1b (8 bytes)
[119895.895968] mmc1: queuing unknown CIS tuple 0x14 (0 bytes)
[119895.899803] mtk-msdc 11240000.mmc: phase: [map:fc3fffff] [maxlen:22] [final:7]
[119895.899894] ieee80211 phy0: wiphy_suspend+0x0/0x364 [cfg80211] returned 0 after 105895 usecs
[119895.900116] ath10k_sdio mmc1:0001:1: calling pm_generic_suspend+0x0/0x48 @ 7083, parent: mmc1:0001
[119895.900131] ath10k_sdio mmc1:0001:1: pm_generic_suspend+0x0/0x48 returned 0 after 1 usecs
[119895.900178] mmc mmc1:0001: calling mmc_bus_suspend+0x0/0x60 @ 31677, parent: mmc1
[119895.901318] mmc mmc1:0001: mmc_bus_suspend+0x0/0x60 returned 0 after 1099 usecs
[119895.901408] mtk-msdc 11240000.mmc: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.901440] mtk-msdc 11240000.mmc: platform_pm_suspend+0x0/0x60 returned 0 after 18 usecs
[119895.901499] mtk-msdc 11230000.mmc: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.901534] mtk-msdc 11230000.mmc: platform_pm_suspend+0x0/0x60 returned 0 after 21 usecs
[119895.901562] mtk-cpufreq mtk-cpufreq: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.901575] mtk-cpufreq mtk-cpufreq: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.901644] at24 2-0058: calling pm_runtime_force_suspend+0x0/0xb4 @ 17492, parent: i2c-2
[119895.901657] at24 2-0058: pm_runtime_force_suspend+0x0/0xb4 returned 0 after 0 usecs
[119895.901739] rtc rtc0: calling rtc_suspend+0x0/0x148 @ 7219, parent: mt6397-rtc
[119895.901798] rtc rtc0: rtc_suspend+0x0/0x148 returned 0 after 45 usecs
[119895.901855] usb usb2: calling usb_dev_suspend+0x0/0x2c @ 17492, parent: 11200000.xhci
[119895.901870] platform Fixed MDIO bus.0: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.901875] usb usb2: usb_dev_suspend+0x0/0x2c returned 0 after 1 usecs
[119895.901891] platform Fixed MDIO bus.0: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.901917] cros-ec-spi spi2.0: calling cros_ec_spi_suspend+0x0/0x28 @ 7219, parent: spi2
[119895.903014] cros-ec-spi spi2.0: cros_ec_spi_suspend+0x0/0x28 returned 0 after 1058 usecs
[119895.903040] mtd mtd0ro: calling mtd_cls_suspend+0x0/0x3c @ 7219, parent: spi1.0
[119895.903051] mtd mtd0ro: mtd_cls_suspend+0x0/0x3c returned 0 after 0 usecs
[119895.903067] mtd mtd0: calling mtd_cls_suspend+0x0/0x3c @ 7219, parent: spi1.0
[119895.903078] mtd mtd0: mtd_cls_suspend+0x0/0x3c returned 0 after 0 usecs
[119895.903115] cr50_spi spi0.0: calling cr50_suspend+0x0/0x58 @ 7219, parent: spi0
[119895.903128] cr50_spi spi0.0: cr50_suspend+0x0/0x58 returned 0 after 0 usecs
[119895.903156] mt6397-rtc mt6397-rtc: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: 1000d000.pwrap:mt6358
[119895.903173] mt6397-rtc mt6397-rtc: platform_pm_suspend+0x0/0x60 returned 0 after 5 usecs
[119895.903194] regulator regulator.51: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903209] regulator regulator.51: regulator_suspend+0x0/0x50 returned 0 after 2 usecs
[119895.903226] regulator regulator.50: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903239] regulator regulator.50: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903255] regulator regulator.49: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903302] regulator regulator.49: regulator_suspend+0x0/0x50 returned 0 after 32 usecs
[119895.903320] regulator regulator.48: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903333] regulator regulator.48: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903350] regulator regulator.47: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903363] regulator regulator.47: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903378] regulator regulator.46: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903391] regulator regulator.46: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903407] regulator regulator.45: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903420] regulator regulator.45: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903435] regulator regulator.44: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903448] regulator regulator.44: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903463] regulator regulator.43: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903476] regulator regulator.43: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903492] regulator regulator.42: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903505] regulator regulator.42: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903521] regulator regulator.41: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903534] regulator regulator.41: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903551] regulator regulator.40: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903563] regulator regulator.40: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903579] regulator regulator.39: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903592] regulator regulator.39: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903608] regulator regulator.38: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903621] regulator regulator.38: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903636] regulator regulator.37: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903650] regulator regulator.37: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903665] regulator regulator.36: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903678] regulator regulator.36: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903694] regulator regulator.35: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903707] regulator regulator.35: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903723] regulator regulator.34: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903736] regulator regulator.34: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903752] regulator regulator.33: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903766] regulator regulator.33: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903781] regulator regulator.32: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903794] regulator regulator.32: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903810] regulator regulator.31: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903823] regulator regulator.31: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903838] regulator regulator.30: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903851] regulator regulator.30: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903867] regulator regulator.29: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903880] regulator regulator.29: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903896] regulator regulator.28: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903909] regulator regulator.28: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903926] regulator regulator.27: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903939] regulator regulator.27: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.903956] regulator regulator.26: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.903970] regulator regulator.26: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.913678] usb 1-1: usb_dev_suspend+0x0/0x2c returned 0 after 119111 usecs
[119895.913876] usb usb1: calling usb_dev_suspend+0x0/0x2c @ 17492, parent: 11200000.xhci
[119895.913953] usb usb1: usb_dev_suspend+0x0/0x2c returned 0 after 60 usecs
[119895.913999] xhci-mtk 11200000.xhci: calling platform_pm_suspend+0x0/0x60 @ 31677, parent: 11201000.usb
[119895.914022] xhci-mtk 11200000.xhci: platform_pm_suspend+0x0/0x60 returned 0 after 9 usecs
[119895.914074] mtu3 11201000.usb: calling platform_pm_suspend+0x0/0x60 @ 7083, parent: soc
[119895.914516] mtu3 11201000.usb: platform_pm_suspend+0x0/0x60 returned 0 after 416 usecs
[119895.914671] regulator regulator.25: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.914688] regulator regulator.25: regulator_suspend+0x0/0x50 returned 0 after 3 usecs
[119895.914707] regulator regulator.24: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.914721] regulator regulator.24: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.914737] regulator regulator.23: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.914750] regulator regulator.23: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.914766] regulator regulator.22: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.914779] regulator regulator.22: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.914794] regulator regulator.21: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.914807] regulator regulator.21: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.914823] regulator regulator.20: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.914836] regulator regulator.20: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.914852] regulator regulator.19: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.914865] regulator regulator.19: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.914881] regulator regulator.18: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.914894] regulator regulator.18: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.914910] regulator regulator.17: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.914923] regulator regulator.17: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.914940] regulator regulator.16: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.914953] regulator regulator.16: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.914971] regulator regulator.15: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.914984] regulator regulator.15: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.915000] regulator regulator.14: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.915013] regulator regulator.14: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.915029] regulator regulator.13: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.915042] regulator regulator.13: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.915057] regulator regulator.12: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.915070] regulator regulator.12: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.915086] regulator regulator.11: calling regulator_suspend+0x0/0x50 @ 7219, parent: mt6358-regulator
[119895.915099] regulator regulator.11: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.915151] mt6358-regulator mt6358-regulator: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: 1000d000.pwrap:mt6358
[119895.915163] mt6358-regulator mt6358-regulator: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.915233] platform vgem: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.915244] platform vgem: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.915303] hci_uart_qca serial0-0: calling qca_suspend+0x0/0x24c [hci_uart] @ 7219, parent: serial0
[119895.915559] hci_uart_qca serial0-0: qca_suspend+0x0/0x24c [hci_uart] returned 0 after 234 usecs
[119895.915592] serial8250 serial8250: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.915605] serial8250 serial8250: platform_pm_suspend+0x0/0x60 returned 0 after 1 usecs
[119895.915627] mt6397 1000d000.pwrap:mt6358: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: 1000d000.pwrap
[119895.915639] mt6397 1000d000.pwrap:mt6358: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.915704] alarmtimer alarmtimer: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.916183] alarmtimer alarmtimer: platform_pm_suspend+0x0/0x60 returned 0 after 455 usecs
[119895.916301] regulator regulator.10: calling regulator_suspend+0x0/0x50 @ 7219, parent: pp1800-lcd
[119895.916316] regulator regulator.10: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.916334] regulator regulator.9: calling regulator_suspend+0x0/0x50 @ 7219, parent: ppvarp-lcd
[119895.916347] regulator regulator.9: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.916364] regulator regulator.8: calling regulator_suspend+0x0/0x50 @ 7219, parent: ppvarn-lcd
[119895.916377] regulator regulator.8: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.916393] regulator regulator.7: calling regulator_suspend+0x0/0x50 @ 7219, parent: pp3300_alw
[119895.916406] regulator regulator.7: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.916422] regulator regulator.6: calling regulator_suspend+0x0/0x50 @ 7219, parent: pp1800_alw
[119895.916435] regulator regulator.6: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.916452] regulator regulator.5: calling regulator_suspend+0x0/0x50 @ 7219, parent: regulator@4
[119895.916465] regulator regulator.5: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.916482] regulator regulator.4: calling regulator_suspend+0x0/0x50 @ 7219, parent: regulator@3
[119895.916495] regulator regulator.4: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.916511] regulator regulator.3: calling regulator_suspend+0x0/0x50 @ 7219, parent: regulator@2
[119895.916524] regulator regulator.3: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.916541] regulator regulator.2: calling regulator_suspend+0x0/0x50 @ 7219, parent: regulator@1
[119895.916554] regulator regulator.2: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.916571] regulator regulator.1: calling regulator_suspend+0x0/0x50 @ 7219, parent: regulator@0
[119895.916584] regulator regulator.1: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.916621] reg-fixed-voltage pp1800-lcd: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.916633] reg-fixed-voltage pp1800-lcd: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.916648] reg-fixed-voltage ppvarp-lcd: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.916660] reg-fixed-voltage ppvarp-lcd: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.916676] reg-fixed-voltage ppvarn-lcd: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.916688] reg-fixed-voltage ppvarn-lcd: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.916704] max98357a max98357a: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.916716] max98357a max98357a: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.916735] gpio-keys wifi_wakeup: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.916752] gpio-keys wifi_wakeup: platform_pm_suspend+0x0/0x60 returned 0 after 5 usecs
[119895.916769] pwrseq_simple wifi-pwrseq: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.916781] pwrseq_simple wifi-pwrseq: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.916797] bt-sco bt-sco: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.916809] bt-sco bt-sco: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.916824] reg-fixed-voltage pp3300_alw: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.916836] reg-fixed-voltage pp3300_alw: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.916852] reg-fixed-voltage pp1800_alw: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.916863] reg-fixed-voltage pp1800_alw: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.916879] reg-fixed-voltage regulator@4: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.916890] reg-fixed-voltage regulator@4: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.916905] reg-fixed-voltage regulator@3: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.916917] reg-fixed-voltage regulator@3: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.916933] reg-fixed-voltage regulator@2: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.916945] reg-fixed-voltage regulator@2: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.916960] reg-fixed-voltage regulator@1: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.916972] reg-fixed-voltage regulator@1: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.916987] reg-fixed-voltage regulator@0: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.916999] reg-fixed-voltage regulator@0: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917019] clk-mt8183-cam 1a000000.syscon: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917031] clk-mt8183-cam 1a000000.syscon: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917047] clk-mt8183-ipu_core1 19280000.syscon: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917060] clk-mt8183-ipu_core1 19280000.syscon: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917076] clk-mt8183-ipu_core0 19180000.syscon: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917088] clk-mt8183-ipu_core0 19180000.syscon: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917104] clk-mt8183-ipu_adl 19010000.syscon: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917117] clk-mt8183-ipu_adl 19010000.syscon: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917133] clk-mt8183-ipu_conn 19000000.syscon: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917145] clk-mt8183-ipu_conn 19000000.syscon: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917161] clk-mt8183-venc 17000000.syscon: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917173] clk-mt8183-venc 17000000.syscon: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917189] clk-mt8183-vdec 16000000.syscon: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917202] clk-mt8183-vdec 16000000.syscon: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917218] clk-mt8183-img 15020000.syscon: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917230] clk-mt8183-img 15020000.syscon: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917246] platform 1401c000.mdp_ccorr: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917257] platform 1401c000.mdp_ccorr: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917297] platform 14012000.dither: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917310] platform 14012000.dither: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917326] platform 14010000.aal: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917338] platform 14010000.aal: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917354] platform 1400f000.ccorr: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917366] platform 1400f000.ccorr: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917382] platform soc:mdp_path1_sout@14006000: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917394] platform soc:mdp_path1_sout@14006000: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917409] platform 14006000.mdp_wdma: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917421] platform 14006000.mdp_wdma: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917437] platform soc:mdp_path0_sout@14005000: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917449] platform soc:mdp_path0_sout@14005000: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917465] platform 14005000.mdp_wrot0: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917477] platform 14005000.mdp_wrot0: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917492] platform 14004000.mdp_rsz1: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917504] platform 14004000.mdp_rsz1: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917520] platform 14003000.mdp_rsz0: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917532] platform 14003000.mdp_rsz0: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917547] platform soc:mdp_img2o@15020000: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917559] platform soc:mdp_img2o@15020000: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917575] platform 15020000.mdp_imgi: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917587] platform 15020000.mdp_imgi: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917602] platform 14000000.mdp_camin2: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917614] platform 14000000.mdp_camin2: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917630] platform 14000000.mdp_camin: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917642] platform 14000000.mdp_camin: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917658] clk-mt8183-mm 14000000.syscon: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917670] clk-mt8183-mm 14000000.syscon: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917687] mtk-tphy soc:usb-phy@11f40000: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917699] mtk-tphy soc:usb-phy@11f40000: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917716] mediatek,efuse 11f10000.efuse: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917728] mediatek,efuse 11f10000.efuse: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917745] mediatek-mipi-tx 11e50000.mipi-dphy: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917757] mediatek-mipi-tx 11e50000.mipi-dphy: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917773] clk-mt8183-audio 11220000.audiosys: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917785] clk-mt8183-audio 11220000.audiosys: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917803] i2c-mt65xx 11016000.i2c: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917815] i2c-mt65xx 11016000.i2c: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917833] mtk-spi 11012000.spi: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917853] mtk-spi 11012000.spi: platform_pm_suspend+0x0/0x60 returned 0 after 8 usecs
[119895.917870] i2c-mt65xx 11011000.i2c: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917882] i2c-mt65xx 11011000.i2c: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917899] mtk-spi 11010000.spi: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917911] mtk-spi 11010000.spi: platform_pm_suspend+0x0/0x60 returned 0 after 1 usecs
[119895.917928] i2c-mt65xx 1100f000.i2c: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917940] i2c-mt65xx 1100f000.i2c: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.917956] mtk-thermal 1100b000.thermal: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.917976] mtk-thermal 1100b000.thermal: platform_pm_suspend+0x0/0x60 returned 0 after 7 usecs
[119895.917992] platform 1100b000.svs: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918004] platform 1100b000.svs: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918021] mtk-spi 1100a000.spi: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918033] mtk-spi 1100a000.spi: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918049] i2c-mt65xx 11009000.i2c: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918061] i2c-mt65xx 11009000.i2c: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918078] i2c-mt65xx 11008000.i2c: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918090] i2c-mt65xx 11008000.i2c: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918106] i2c-mt65xx 11007000.i2c: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918118] i2c-mt65xx 11007000.i2c: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918135] i2c-mt65xx 11005000.i2c: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918146] i2c-mt65xx 11005000.i2c: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918162] mt6577-uart 11003000.serial: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918263] mt6577-uart 11003000.serial: platform_pm_suspend+0x0/0x60 returned 0 after 85 usecs
[119895.918305] mt6577-uart 11002000.serial: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918345] mt6577-uart 11002000.serial: platform_pm_suspend+0x0/0x60 returned 0 after 25 usecs
[119895.918363] mt6577-auxadc 11001000.auxadc: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918379] mt6577-auxadc 11001000.auxadc: platform_pm_suspend+0x0/0x60 returned 0 after 3 usecs
[119895.918398] mtk-scp 10500000.scp: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918410] mtk-scp 10500000.scp: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918427] mtk_cmdq 10238000.mailbox: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918442] mtk_cmdq 10238000.mailbox: platform_pm_suspend+0x0/0x60 returned 0 after 3 usecs
[119895.918457] platform 10017000.timer: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918469] platform 10017000.timer: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918485] mt-pmic-pwrap 1000d000.pwrap: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918497] mt-pmic-pwrap 1000d000.pwrap: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918513] clk-mt8183 1000c000.syscon: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918525] clk-mt8183 1000c000.syscon: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918543] mtk-wdt 10007000.watchdog: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918557] mtk-wdt 10007000.watchdog: platform_pm_suspend+0x0/0x60 returned 0 after 1 usecs
[119895.918580] mt8183-pinctrl 10005000.pinctrl: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918593] mt8183-pinctrl 10005000.pinctrl: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918608] clk-mt8183 10003000.syscon: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918620] clk-mt8183 10003000.syscon: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918636] clk-mt8183 10001000.syscon: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918647] clk-mt8183 10001000.syscon: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918663] clk-mt8183 10000000.syscon: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918674] clk-mt8183 10000000.syscon: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918690] clk-mt8183 c530000.syscon: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918702] clk-mt8183 c530000.syscon: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918718] mediatek,efuse 8000000.soc_data: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: soc
[119895.918730] mediatek,efuse 8000000.soc_data: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918809] platform soc: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.918821] platform soc: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918837] platform timer: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.918849] platform timer: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918864] platform psci: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.918875] platform psci: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918891] armv8-pmu pmu-a73: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.918903] armv8-pmu pmu-a73: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918919] armv8-pmu pmu-a53: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.918930] armv8-pmu pmu-a53: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.918945] platform firmware:chromeos: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.918957] platform firmware:chromeos: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.919001] coreboot_table_of ffed9000.coreboot: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.919013] coreboot_table_of ffed9000.coreboot: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.919032] ramoops ffedb000.ramoops: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.919044] ramoops ffedb000.ramoops: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.919062] regulator regulator.0: calling regulator_suspend+0x0/0x50 @ 7219, parent: reg-dummy
[119895.919076] regulator regulator.0: regulator_suspend+0x0/0x50 returned 0 after 1 usecs
[119895.919093] reg-dummy reg-dummy: calling platform_pm_suspend+0x0/0x60 @ 7219, parent: platform
[119895.919106] reg-dummy reg-dummy: platform_pm_suspend+0x0/0x60 returned 0 after 0 usecs
[119895.919158] PM: suspend of devices complete after 129.582 msecs
[119895.920399] mtk-smi-larb 1a002000.larb: calling pm_runtime_force_suspend+0x0/0xb4 @ 7219, parent: soc
[119895.920413] mtk-smi-larb 1a002000.larb: pm_runtime_force_suspend+0x0/0xb4 returned 0 after 0 usecs
[119895.920428] mtk-smi-larb 1a001000.larb: calling pm_runtime_force_suspend+0x0/0xb4 @ 7219, parent: soc
[119895.920440] mtk-smi-larb 1a001000.larb: pm_runtime_force_suspend+0x0/0xb4 returned 0 after 0 usecs
[119895.920455] mtk-smi-larb 17010000.larb: calling pm_runtime_force_suspend+0x0/0xb4 @ 7219, parent: soc
[119895.920466] mtk-smi-larb 17010000.larb: pm_runtime_force_suspend+0x0/0xb4 returned 0 after 0 usecs
[119895.920481] mtk-smi-larb 16010000.larb: calling pm_runtime_force_suspend+0x0/0xb4 @ 7219, parent: soc
[119895.920504] mtk-smi-larb 16010000.larb: pm_runtime_force_suspend+0x0/0xb4 returned 0 after 11 usecs
[119895.920519] mtk-smi-larb 1502f000.larb: calling pm_runtime_force_suspend+0x0/0xb4 @ 7219, parent: soc
[119895.920531] mtk-smi-larb 1502f000.larb: pm_runtime_force_suspend+0x0/0xb4 returned 0 after 0 usecs
[119895.920546] mtk-smi-larb 15021000.larb: calling pm_runtime_force_suspend+0x0/0xb4 @ 7219, parent: soc
[119895.920562] mtk-smi-larb 15021000.larb: pm_runtime_force_suspend+0x0/0xb4 returned 0 after 4 usecs
[119895.920578] mtk-smi-larb 14017000.larb: calling pm_runtime_force_suspend+0x0/0xb4 @ 7219, parent: soc
[119895.920589] mtk-smi-larb 14017000.larb: pm_runtime_force_suspend+0x0/0xb4 returned 0 after 0 usecs
[119895.920606] mtk-smi-common 14019000.smi: calling pm_runtime_force_suspend+0x0/0xb4 @ 7219, parent: soc
[119895.920623] mtk-smi-common 14019000.smi: pm_runtime_force_suspend+0x0/0xb4 returned 0 after 5 usecs
[119895.922161] PM: late suspend of devices complete after 2.993 msecs
[119895.922857] mtk-cam-p1 1a000000.camisp: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.922875] mtk-cam-p1 1a000000.camisp: genpd_suspend_noirq+0x0/0x2c returned 0 after 2 usecs
[119895.922893] mtk-vcodec-enc 17020000.vcodec: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.922906] mtk-vcodec-enc 17020000.vcodec: genpd_suspend_noirq+0x0/0x2c returned 0 after 1 usecs
[119895.922946] mtk-jpeg 17030000.venc_jpg: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.922959] mtk-jpeg 17030000.venc_jpg: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.922993] mtk-vcodec-dec 16000000.vcodec: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.923006] mtk-vcodec-dec 16000000.vcodec: genpd_suspend_noirq+0x0/0x2c returned 0 after 1 usecs
[119895.923023] mtk-fd-4.0 1502b000.fd: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.923036] mtk-fd-4.0 1502b000.fd: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.923062] mtk-cam-dip 15022000.dip: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.923074] mtk-cam-dip 15022000.dip: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.923091] mtk-mdp3 14001000.mdp_rdma0: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.923103] mtk-mdp3 14001000.mdp_rdma0: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.923461] mali 13040000.mali: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.923475] mali 13040000.mali: genpd_suspend_noirq+0x0/0x2c returned 0 after 1 usecs
[119895.923501] mtk-dsi 14014000.dsi: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.923513] mtk-dsi 14014000.dsi: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.923528] mediatek-dpi 14015000.dpi: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.923540] mediatek-dpi 14015000.dpi: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.923554] mediatek-disp-rdma 1400c000.rdma: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.923566] mediatek-disp-rdma 1400c000.rdma: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.923580] mediatek-disp-rdma 1400b000.rdma: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.923592] mediatek-disp-rdma 1400b000.rdma: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.923607] mediatek-disp-ovl 1400a000.ovl: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.923619] mediatek-disp-ovl 1400a000.ovl: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.923633] mediatek-disp-ovl 14009000.ovl: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.923645] mediatek-disp-ovl 14009000.ovl: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.923659] mediatek-disp-ovl 14008000.ovl: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.923671] mediatek-disp-ovl 14008000.ovl: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.923691] mtk-iommu 10205000.iommu: calling mtk_iommu_suspend+0x0/0x90 @ 7219, parent: soc
[119895.923705] mtk-iommu 10205000.iommu: mtk_iommu_suspend+0x0/0x90 returned 0 after 2 usecs
[119895.923721] clk-mt8183-mfg 13000000.syscon: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.923733] clk-mt8183-mfg 13000000.syscon: genpd_suspend_noirq+0x0/0x2c returned 0 after 1 usecs
[119895.923755] mediatek-disp-pwm 1100e000.pwm: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.923767] mediatek-disp-pwm 1100e000.pwm: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.923782] gpu_corex soc:mali_gpu_core2: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.923794] gpu_corex soc:mali_gpu_core2: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.923808] gpu_corex soc:mali_gpu_core1: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.923821] gpu_corex soc:mali_gpu_core1: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.923907] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: 11220000.audiosys
[119895.923920] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: genpd_suspend_noirq+0x0/0x2c returned 0 after 1 usecs
[119895.923935] mtk-smi-larb 1a002000.larb: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.923947] mtk-smi-larb 1a002000.larb: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.923961] mtk-smi-larb 1a001000.larb: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.923973] mtk-smi-larb 1a001000.larb: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.923987] mtk-smi-larb 17010000.larb: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.923999] mtk-smi-larb 17010000.larb: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.924012] mtk-smi-larb 16010000.larb: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.924074] mtk-smi-larb 16010000.larb: genpd_suspend_noirq+0x0/0x2c returned 0 after 47 usecs
[119895.924090] mtk-smi-larb 1502f000.larb: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.924102] mtk-smi-larb 1502f000.larb: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.924115] mtk-smi-larb 15021000.larb: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.924199] mtk-smi-larb 15021000.larb: genpd_suspend_noirq+0x0/0x2c returned 0 after 68 usecs
[119895.924216] mtk-smi-larb 14017000.larb: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.924228] mtk-smi-larb 14017000.larb: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.924242] mtk-smi-common 14019000.smi: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.924255] mtk-smi-common 14019000.smi: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.924338] mediatek-drm 14000000.dispsys: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.924351] mediatek-drm 14000000.dispsys: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.924366] mediatek-disp-gamma 14011000.gamma: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.924378] mediatek-disp-gamma 14011000.gamma: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.924393] mediatek-disp-color 1400e000.color: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.924405] mediatek-disp-color 1400e000.color: genpd_suspend_noirq+0x0/0x2c returned 0 after 0 usecs
[119895.924420] mediatek-ddp 14016000.mutex: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.924543] mediatek-ddp 14016000.mutex: genpd_suspend_noirq+0x0/0x2c returned 0 after 107 usecs
[119895.925529] seninf 1a040000.seninf: calling genpd_suspend_noirq+0x0/0x2c @ 7219, parent: soc
[119895.925543] seninf 1a040000.seninf: genpd_suspend_noirq+0x0/0x2c returned 0 after 1 usecs
[119895.925652] mt8183-pinctrl 10005000.pinctrl: calling mtk_paris_pinctrl_suspend+0x0/0x2c @ 7219, parent: soc
[119895.925665] mt8183-pinctrl 10005000.pinctrl: mtk_paris_pinctrl_suspend+0x0/0x2c returned 0 after 1 usecs
[119895.925776] PM: noirq suspend of devices complete after 3.330 msecs
[119895.925781] Disabling non-boot CPUs ...
[119895.933160] CPU1: shutdown
[119895.933177] psci: CPU1 killed (polled 0 ms)
[119895.944677] CPU2: shutdown
[119895.944692] psci: CPU2 killed (polled 0 ms)
[119895.952483] CPU3: shutdown
[119895.952498] psci: CPU3 killed (polled 0 ms)
[119895.960410] CPU4: shutdown
[119895.960420] psci: CPU4 killed (polled 0 ms)
[119895.968050] CPU5: shutdown
[119895.968294] psci: CPU5 killed (polled 1 ms)
[119895.975757] IRQ 17: no longer affine to CPU6
[119895.975871] CPU6: shutdown
[119895.976293] psci: CPU6 killed (polled 1 ms)
[119895.982002] CPU7: shutdown
[119895.983306] psci: CPU7 killed (polled 2 ms)
[119895.984514] PM: Timekeeping suspended for 110.547 seconds
[119895.984599] Enabling non-boot CPUs ...
[119895.985062] Detected VIPT I-cache on CPU1
[119895.985095] GICv3: CPU1: found redistributor 1 region 0:0x000000000c120000
[119895.985151] CPU1: Booted secondary processor 0x0000000001 [0x410fd034]
[119895.986110] CPU1 is up
[119895.986646] Detected VIPT I-cache on CPU2
[119895.986666] GICv3: CPU2: found redistributor 2 region 0:0x000000000c140000
[119895.986696] CPU2: Booted secondary processor 0x0000000002 [0x410fd034]
[119895.987297] CPU2 is up
[119895.987646] Detected VIPT I-cache on CPU3
[119895.987666] GICv3: CPU3: found redistributor 3 region 0:0x000000000c160000
[119895.987696] CPU3: Booted secondary processor 0x0000000003 [0x410fd034]
[119895.988382] CPU3 is up
[119895.988873] Detected VIPT I-cache on CPU4
[119895.988910] GICv3: CPU4: found redistributor 100 region 0:0x000000000c180000
[119895.988943] arch_timer: CPU4: Trapping CNTVCT access
[119895.988975] CPU4: Booted secondary processor 0x0000000100 [0x410fd092]
[119895.990326] CPU4 is up
[119895.990760] Detected VIPT I-cache on CPU5
[119895.990787] GICv3: CPU5: found redistributor 101 region 0:0x000000000c1a0000
[119895.990810] arch_timer: CPU5: Trapping CNTVCT access
[119895.990836] CPU5: Booted secondary processor 0x0000000101 [0x410fd092]
[119895.991755] CPU5 is up
[119895.992160] Detected VIPT I-cache on CPU6
[119895.992188] GICv3: CPU6: found redistributor 102 region 0:0x000000000c1c0000
[119895.992213] arch_timer: CPU6: Trapping CNTVCT access
[119895.992239] CPU6: Booted secondary processor 0x0000000102 [0x410fd092]
[119895.993283] CPU6 is up
[119895.993660] Detected VIPT I-cache on CPU7
[119895.993689] GICv3: CPU7: found redistributor 103 region 0:0x000000000c1e0000
[119895.993712] arch_timer: CPU7: Trapping CNTVCT access
[119895.993738] CPU7: Booted secondary processor 0x0000000103 [0x410fd092]
[119895.994886] CPU7 is up
[119895.995817] mt8183-pinctrl 10005000.pinctrl: calling mtk_paris_pinctrl_resume+0x0/0x2c @ 7219, parent: soc
[119895.995833] mt8183-pinctrl 10005000.pinctrl: mtk_paris_pinctrl_resume+0x0/0x2c returned 0 after 2 usecs
[119895.996054] seninf 1a040000.seninf: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.996451] seninf 1a040000.seninf: genpd_resume_noirq+0x0/0xc4 returned 0 after 373 usecs
[119895.997471] mediatek-ddp 14016000.mutex: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.997486] mediatek-ddp 14016000.mutex: genpd_resume_noirq+0x0/0xc4 returned 0 after 1 usecs
[119895.997502] mediatek-disp-color 1400e000.color: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.997514] mediatek-disp-color 1400e000.color: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.997528] mediatek-disp-gamma 14011000.gamma: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.997540] mediatek-disp-gamma 14011000.gamma: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.997555] mediatek-drm 14000000.dispsys: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.997567] mediatek-drm 14000000.dispsys: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.997594] mtk-smi-common 14019000.smi: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.997607] mtk-smi-common 14019000.smi: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.997621] mtk-smi-larb 14017000.larb: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.997633] mtk-smi-larb 14017000.larb: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.997647] mtk-smi-larb 15021000.larb: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.997728] mtk-smi-larb 15021000.larb: genpd_resume_noirq+0x0/0xc4 returned 0 after 66 usecs
[119895.997744] mtk-smi-larb 1502f000.larb: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.997756] mtk-smi-larb 1502f000.larb: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.997770] mtk-smi-larb 16010000.larb: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.997817] mtk-smi-larb 16010000.larb: genpd_resume_noirq+0x0/0xc4 returned 0 after 32 usecs
[119895.997832] mtk-smi-larb 17010000.larb: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.997855] mtk-smi-larb 17010000.larb: genpd_resume_noirq+0x0/0xc4 returned 0 after 10 usecs
[119895.997870] mtk-smi-larb 1a001000.larb: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.997882] mtk-smi-larb 1a001000.larb: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.997896] mtk-smi-larb 1a002000.larb: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.997908] mtk-smi-larb 1a002000.larb: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.997923] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: 11220000.audiosys
[119895.997950] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: genpd_resume_noirq+0x0/0xc4 returned 0 after 14 usecs
[119895.998011] gpu_corex soc:mali_gpu_core1: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.998492] gpu_corex soc:mali_gpu_core1: genpd_resume_noirq+0x0/0xc4 returned 0 after 455 usecs
[119895.998508] gpu_corex soc:mali_gpu_core2: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.998576] gpu_corex soc:mali_gpu_core2: genpd_resume_noirq+0x0/0xc4 returned 0 after 53 usecs
[119895.998592] mediatek-disp-pwm 1100e000.pwm: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.998605] mediatek-disp-pwm 1100e000.pwm: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.998626] clk-mt8183-mfg 13000000.syscon: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.998639] clk-mt8183-mfg 13000000.syscon: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.998657] mtk-iommu 10205000.iommu: calling mtk_iommu_resume+0x0/0x138 @ 7219, parent: soc
[119895.998671] mtk-iommu 10205000.iommu: mtk_iommu_resume+0x0/0x138 returned 0 after 2 usecs
[119895.998687] mediatek-disp-ovl 14008000.ovl: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.998699] mediatek-disp-ovl 14008000.ovl: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.998713] mediatek-disp-ovl 14009000.ovl: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.998725] mediatek-disp-ovl 14009000.ovl: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.998739] mediatek-disp-ovl 1400a000.ovl: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.998750] mediatek-disp-ovl 1400a000.ovl: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.998765] mediatek-disp-rdma 1400b000.rdma: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.998777] mediatek-disp-rdma 1400b000.rdma: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.998791] mediatek-disp-rdma 1400c000.rdma: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.998802] mediatek-disp-rdma 1400c000.rdma: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.998817] mediatek-dpi 14015000.dpi: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.998828] mediatek-dpi 14015000.dpi: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.998842] mtk-dsi 14014000.dsi: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.998854] mtk-dsi 14014000.dsi: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.998878] mali 13040000.mali: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.998942] mali 13040000.mali: genpd_resume_noirq+0x0/0xc4 returned 0 after 49 usecs
[119895.999042] mtk-mdp3 14001000.mdp_rdma0: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.999055] mtk-mdp3 14001000.mdp_rdma0: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.999072] mtk-cam-dip 15022000.dip: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.999084] mtk-cam-dip 15022000.dip: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.999099] mtk-fd-4.0 1502b000.fd: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.999111] mtk-fd-4.0 1502b000.fd: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.999127] mtk-vcodec-dec 16000000.vcodec: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.999139] mtk-vcodec-dec 16000000.vcodec: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.999168] mtk-jpeg 17030000.venc_jpg: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.999180] mtk-jpeg 17030000.venc_jpg: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.999241] mtk-vcodec-enc 17020000.vcodec: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.999253] mtk-vcodec-enc 17020000.vcodec: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.999270] mtk-cam-p1 1a000000.camisp: calling genpd_resume_noirq+0x0/0xc4 @ 7219, parent: soc
[119895.999283] mtk-cam-p1 1a000000.camisp: genpd_resume_noirq+0x0/0xc4 returned 0 after 0 usecs
[119895.999400] PM: noirq resume of devices complete after 4.427 msecs
[119896.000868] mtk-smi-common 14019000.smi: calling pm_runtime_force_resume+0x0/0xac @ 7219, parent: soc
[119896.000890] mtk-smi-common 14019000.smi: pm_runtime_force_resume+0x0/0xac returned 0 after 8 usecs
[119896.000904] mtk-smi-larb 14017000.larb: calling pm_runtime_force_resume+0x0/0xac @ 7219, parent: soc
[119896.000916] mtk-smi-larb 14017000.larb: pm_runtime_force_resume+0x0/0xac returned 0 after 0 usecs
[119896.000928] mtk-smi-larb 15021000.larb: calling pm_runtime_force_resume+0x0/0xac @ 7219, parent: soc
[119896.000946] mtk-smi-larb 15021000.larb: pm_runtime_force_resume+0x0/0xac returned 0 after 6 usecs
[119896.000959] mtk-smi-larb 1502f000.larb: calling pm_runtime_force_resume+0x0/0xac @ 7219, parent: soc
[119896.000971] mtk-smi-larb 1502f000.larb: pm_runtime_force_resume+0x0/0xac returned 0 after 0 usecs
[119896.000984] mtk-smi-larb 16010000.larb: calling pm_runtime_force_resume+0x0/0xac @ 7219, parent: soc
[119896.001006] mtk-smi-larb 16010000.larb: pm_runtime_force_resume+0x0/0xac returned 0 after 10 usecs
[119896.001020] mtk-smi-larb 17010000.larb: calling pm_runtime_force_resume+0x0/0xac @ 7219, parent: soc
[119896.001031] mtk-smi-larb 17010000.larb: pm_runtime_force_resume+0x0/0xac returned 0 after 0 usecs
[119896.001045] mtk-smi-larb 1a001000.larb: calling pm_runtime_force_resume+0x0/0xac @ 7219, parent: soc
[119896.001057] mtk-smi-larb 1a001000.larb: pm_runtime_force_resume+0x0/0xac returned 0 after 0 usecs
[119896.001070] mtk-smi-larb 1a002000.larb: calling pm_runtime_force_resume+0x0/0xac @ 7219, parent: soc
[119896.001081] mtk-smi-larb 1a002000.larb: pm_runtime_force_resume+0x0/0xac returned 0 after 0 usecs
[119896.001445] PM: early resume of devices complete after 1.763 msecs
[119896.001598] reg-dummy reg-dummy: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.001612] reg-dummy reg-dummy: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.001630] regulator regulator.0: calling regulator_resume+0x0/0xbc @ 7219, parent: reg-dummy
[119896.001644] regulator regulator.0: regulator_resume+0x0/0xbc returned 0 after 1 usecs
[119896.001659] ramoops ffedb000.ramoops: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.001671] ramoops ffedb000.ramoops: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.001687] coreboot_table_of ffed9000.coreboot: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.001698] coreboot_table_of ffed9000.coreboot: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.001712] platform firmware:chromeos: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.001724] platform firmware:chromeos: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.001739] armv8-pmu pmu-a53: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.001750] armv8-pmu pmu-a53: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.001763] armv8-pmu pmu-a73: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.001775] armv8-pmu pmu-a73: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.001789] platform psci: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.001800] platform psci: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.001814] platform timer: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.001826] platform timer: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.001839] platform soc: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.001851] platform soc: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.001870] mediatek,efuse 8000000.soc_data: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.001882] mediatek,efuse 8000000.soc_data: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.001896] clk-mt8183 c530000.syscon: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.001908] clk-mt8183 c530000.syscon: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.001922] clk-mt8183 10000000.syscon: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.001933] clk-mt8183 10000000.syscon: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.001947] clk-mt8183 10001000.syscon: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.001958] clk-mt8183 10001000.syscon: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.001972] clk-mt8183 10003000.syscon: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.002024] clk-mt8183 10003000.syscon: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.002038] mt8183-pinctrl 10005000.pinctrl: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.002051] mt8183-pinctrl 10005000.pinctrl: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.002067] mtk-wdt 10007000.watchdog: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.002082] mtk-wdt 10007000.watchdog: platform_pm_resume+0x0/0x58 returned 0 after 3 usecs
[119896.002095] clk-mt8183 1000c000.syscon: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.002107] clk-mt8183 1000c000.syscon: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.002120] mt-pmic-pwrap 1000d000.pwrap: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.002132] mt-pmic-pwrap 1000d000.pwrap: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.002146] platform 10017000.timer: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.002157] platform 10017000.timer: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.002171] mtk_cmdq 10238000.mailbox: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.002217] mtk_cmdq 10238000.mailbox: platform_pm_resume+0x0/0x58 returned 0 after 2 usecs
[119896.002234] mtk-scp 10500000.scp: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.002246] mtk-scp 10500000.scp: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.002260] mt6577-auxadc 11001000.auxadc: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.003279] mt6577-auxadc 11001000.auxadc: platform_pm_resume+0x0/0x58 returned 0 after 981 usecs
[119896.003296] mt6577-uart 11002000.serial: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.003410] mt6577-uart 11002000.serial: platform_pm_resume+0x0/0x58 returned 0 after 97 usecs
[119896.003425] mt6577-uart 11003000.serial: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.003541] mt6577-uart 11003000.serial: platform_pm_resume+0x0/0x58 returned 0 after 100 usecs
[119896.003557] i2c-mt65xx 11005000.i2c: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.003668] i2c-mt65xx 11005000.i2c: platform_pm_resume+0x0/0x58 returned 0 after 95 usecs
[119896.003682] i2c-mt65xx 11007000.i2c: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.003784] i2c-mt65xx 11007000.i2c: platform_pm_resume+0x0/0x58 returned 0 after 88 usecs
[119896.003799] i2c-mt65xx 11008000.i2c: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.003904] i2c-mt65xx 11008000.i2c: platform_pm_resume+0x0/0x58 returned 0 after 90 usecs
[119896.003918] i2c-mt65xx 11009000.i2c: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004022] i2c-mt65xx 11009000.i2c: platform_pm_resume+0x0/0x58 returned 0 after 90 usecs
[119896.004037] mtk-spi 1100a000.spi: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004062] mtk-spi 1100a000.spi: platform_pm_resume+0x0/0x58 returned 0 after 12 usecs
[119896.004076] platform 1100b000.svs: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004088] platform 1100b000.svs: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.004103] mtk-thermal 1100b000.thermal: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004149] mtk-thermal 1100b000.thermal: platform_pm_resume+0x0/0x58 returned 0 after 32 usecs
[119896.004163] i2c-mt65xx 1100f000.i2c: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004289] i2c-mt65xx 1100f000.i2c: platform_pm_resume+0x0/0x58 returned 0 after 109 usecs
[119896.004304] mtk-spi 11010000.spi: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004340] mtk-spi 11010000.spi: platform_pm_resume+0x0/0x58 returned 0 after 22 usecs
[119896.004355] i2c-mt65xx 11011000.i2c: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004458] i2c-mt65xx 11011000.i2c: platform_pm_resume+0x0/0x58 returned 0 after 87 usecs
[119896.004472] mtk-spi 11012000.spi: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004494] mtk-spi 11012000.spi: platform_pm_resume+0x0/0x58 returned 0 after 10 usecs
[119896.004509] i2c-mt65xx 11016000.i2c: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004614] i2c-mt65xx 11016000.i2c: platform_pm_resume+0x0/0x58 returned 0 after 90 usecs
[119896.004628] clk-mt8183-audio 11220000.audiosys: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004640] clk-mt8183-audio 11220000.audiosys: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.004655] mediatek-mipi-tx 11e50000.mipi-dphy: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004667] mediatek-mipi-tx 11e50000.mipi-dphy: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.004680] mediatek,efuse 11f10000.efuse: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004692] mediatek,efuse 11f10000.efuse: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.004706] mtk-tphy soc:usb-phy@11f40000: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004718] mtk-tphy soc:usb-phy@11f40000: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.004732] clk-mt8183-mm 14000000.syscon: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004744] clk-mt8183-mm 14000000.syscon: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.004758] platform 14000000.mdp_camin: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004769] platform 14000000.mdp_camin: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.004783] platform 14000000.mdp_camin2: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004795] platform 14000000.mdp_camin2: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.004809] platform 15020000.mdp_imgi: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004820] platform 15020000.mdp_imgi: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.004834] platform soc:mdp_img2o@15020000: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004845] platform soc:mdp_img2o@15020000: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.004859] platform 14003000.mdp_rsz0: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004871] platform 14003000.mdp_rsz0: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.004885] platform 14004000.mdp_rsz1: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004897] platform 14004000.mdp_rsz1: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.004910] platform 14005000.mdp_wrot0: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004921] platform 14005000.mdp_wrot0: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.004935] platform soc:mdp_path0_sout@14005000: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004947] platform soc:mdp_path0_sout@14005000: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.004961] platform 14006000.mdp_wdma: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004972] platform 14006000.mdp_wdma: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.004986] platform soc:mdp_path1_sout@14006000: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.004998] platform soc:mdp_path1_sout@14006000: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005011] platform 1400f000.ccorr: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.005022] platform 1400f000.ccorr: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005036] platform 14010000.aal: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.005047] platform 14010000.aal: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005061] platform 14012000.dither: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.005073] platform 14012000.dither: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005086] platform 1401c000.mdp_ccorr: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.005098] platform 1401c000.mdp_ccorr: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005113] clk-mt8183-img 15020000.syscon: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.005125] clk-mt8183-img 15020000.syscon: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005139] clk-mt8183-vdec 16000000.syscon: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.005150] clk-mt8183-vdec 16000000.syscon: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005164] clk-mt8183-venc 17000000.syscon: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.005176] clk-mt8183-venc 17000000.syscon: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005225] clk-mt8183-ipu_conn 19000000.syscon: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.005238] clk-mt8183-ipu_conn 19000000.syscon: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005253] clk-mt8183-ipu_adl 19010000.syscon: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.005265] clk-mt8183-ipu_adl 19010000.syscon: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005280] clk-mt8183-ipu_core0 19180000.syscon: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.005292] clk-mt8183-ipu_core0 19180000.syscon: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005306] clk-mt8183-ipu_core1 19280000.syscon: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.005317] clk-mt8183-ipu_core1 19280000.syscon: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005332] clk-mt8183-cam 1a000000.syscon: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.005344] clk-mt8183-cam 1a000000.syscon: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005360] reg-fixed-voltage regulator@0: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.005372] reg-fixed-voltage regulator@0: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005386] reg-fixed-voltage regulator@1: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.005398] reg-fixed-voltage regulator@1: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005411] reg-fixed-voltage regulator@2: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.005423] reg-fixed-voltage regulator@2: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005437] reg-fixed-voltage regulator@3: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.005448] reg-fixed-voltage regulator@3: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005463] reg-fixed-voltage regulator@4: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.005474] reg-fixed-voltage regulator@4: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005488] reg-fixed-voltage pp1800_alw: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.005500] reg-fixed-voltage pp1800_alw: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005514] reg-fixed-voltage pp3300_alw: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.005526] reg-fixed-voltage pp3300_alw: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005540] bt-sco bt-sco: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.005552] bt-sco bt-sco: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005567] pwrseq_simple wifi-pwrseq: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.005578] pwrseq_simple wifi-pwrseq: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005593] gpio-keys wifi_wakeup: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.005616] gpio-keys wifi_wakeup: platform_pm_resume+0x0/0x58 returned 0 after 10 usecs
[119896.005630] max98357a max98357a: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.005642] max98357a max98357a: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005656] reg-fixed-voltage ppvarn-lcd: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.005668] reg-fixed-voltage ppvarn-lcd: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005682] reg-fixed-voltage ppvarp-lcd: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.005693] reg-fixed-voltage ppvarp-lcd: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005707] reg-fixed-voltage pp1800-lcd: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.005719] reg-fixed-voltage pp1800-lcd: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.005742] regulator regulator.1: calling regulator_resume+0x0/0xbc @ 7219, parent: regulator@0
[119896.005755] regulator regulator.1: regulator_resume+0x0/0xbc returned 0 after 1 usecs
[119896.005769] regulator regulator.2: calling regulator_resume+0x0/0xbc @ 7219, parent: regulator@1
[119896.005782] regulator regulator.2: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.005796] regulator regulator.3: calling regulator_resume+0x0/0xbc @ 7219, parent: regulator@2
[119896.005809] regulator regulator.3: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.005823] regulator regulator.4: calling regulator_resume+0x0/0xbc @ 7219, parent: regulator@3
[119896.005835] regulator regulator.4: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.005849] regulator regulator.5: calling regulator_resume+0x0/0xbc @ 7219, parent: regulator@4
[119896.005861] regulator regulator.5: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.005875] regulator regulator.6: calling regulator_resume+0x0/0xbc @ 7219, parent: pp1800_alw
[119896.005888] regulator regulator.6: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.005902] regulator regulator.7: calling regulator_resume+0x0/0xbc @ 7219, parent: pp3300_alw
[119896.005914] regulator regulator.7: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.005928] regulator regulator.8: calling regulator_resume+0x0/0xbc @ 7219, parent: ppvarn-lcd
[119896.005941] regulator regulator.8: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.005955] regulator regulator.9: calling regulator_resume+0x0/0xbc @ 7219, parent: ppvarp-lcd
[119896.005967] regulator regulator.9: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.005982] regulator regulator.10: calling regulator_resume+0x0/0xbc @ 7219, parent: pp1800-lcd
[119896.005994] regulator regulator.10: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006040] alarmtimer alarmtimer: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.006056] alarmtimer alarmtimer: platform_pm_resume+0x0/0x58 returned 0 after 4 usecs
[119896.006090] mt6397 1000d000.pwrap:mt6358: calling platform_pm_resume+0x0/0x58 @ 7219, parent: 1000d000.pwrap
[119896.006102] mt6397 1000d000.pwrap:mt6358: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.006117] serial8250 serial8250: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.006130] serial8250 serial8250: platform_pm_resume+0x0/0x58 returned 0 after 1 usecs
[119896.006158] hci_uart_qca serial0-0: calling qca_resume+0x0/0x44 [hci_uart] @ 7219, parent: serial0
[119896.006173] hci_uart_qca serial0-0: qca_resume+0x0/0x44 [hci_uart] returned 0 after 0 usecs
[119896.006220] platform vgem: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.006233] platform vgem: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.006268] mt6358-regulator mt6358-regulator: calling platform_pm_resume+0x0/0x58 @ 7219, parent: 1000d000.pwrap:mt6358
[119896.006280] mt6358-regulator mt6358-regulator: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.006295] regulator regulator.11: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006308] regulator regulator.11: regulator_resume+0x0/0xbc returned 0 after 1 usecs
[119896.006323] regulator regulator.12: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006335] regulator regulator.12: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006349] regulator regulator.13: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006361] regulator regulator.13: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006375] regulator regulator.14: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006388] regulator regulator.14: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006402] regulator regulator.15: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006414] regulator regulator.15: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006428] regulator regulator.16: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006440] regulator regulator.16: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006454] regulator regulator.17: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006466] regulator regulator.17: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006480] regulator regulator.18: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006493] regulator regulator.18: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006507] regulator regulator.19: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006519] regulator regulator.19: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006533] regulator regulator.20: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006546] regulator regulator.20: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006560] regulator regulator.21: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006572] regulator regulator.21: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006587] regulator regulator.22: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006599] regulator regulator.22: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006613] regulator regulator.23: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006625] regulator regulator.23: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006640] regulator regulator.24: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006652] regulator regulator.24: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006667] regulator regulator.25: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006679] regulator regulator.25: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006702] regulator regulator.26: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006720] mtu3 11201000.usb: calling platform_pm_resume+0x0/0x58 @ 7227, parent: soc
[119896.006733] regulator regulator.26: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006748] regulator regulator.27: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006760] regulator regulator.27: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006774] regulator regulator.28: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006787] regulator regulator.28: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006801] mtu3 11201000.usb: platform_pm_resume+0x0/0x58 returned 0 after 66 usecs
[119896.006807] regulator regulator.29: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006817] regulator regulator.29: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006828] regulator regulator.30: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006837] regulator regulator.30: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006848] regulator regulator.31: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006857] regulator regulator.31: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006869] regulator regulator.32: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006878] regulator regulator.32: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006889] regulator regulator.33: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006904] regulator regulator.33: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.006918] xhci-mtk 11200000.xhci: calling platform_pm_resume+0x0/0x58 @ 7231, parent: 11201000.usb
[119896.006933] regulator regulator.34: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.006942] xhci-mtk 11200000.xhci: platform_pm_resume+0x0/0x58 returned 0 after 10 usecs
[119896.006980] usb usb1: calling usb_dev_resume+0x0/0x2c @ 15146, parent: 11200000.xhci
[119896.007001] usb usb2: calling usb_dev_resume+0x0/0x2c @ 2234, parent: 11200000.xhci
[119896.007039] usb usb2: usb_dev_resume+0x0/0x2c returned 0 after 20 usecs
[119896.007063] regulator regulator.34: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.007069] usb usb1: usb_dev_resume+0x0/0x2c returned 0 after 73 usecs
[119896.007089] regulator regulator.35: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.007101] regulator regulator.35: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.007113] regulator regulator.36: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.007122] regulator regulator.36: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.007133] regulator regulator.37: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.007148] regulator regulator.37: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.007162] regulator regulator.38: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.007175] regulator regulator.38: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.007220] regulator regulator.39: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.007234] regulator regulator.39: regulator_resume+0x0/0xbc returned 0 after 1 usecs
[119896.007249] regulator regulator.40: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.007261] regulator regulator.40: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.007276] regulator regulator.41: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.007288] regulator regulator.41: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.007300] usb 1-1: calling usb_dev_resume+0x0/0x2c @ 7083, parent: usb1
[119896.007330] regulator regulator.42: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.007343] regulator regulator.42: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.007357] regulator regulator.43: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.007370] regulator regulator.43: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.007384] regulator regulator.44: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.007396] regulator regulator.44: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.007411] regulator regulator.45: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.007423] regulator regulator.45: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.007437] regulator regulator.46: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.007449] regulator regulator.46: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.007463] regulator regulator.47: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.007476] regulator regulator.47: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.007490] regulator regulator.48: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.007502] regulator regulator.48: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.007517] regulator regulator.49: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.007529] regulator regulator.49: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.007544] regulator regulator.50: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.007556] regulator regulator.50: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.007570] regulator regulator.51: calling regulator_resume+0x0/0xbc @ 7219, parent: mt6358-regulator
[119896.007582] regulator regulator.51: regulator_resume+0x0/0xbc returned 0 after 0 usecs
[119896.007597] mt6397-rtc mt6397-rtc: calling platform_pm_resume+0x0/0x58 @ 7219, parent: 1000d000.pwrap:mt6358
[119896.007615] mt6397-rtc mt6397-rtc: platform_pm_resume+0x0/0x58 returned 0 after 5 usecs
[119896.007638] cr50_spi spi0.0: calling cr50_spi_resume+0x0/0x3c @ 7219, parent: spi0
[119896.007650] cr50_spi spi0.0: cr50_spi_resume+0x0/0x3c returned 0 after 0 usecs
[119896.007674] mtd mtd0: calling mtd_cls_resume+0x0/0x38 @ 7219, parent: spi1.0
[119896.007839] mtd mtd0: mtd_cls_resume+0x0/0x38 returned 0 after 147 usecs
[119896.007854] mtd mtd0ro: calling mtd_cls_resume+0x0/0x38 @ 7219, parent: spi1.0
[119896.007865] mtd mtd0ro: mtd_cls_resume+0x0/0x38 returned 0 after 0 usecs
[119896.007885] cros-ec-spi spi2.0: calling cros_ec_spi_resume+0x0/0x28 @ 7219, parent: spi2
[119896.008873] cros-ec-spi spi2.0: cros_ec_spi_resume+0x0/0x28 returned 0 after 951 usecs
[119896.008890] platform Fixed MDIO bus.0: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.008902] platform Fixed MDIO bus.0: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.008931] rtc rtc0: calling rtc_resume+0x0/0x140 @ 7219, parent: mt6397-rtc
[119896.008944] rtc rtc0: rtc_resume+0x0/0x140 returned 0 after 0 usecs
[119896.008981] i2c_hid 0-005d: calling i2c_hid_resume+0x0/0x124 @ 328, parent: i2c-0
[119896.009033] ov02a10 4-003d: calling pm_runtime_force_resume+0x0/0xac @ 7239, parent: i2c-4
[119896.009047] ov02a10 4-003d: pm_runtime_force_resume+0x0/0xac returned 0 after 0 usecs
[119896.009053] at24 2-0058: calling pm_runtime_force_resume+0x0/0xac @ 17492, parent: i2c-2
[119896.009070] ov8856 2-0010: calling ov8856_resume+0x0/0x70 [ov8856] @ 7240, parent: i2c-2
[119896.009075] at24 2-0058: pm_runtime_force_resume+0x0/0xac returned 0 after 0 usecs
[119896.009085] ov8856 2-0010: ov8856_resume+0x0/0x70 [ov8856] returned 0 after 1 usecs
[119896.009129] it6505_dptx 3-005c: calling it6505_bridge_resume+0x0/0x28 @ 329, parent: i2c-3
[119896.009139] dw9768 2-000c: calling pm_runtime_force_resume+0x0/0xac @ 7238, parent: i2c-2
[119896.009147] dw9768 2-000c: pm_runtime_force_resume+0x0/0xac returned 0 after 0 usecs
[119896.009245] mtk-cpufreq mtk-cpufreq: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.009258] mtk-cpufreq mtk-cpufreq: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.009278] mtk-msdc 11230000.mmc: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.009290] mtk-msdc 11230000.mmc: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.009332] mmcblk mmc0:0001: calling mmc_bus_resume+0x0/0x60 @ 7084, parent: mmc0
[119896.009338] mtk-msdc 11240000.mmc: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.009347] mtk-msdc 11240000.mmc: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.009379] mmcblk mmc0:0001: mmc_bus_resume+0x0/0x60 returned 0 after 16 usecs
[119896.009385] mmc mmc1:0001: calling mmc_bus_resume+0x0/0x60 @ 7230, parent: mmc1
[119896.061158] it6505_dptx 3-005c: it6505_bridge_resume+0x0/0x28 returned 0 after 50753 usecs
[119896.082720] mmc1: queuing unknown CIS tuple 0x01 (3 bytes)
[119896.090853] mmc1: queuing unknown CIS tuple 0x1a (5 bytes)
[119896.094062] mmc1: queuing unknown CIS tuple 0x1b (8 bytes)
[119896.094708] mmc1: queuing unknown CIS tuple 0x14 (0 bytes)
[119896.097571] mtk-msdc 11240000.mmc: phase: [map:fc3fffff] [maxlen:22] [final:7]
[119896.097604] mmc mmc1:0001: mmc_bus_resume+0x0/0x60 returned 0 after 86133 usecs
[119896.097856] ath10k_sdio mmc1:0001:1: calling pm_generic_resume+0x0/0x48 @ 331, parent: mmc1:0001
[119896.097879] ath10k_sdio mmc1:0001:1: pm_generic_resume+0x0/0x48 returned 0 after 1 usecs
[119896.098063] ieee80211 phy0: calling wiphy_resume+0x0/0x1dc [cfg80211] @ 7237, parent: mmc1:0001:1
[119896.107402] usb 1-1: usb_dev_resume+0x0/0x2c returned 0 after 97730 usecs
[119896.107640] usb 1-1.1: calling usb_dev_resume+0x0/0x2c @ 7241, parent: 1-1
[119896.108953] usb 1-1.1: usb_dev_resume+0x0/0x2c returned 0 after 1266 usecs
[119896.147284] i2c_hid 0-005d: i2c_hid_resume+0x0/0x124 returned 0 after 135020 usecs
[119896.147476] input input0: calling input_dev_resume+0x0/0x48 @ 7219, parent: 0018:27C6:0E30.0001
[119896.147490] input input0: input_dev_resume+0x0/0x48 returned 0 after 1 usecs
[119896.147506] input input1: calling input_dev_resume+0x0/0x48 @ 7219, parent: 0018:27C6:0E30.0001
[119896.147517] input input1: input_dev_resume+0x0/0x48 returned 0 after 0 usecs
[119896.147541] cros-ec-dev cros-ec-dev.0.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: spi2.0
[119896.147554] cros-ec-dev cros-ec-dev.0.auto: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.147591] cros-ec-sensorhub cros-ec-sensorhub.1.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-dev.0.auto
[119896.148129] cros-ec-sensorhub cros-ec-sensorhub.1.auto: platform_pm_resume+0x0/0x58 returned 0 after 510 usecs
[119896.148146] cros-usbpd-charger cros-usbpd-charger.2.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-dev.0.auto
[119896.148292] cros-usbpd-charger cros-usbpd-charger.2.auto: platform_pm_resume+0x0/0x58 returned 0 after 128 usecs
[119896.148310] cros-usbpd-logger cros-usbpd-logger.3.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-dev.0.auto
[119896.148326] cros-usbpd-logger cros-usbpd-logger.3.auto: platform_pm_resume+0x0/0x58 returned 0 after 2 usecs
[119896.148348] cros-usbpd-notify cros-usbpd-notify.4.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-dev.0.auto
[119896.148361] cros-usbpd-notify cros-usbpd-notify.4.auto: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.148483] cros-ec-chardev cros-ec-chardev.5.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-dev.0.auto
[119896.148509] cros-ec-chardev cros-ec-chardev.5.auto: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.148531] cros-ec-debugfs cros-ec-debugfs.6.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-dev.0.auto
[119896.148591] cros-ec-debugfs cros-ec-debugfs.6.auto: platform_pm_resume+0x0/0x58 returned 0 after 45 usecs
[119896.148607] platform cros-ec-lightbar.7.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-dev.0.auto
[119896.148619] platform cros-ec-lightbar.7.auto: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.148634] cros-ec-pd-sysfs cros-ec-pd-sysfs.8.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-dev.0.auto
[119896.148646] cros-ec-pd-sysfs cros-ec-pd-sysfs.8.auto: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.148661] cros-ec-sysfs cros-ec-sysfs.9.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-dev.0.auto
[119896.148673] cros-ec-sysfs cros-ec-sysfs.9.auto: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.148688] cros-ec-i2c-tunnel 11012000.spi:ec@0:i2c-tunnel: calling platform_pm_resume+0x0/0x58 @ 7219, parent: spi2.0
[119896.148722] cros-ec-i2c-tunnel 11012000.spi:ec@0:i2c-tunnel: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.149040] cbas_ec 11012000.spi:ec@0:cbas: calling platform_pm_resume+0x0/0x58 @ 7219, parent: spi2.0
[119896.149390] cbas_ec 11012000.spi:ec@0:cbas: platform_pm_resume+0x0/0x58 returned 0 after 326 usecs
[119896.149407] extcon-usbc-cros-ec 11012000.spi:ec@0:extcon@0: calling platform_pm_resume+0x0/0x58 @ 7219, parent: spi2.0
[119896.150983] extcon-usbc-cros-ec 11012000.spi:ec@0:extcon@0: platform_pm_resume+0x0/0x58 returned 0 after 1525 usecs
[119896.151001] cros-ec-keyb 11012000.spi:ec@0:keyboard-controller: calling platform_pm_resume+0x0/0x58 @ 7219, parent: spi2.0
[119896.153844] cros-ec-keyb 11012000.spi:ec@0:keyboard-controller: platform_pm_resume+0x0/0x58 returned 0 after 2762 usecs
[119896.153861] input input3: calling input_dev_resume+0x0/0x48 @ 7219, parent: 11012000.spi:ec@0:keyboard-controller
[119896.153872] input input3: input_dev_resume+0x0/0x48 returned 0 after 0 usecs
[119896.153887] input input4: calling input_dev_resume+0x0/0x48 @ 7219, parent: 11012000.spi:ec@0:keyboard-controller
[119896.153898] input input4: input_dev_resume+0x0/0x48 returned 0 after 0 usecs
[119896.153917] mediatek-cci-devfreq cci: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.153929] mediatek-cci-devfreq cci: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.153954] snd-soc-dummy snd-soc-dummy: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.153966] snd-soc-dummy snd-soc-dummy: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.153991] mtk-scpsys 10006000.syscon: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.154003] mtk-scpsys 10006000.syscon: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.154028] mediatek-drm 14000000.dispsys: calling mtk_drm_sys_resume+0x0/0x44 @ 7219, parent: soc
[119896.154128] mediatek-drm 14000000.dispsys: mtk_drm_sys_resume+0x0/0x44 returned 0 after 86 usecs
[119896.154146] hdmi-audio-codec hdmi-audio-codec.11.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: 3-005c
[119896.154158] hdmi-audio-codec hdmi-audio-codec.11.auto: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.154178] generic-adc-thermal tboard_thermistor1: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.154215] generic-adc-thermal tboard_thermistor1: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.154231] generic-adc-thermal tboard_thermistor2: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.154243] generic-adc-thermal tboard_thermistor2: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.154258] cros-ec-pd-update cros-ec-pd-update.10.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-dev.0.auto
[119896.154272] cros-ec-pd-update cros-ec-pd-update.10.auto: platform_pm_resume+0x0/0x58 returned 0 after 1 usecs
[119896.154310] mt8183_mt6358_ts3a227 mt8183-sound: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.154347] mt8183_mt6358_ts3a227 mt8183-sound: platform_pm_resume+0x0/0x58 returned 0 after 23 usecs
[119896.154364] mt6358-sound mt6358-sound: calling platform_pm_resume+0x0/0x58 @ 7219, parent: 1000d000.pwrap:mt6358
[119896.154376] mt6358-sound mt6358-sound: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.154435] input input5: calling input_dev_resume+0x0/0x48 @ 7219, parent: card0
[119896.154446] input input5: input_dev_resume+0x0/0x48 returned 0 after 0 usecs
[119896.154472] pwm-backlight backlight_lcd0: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.154488] pwm-backlight backlight_lcd0: platform_pm_resume+0x0/0x58 returned 0 after 3 usecs
[119896.154505] backlight backlight_lcd0: calling backlight_resume+0x0/0x8c @ 7219, parent: backlight_lcd0
[119896.154517] backlight backlight_lcd0: backlight_resume+0x0/0x8c returned 0 after 0 usecs
[119896.154535] mtk-iommu 10205000.iommu: calling platform_pm_resume+0x0/0x58 @ 7219, parent: soc
[119896.154547] mtk-iommu 10205000.iommu: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.154586] panel-boe-tv101wum-nl6 14014000.dsi.0: calling pm_generic_resume+0x0/0x48 @ 7219, parent: 14014000.dsi
[119896.154598] panel-boe-tv101wum-nl6 14014000.dsi.0: pm_generic_resume+0x0/0x48 returned 0 after 0 usecs
[119896.154623] mali 13040000.mali: calling kbase_device_resume+0x0/0x78 @ 7219, parent: soc
[119896.155413] mali 13040000.mali: kbase_device_resume+0x0/0x78 returned 0 after 757 usecs
[119896.155434] input input6: calling input_dev_resume+0x0/0x48 @ 7219, parent: wifi_wakeup
[119896.155446] input input6: input_dev_resume+0x0/0x48 returned 0 after 0 usecs
[119896.155462] platform SVS_CPU_LITTLE.0: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.155474] platform SVS_CPU_LITTLE.0: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.155489] platform SVS_CPU_BIG.0: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.155501] platform SVS_CPU_BIG.0: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.155515] platform SVS_CCI.0: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.155527] platform SVS_CCI.0: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.155541] platform SVS_GPU.0: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.155553] platform SVS_GPU.0: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.155575] input input9: calling input_dev_resume+0x0/0x48 @ 7219, parent: 11012000.spi:ec@0:cbas
[119896.155586] input input9: input_dev_resume+0x0/0x48 returned 0 after 0 usecs
[119896.155605] platform regulatory.0: calling platform_pm_resume+0x0/0x58 @ 7219, parent: platform
[119896.155617] platform regulatory.0: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.155636] cros-ec-sensors cros-ec-accel.12.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-sensorhub.1.auto
[119896.159909] cros-ec-sensors cros-ec-accel.12.auto: platform_pm_resume+0x0/0x58 returned 0 after 4158 usecs
[119896.159927] cros-ec-sensors cros-ec-gyro.13.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-sensorhub.1.auto
[119896.159939] cros-ec-sensors cros-ec-gyro.13.auto: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.159955] cros-ec-light-prox cros-ec-light.14.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-sensorhub.1.auto
[119896.159968] cros-ec-light-prox cros-ec-light.14.auto: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.159984] cros-ec-sync cros-ec-sync.15.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-sensorhub.1.auto
[119896.159996] cros-ec-sync cros-ec-sync.15.auto: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.160011] cros-ec-activity cros-ec-activity.16.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-sensorhub.1.auto
[119896.160024] cros-ec-activity cros-ec-activity.16.auto: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.160038] cros-ec-ring cros-ec-ring.17.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-sensorhub.1.auto
[119896.160051] cros-ec-ring cros-ec-ring.17.auto: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.499218] ieee80211 phy0: wiphy_resume+0x0/0x1dc [cfg80211] returned 0 after 391671 usecs
[119896.499467] rfkill rfkill0: calling rfkill_resume+0x0/0x70 @ 7219, parent: phy0
[119896.499497] rfkill rfkill0: rfkill_resume+0x0/0x70 returned 0 after 7 usecs
[119896.499534] rfkill rfkill1: calling rfkill_resume+0x0/0x70 @ 7219, parent: hci0
[119896.499560] rfkill rfkill1: rfkill_resume+0x0/0x70 returned 0 after 6 usecs
[119896.499586] cros-ec-rpmsg 10500000.scp.cros-ec-rpmsg.13.-1: calling cros_ec_rpmsg_resume+0x0/0x28 [cros_ec_rpmsg] @ 7219, parent: 10500000.scp
[119896.499857] cros-ec-rpmsg 10500000.scp.cros-ec-rpmsg.13.-1: cros_ec_rpmsg_resume+0x0/0x28 [cros_ec_rpmsg] returned 0 after 249 usecs
[119896.499882] mtk-mdp3 14001000.mdp_rdma0: calling mdp_resume+0x0/0x2c [mtk_mdp3] @ 7219, parent: soc
[119896.499897] mtk-mdp3 14001000.mdp_rdma0: mdp_resume+0x0/0x2c [mtk_mdp3] returned 0 after 0 usecs
[119896.499919] mtk-cam-dip 15022000.dip: calling mtk_dip_pm_resume+0x0/0x48 [mtk_dip] @ 7219, parent: soc
[119896.499933] mtk-cam-dip 15022000.dip: mtk_dip_pm_resume+0x0/0x48 [mtk_dip] returned 0 after 0 usecs
[119896.499952] mtk-fd-4.0 1502b000.fd: calling mtk_fd_resume+0x0/0xb4 [mtk_fd] @ 7219, parent: soc
[119896.499966] mtk-fd-4.0 1502b000.fd: mtk_fd_resume+0x0/0xb4 [mtk_fd] returned 0 after 1 usecs
[119896.500008] mtk-jpeg 17030000.venc_jpg: calling mtk_jpeg_resume+0x0/0x40 [mtk_jpeg] @ 7219, parent: soc
[119896.500025] mtk-jpeg 17030000.venc_jpg: mtk_jpeg_resume+0x0/0x40 [mtk_jpeg] returned 0 after 3 usecs
[119896.500077] mtk-cam-p1 1a000000.camisp: calling mtk_isp_pm_resume+0x0/0xb0 [mtk_cam_isp] @ 7219, parent: soc
[119896.500090] mtk-cam-p1 1a000000.camisp: mtk_isp_pm_resume+0x0/0xb0 [mtk_cam_isp] returned 0 after 0 usecs
[119896.500130] cros-ec-dev cros-ec-dev.18.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: 10500000.scp.cros-ec-rpmsg.13.-1
[119896.500142] cros-ec-dev cros-ec-dev.18.auto: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.500159] cros-ec-chardev cros-ec-chardev.19.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-dev.18.auto
[119896.500172] cros-ec-chardev cros-ec-chardev.19.auto: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.500242] cros-ec-debugfs cros-ec-debugfs.20.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-dev.18.auto
[119896.500280] cros-ec-debugfs cros-ec-debugfs.20.auto: platform_pm_resume+0x0/0x58 returned 0 after 5 usecs
[119896.500337] platform cros-ec-lightbar.21.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-dev.18.auto
[119896.500455] platform cros-ec-lightbar.21.auto: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.500471] cros-ec-pd-sysfs cros-ec-pd-sysfs.22.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-dev.18.auto
[119896.500484] cros-ec-pd-sysfs cros-ec-pd-sysfs.22.auto: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.500499] cros-ec-sysfs cros-ec-sysfs.23.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-dev.18.auto
[119896.500511] cros-ec-sysfs cros-ec-sysfs.23.auto: platform_pm_resume+0x0/0x58 returned 0 after 0 usecs
[119896.500526] cros-ec-pd-update cros-ec-pd-update.24.auto: calling platform_pm_resume+0x0/0x58 @ 7219, parent: cros-ec-dev.18.auto
[119896.500540] cros-ec-pd-update cros-ec-pd-update.24.auto: platform_pm_resume+0x0/0x58 returned 0 after 2 usecs
[119896.500646] input input11: calling input_dev_resume+0x0/0x48 @ 7219, parent: 0003:18D1:503C.0004
[119896.500659] input input11: input_dev_resume+0x0/0x48 returned 0 after 2 usecs
[119896.500680] input input12: calling input_dev_resume+0x0/0x48 @ 7219, parent: 0003:18D1:503C.0005
[119896.500692] input input12: input_dev_resume+0x0/0x48 returned 0 after 0 usecs
[119896.500713] PM: resume of devices complete after 499.256 msecs
[119896.502113] PM: Finishing wakeup.
[119896.502117] OOM killer enabled.
[119896.502124] Restarting tasks ... done.
[119896.510629] PM: suspend exit
[119896.551590] mtk-msdc 11230000.mmc: phase: [map:ffffffff] [maxlen:32] [final:10]
[119901.467380] wlan0: authenticate with 00:09:4f:bd:fb:05
[119901.521090] wlan0: send auth to 00:09:4f:bd:fb:05 (try 1/3)
[119901.548494] wlan0: authenticated
[119901.549237] wlan0: associate with 00:09:4f:bd:fb:05 (try 1/3)
[119901.642348] wlan0: RX AssocResp from 00:09:4f:bd:fb:05 (capab=0x431 status=0 aid=11)
[119901.646556] wlan0: associated
[119901.646853] ath: EEPROM regdomain: 0x8114
[119901.646855] ath: EEPROM indicates we should expect a country code
[119901.646858] ath: doing EEPROM country->regdmn map search
[119901.646860] ath: country maps to regdmn code: 0x37
[119901.646862] ath: Country alpha2 being used: DE
[119901.646864] ath: Regpair used: 0x37
[119901.646867] ath: regdomain 0x8114 dynamically updated by country element
[119903.733776] Chromium OS LSM: nosymfollow option should be changed to MS_NOSYMFOLLOW flag.
[120004.396594] entering low_mem (avail RAM = 206844 kB, avail swap 827376 kB, avail file 0 kB, anon mem: 1514000 kB)
[120006.069708] low_mem_check: 5 callbacks suppressed
[120006.069715] entering low_mem (avail RAM = 206116 kB, avail swap 809376 kB, avail file 3772 kB, anon mem: 1483720 kB)
[120007.100468] low_mem_check: 3 callbacks suppressed
[120007.100477] entering low_mem (avail RAM = 206364 kB, avail swap 812136 kB, avail file 0 kB, anon mem: 1495224 kB)
[120008.123268] wlan0: deauthenticating from 00:09:4f:bd:fb:05 by local choice (Reason: 3=DEAUTH_LEAVING)
[120008.128474] entering low_mem (avail RAM = 206824 kB, avail swap 777304 kB, avail file 8164 kB, anon mem: 1458308 kB)
[120008.167893] wlan0: authenticate with 1a:4e:16:b4:4a:bb
[120008.216206] wlan0: send auth to 1a:4e:16:b4:4a:bb (try 1/3)
[120009.194855] low_mem_check: 7 callbacks suppressed
[120009.194861] entering low_mem (avail RAM = 206748 kB, avail swap 814216 kB, avail file 0 kB, anon mem: 1498524 kB)
[120009.480011] wlan0: send auth to 1a:4e:16:b4:4a:bb (try 2/3)
[120009.824739] binder: 6695:6774 transaction failed 29189/-22, size 12760-0 line 3000
[120010.196661] wlan0: authenticated
[120010.198254] wlan0: associate with 1a:4e:16:b4:4a:bb (try 1/3)
[120010.201302] low_mem_check: 4 callbacks suppressed
[120010.201310] entering low_mem (avail RAM = 206700 kB, avail swap 819236 kB, avail file 1892 kB, anon mem: 1485380 kB)
[120010.215069] wlan0: RX AssocResp from 1a:4e:16:b4:4a:bb (capab=0x401 status=0 aid=2)
[120010.218612] wlan0: associated
[120355.844635] low_mem_check: 1 callbacks suppressed
[120355.844640] entering low_mem (avail RAM = 206844 kB, avail swap 827376 kB, avail file 0 kB, anon mem: 1551976 kB)
[120390.835743] low_mem_check: 3 callbacks suppressed
[120390.835749] entering low_mem (avail RAM = 206840 kB, avail swap 820968 kB, avail file 1408 kB, anon mem: 1440984 kB)
[120393.240959] low_mem_check: 2 callbacks suppressed
[120393.240965] entering low_mem (avail RAM = 206732 kB, avail swap 819348 kB, avail file 1896 kB, anon mem: 1452160 kB)
[120421.997694] low_mem_check: 5 callbacks suppressed
[120421.997701] entering low_mem (avail RAM = 206596 kB, avail swap 817772 kB, avail file 0 kB, anon mem: 1497340 kB)
[120510.484611] low_mem_check: 3 callbacks suppressed
[120510.484617] entering low_mem (avail RAM = 206724 kB, avail swap 807752 kB, avail file 4788 kB, anon mem: 1500172 kB)
[120513.661745] low_mem_check: 4 callbacks suppressed
[120513.661753] entering low_mem (avail RAM = 206824 kB, avail swap 794776 kB, avail file 0 kB, anon mem: 1512332 kB)
[120555.934009] low_mem_check: 1 callbacks suppressed
[120555.934014] entering low_mem (avail RAM = 206600 kB, avail swap 793884 kB, avail file 0 kB, anon mem: 1501536 kB)
[120558.065284] binder_alloc: 6695: binder_alloc_buf, no vma
[120558.065301] binder: 4089:6349 transaction failed 29189/-3, size 2360-16 line 3152
[120558.065307] binder: send failed reply for transaction 12198102 to 6695:6774
[120558.080399] binder: undelivered TRANSACTION_COMPLETE
[120558.080418] binder: undelivered TRANSACTION_ERROR: 29189
[120558.080605] binder: undelivered transaction 12198444, process died.
[120558.080611] binder: undelivered transaction 12198447, process died.
[120558.080728] binder: undelivered transaction 12198441, process died.
[121194.045882] low_mem_check: 1 callbacks suppressed
[121194.045889] entering low_mem (avail RAM = 206824 kB, avail swap 827560 kB, avail file 0 kB, anon mem: 1551180 kB)
[121195.940409] binder: 10325:10437 transaction failed 29189/-22, size 12760-0 line 3000
[121196.265616] low_mem_check: 8 callbacks suppressed
[121196.265622] entering low_mem (avail RAM = 206044 kB, avail swap 794892 kB, avail file 7324 kB, anon mem: 1513468 kB)
[121250.578336] low_mem_check: 1 callbacks suppressed
[121250.578341] entering low_mem (avail RAM = 206588 kB, avail swap 789016 kB, avail file 9336 kB, anon mem: 1525188 kB)
[121254.337372] low_mem_check: 4 callbacks suppressed
[121254.337382] entering low_mem (avail RAM = 206784 kB, avail swap 720364 kB, avail file 0 kB, anon mem: 1472212 kB)
[121256.190275] low_mem_check: 3 callbacks suppressed
[121256.190280] entering low_mem (avail RAM = 206828 kB, avail swap 680596 kB, avail file 0 kB, anon mem: 1446828 kB)
[121675.686070] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 6144000
[121675.686088] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 48000, format 10
[121675.686097] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 48000, format 10
[121675.686491] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x1
[121675.686556] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[121675.686577] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[121707.122755] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[121707.122799] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[121707.122820] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x8
[121710.684850] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 6144000
[121710.684875] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 48000, format 10
[121710.684885] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 48000, format 10
[121710.685419] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x1
[121710.685496] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[121710.685511] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[121760.717264] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[121760.717298] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[121760.717315] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x8
[121975.199652] low_mem_check: 2 callbacks suppressed
[121975.199658] entering low_mem (avail RAM = 206840 kB, avail swap 827364 kB, avail file 0 kB, anon mem: 1617460 kB)
[121982.174258] low_mem_check: 3 callbacks suppressed
[121982.174266] entering low_mem (avail RAM = 206688 kB, avail swap 780188 kB, avail file 0 kB, anon mem: 1517052 kB)
[121983.725758] low_mem_check: 3 callbacks suppressed
[121983.725765] entering low_mem (avail RAM = 206752 kB, avail swap 775100 kB, avail file 12980 kB, anon mem: 1518052 kB)
[121984.834941] low_mem_check: 5 callbacks suppressed
[121984.834947] entering low_mem (avail RAM = 206420 kB, avail swap 793824 kB, avail file 7964 kB, anon mem: 1535192 kB)
[121991.854133] low_mem_check: 3 callbacks suppressed
[121991.854140] entering low_mem (avail RAM = 206752 kB, avail swap 787640 kB, avail file 3696 kB, anon mem: 1520944 kB)
[121999.515915] low_mem_check: 2 callbacks suppressed
[121999.515920] entering low_mem (avail RAM = 206784 kB, avail swap 749968 kB, avail file 19292 kB, anon mem: 1511680 kB)
[122000.596047] low_mem_check: 8 callbacks suppressed
[122000.596054] entering low_mem (avail RAM = 206080 kB, avail swap 735684 kB, avail file 22160 kB, anon mem: 1491448 kB)
[122001.787877] low_mem_check: 3 callbacks suppressed
[122001.787882] entering low_mem (avail RAM = 206784 kB, avail swap 730808 kB, avail file 23692 kB, anon mem: 1472928 kB)
[122785.129497] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 6144000
[122785.129515] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 48000, format 10
[122785.129522] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 48000, format 10
[122785.129965] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x1
[122785.130031] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[122785.130043] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[122819.723851] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x8
[122819.723879] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x8
[122819.723892] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x8
[123248.387349] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_set_sysclk(), freq 6144000
[123248.387367] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 15, rate 48000, format 10
[123248.387375] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_dai_i2s_config(), id 14, rate 48000, format 10
[123248.387651] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_apll_event(), name APLL2, event 0x1
[123248.387724] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S2_MCLK_EN, event 0x1
[123248.387736] mt8183-audio 11220000.audiosys:mt8183-afe-pcm: mtk_mclk_en_event(), name I2S3_MCLK_EN, event 0x1
[123643.298124] low_mem_check: 8 callbacks suppressed
[123643.298129] entering low_mem (avail RAM = 206740 kB, avail swap 811848 kB, avail file 0 kB, anon mem: 1556852 kB)
[123644.349334] low_mem_check: 1 callbacks suppressed
[123644.349340] entering low_mem (avail RAM = 206760 kB, avail swap 824648 kB, avail file 0 kB, anon mem: 1558412 kB)
[123655.812594] low_mem_check: 6 callbacks suppressed
[123655.812600] entering low_mem (avail RAM = 206844 kB, avail swap 827388 kB, avail file 0 kB, anon mem: 1558916 kB)
[123667.583753] low_mem_check: 1 callbacks suppressed
[123667.583761] entering low_mem (avail RAM = 206668 kB, avail swap 820456 kB, avail file 0 kB, anon mem: 1557996 kB)
[123684.554143] low_mem_check: 1 callbacks suppressed
[123684.554151] entering low_mem (avail RAM = 206844 kB, avail swap 827384 kB, avail file 0 kB, anon mem: 1560488 kB)
[123792.867815] low_mem_check: 8 callbacks suppressed
[123792.867821] entering low_mem (avail RAM = 206828 kB, avail swap 827324 kB, avail file 0 kB, anon mem: 1563188 kB)
[123794.827734] binder: release 15917:16006 transaction 12245015 out, still active
[123794.827752] binder: undelivered TRANSACTION_COMPLETE
[123795.118388] low_mem_check: 1 callbacks suppressed
[123795.118396] entering low_mem (avail RAM = 206828 kB, avail swap 826036 kB, avail file 0 kB, anon mem: 1532156 kB)
[123796.167801] entering low_mem (avail RAM = 206588 kB, avail swap 819060 kB, avail file 1824 kB, anon mem: 1537976 kB)
[123796.177180] binder: 4089:15673 transaction failed 29189/0, size 2360-16 line 2932
[123796.177215] binder: send failed reply for transaction 12245015, target dead
[123798.125407] low_mem_check: 4 callbacks suppressed
[123798.125413] entering low_mem (avail RAM = 206844 kB, avail swap 796712 kB, avail file 7668 kB, anon mem: 1518968 kB)
[123799.221241] low_mem_check: 5 callbacks suppressed
[123799.221248] entering low_mem (avail RAM = 206812 kB, avail swap 790916 kB, avail file 9084 kB, anon mem: 1519876 kB)
[123800.571726] low_mem_check: 7 callbacks suppressed
[123800.571731] entering low_mem (avail RAM = 206800 kB, avail swap 771940 kB, avail file 13880 kB, anon mem: 1504968 kB)
[123805.191769] low_mem_check: 6 callbacks suppressed
[123805.191777] entering low_mem (avail RAM = 206436 kB, avail swap 758944 kB, avail file 16700 kB, anon mem: 1490932 kB)
[123808.150068] low_mem_check: 1 callbacks suppressed
[123808.150074] entering low_mem (avail RAM = 206684 kB, avail swap 757616 kB, avail file 17280 kB, anon mem: 1494572 kB)
[123809.399407] low_mem_check: 1 callbacks suppressed
[123809.399413] entering low_mem (avail RAM = 206604 kB, avail swap 758008 kB, avail file 5484 kB, anon mem: 1484424 kB)
[123813.923738] low_mem_check: 1 callbacks suppressed
[123813.923743] entering low_mem (avail RAM = 206640 kB, avail swap 772504 kB, avail file 9472 kB, anon mem: 1504492 kB)
[123814.987167] low_mem_check: 8 callbacks suppressed
[123814.987174] entering low_mem (avail RAM = 206740 kB, avail swap 776212 kB, avail file 12688 kB, anon mem: 1508632 kB)
[123816.196394] low_mem_check: 8 callbacks suppressed
[123816.196401] entering low_mem (avail RAM = 206792 kB, avail swap 766688 kB, avail file 15120 kB, anon mem: 1511656 kB)
[123817.884799] low_mem_check: 3 callbacks suppressed
[123817.884804] entering low_mem (avail RAM = 206740 kB, avail swap 762116 kB, avail file 16212 kB, anon mem: 1508980 kB)
[123819.765680] low_mem_check: 1 callbacks suppressed
[123819.765686] entering low_mem (avail RAM = 206808 kB, avail swap 719452 kB, avail file 26948 kB, anon mem: 1477072 kB)
[123821.670981] low_mem_check: 3 callbacks suppressed
[123821.670987] entering low_mem (avail RAM = 206680 kB, avail swap 717088 kB, avail file 23752 kB, anon mem: 1453312 kB)
[123826.140447] low_mem_check: 2 callbacks suppressed
[123826.140452] entering low_mem (avail RAM = 206840 kB, avail swap 691724 kB, avail file 26864 kB, anon mem: 1442992 kB)
[123827.162423] low_mem_check: 14 callbacks suppressed
[123827.162429] entering low_mem (avail RAM = 206416 kB, avail swap 683980 kB, avail file 35424 kB, anon mem: 1451128 kB)
[123828.184637] low_mem_check: 6 callbacks suppressed
[123828.184644] entering low_mem (avail RAM = 206812 kB, avail swap 696392 kB, avail file 0 kB, anon mem: 1458064 kB)
[123829.271563] low_mem_check: 15 callbacks suppressed
[123829.271571] entering low_mem (avail RAM = 206808 kB, avail swap 713088 kB, avail file 28536 kB, anon mem: 1457352 kB)
[123830.864411] binder: 22615:22742 transaction failed 29189/-22, size 12760-0 line 3000
[123831.324176] low_mem_check: 4 callbacks suppressed
[123831.324191] entering low_mem (avail RAM = 206356 kB, avail swap 757896 kB, avail file 16884 kB, anon mem: 1483048 kB)
[123832.445223] binder_alloc: 22615: binder_alloc_buf, no vma
[123832.445252] binder: 4089:13450 transaction failed 29189/-3, size 244-8 line 3152
[123832.453929] low_mem_check: 1 callbacks suppressed
[123832.453935] entering low_mem (avail RAM = 206740 kB, avail swap 750056 kB, avail file 988 kB, anon mem: 1470096 kB)
[123833.524011] low_mem_check: 2 callbacks suppressed
[123833.524019] entering low_mem (avail RAM = 206824 kB, avail swap 756792 kB, avail file 17628 kB, anon mem: 1483604 kB)
[123834.116689] binder: undelivered transaction 12253860, process died.
[123851.588289] low_mem_check: 1 callbacks suppressed
[123851.588295] entering low_mem (avail RAM = 206608 kB, avail swap 710188 kB, avail file 29064 kB, anon mem: 1452000 kB)
[123853.816652] low_mem_check: 3 callbacks suppressed
[123853.816660] entering low_mem (avail RAM = 206804 kB, avail swap 684592 kB, avail file 35656 kB, anon mem: 1441200 kB)
[123856.375462] low_mem_check: 10 callbacks suppressed
[123856.375469] entering low_mem (avail RAM = 206004 kB, avail swap 681672 kB, avail file 35588 kB, anon mem: 1434516 kB)
[123858.964287] low_mem_check: 13 callbacks suppressed
[123858.964292] entering low_mem (avail RAM = 206840 kB, avail swap 662972 kB, avail file 41100 kB, anon mem: 1421520 kB)
[123952.907049] low_mem_check: 16 callbacks suppressed
[123952.907054] entering low_mem (avail RAM = 204964 kB, avail swap 693216 kB, avail file 31660 kB, anon mem: 1431180 kB)
[123953.984812] low_mem_check: 1 callbacks suppressed
[123953.984818] entering low_mem (avail RAM = 206092 kB, avail swap 693448 kB, avail file 32732 kB, anon mem: 1433100 kB)
[123957.019866] binder: 23270:23381 transaction failed 29189/-22, size 12760-0 line 3000
[123959.500400] low_mem_check: 1 callbacks suppressed
[123959.500407] entering low_mem (avail RAM = 206804 kB, avail swap 678844 kB, avail file 21272 kB, anon mem: 1419740 kB)
[124098.372829] low_mem_check: 2 callbacks suppressed
[124098.372836] entering low_mem (avail RAM = 206676 kB, avail swap 704932 kB, avail file 29852 kB, anon mem: 1460588 kB)
[124101.198972] low_mem_check: 1 callbacks suppressed
[124101.198977] entering low_mem (avail RAM = 206808 kB, avail swap 707436 kB, avail file 29952 kB, anon mem: 1474556 kB)
[124102.804934] low_mem_check: 1 callbacks suppressed
[124102.804939] entering low_mem (avail RAM = 206772 kB, avail swap 706044 kB, avail file 27740 kB, anon mem: 1461400 kB)
[124104.260680] low_mem_check: 7 callbacks suppressed
[124104.260685] entering low_mem (avail RAM = 206840 kB, avail swap 700116 kB, avail file 6964 kB, anon mem: 1459016 kB)
[124105.715417] low_mem_check: 4 callbacks suppressed
[124105.715423] entering low_mem (avail RAM = 206624 kB, avail swap 700628 kB, avail file 14180 kB, anon mem: 1458816 kB)
[124107.276663] low_mem_check: 2 callbacks suppressed
[124107.276668] entering low_mem (avail RAM = 206716 kB, avail swap 700628 kB, avail file 17580 kB, anon mem: 1460156 kB)
[124168.212065] low_mem_check: 1 callbacks suppressed
[124168.212070] entering low_mem (avail RAM = 206764 kB, avail swap 736984 kB, avail file 22520 kB, anon mem: 1409568 kB)
[124171.187855] binder: undelivered transaction 12272546, process died.
[124171.188028] binder: undelivered transaction 12272545, process died.
[124171.188037] binder: send failed reply for transaction 12272565 to 25109:25146
[124407.008890] usb 1-1.1: USB disconnect, device number 5
[124431.801626] usb 1-1.1: new full-speed USB device number 6 using xhci-mtk
[124431.878588] usb 1-1.1: New USB device found, idVendor=18d1, idProduct=503c, bcdDevice= 1.00
[124431.878611] usb 1-1.1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[124431.878617] usb 1-1.1: Product: Hammer
[124431.878624] usb 1-1.1: Manufacturer: Google Inc.
[124431.878630] usb 1-1.1: SerialNumber: 2d002d001457415434393720
[124432.767989] usb 1-1.1: USB disconnect, device number 6
[124432.944233] usb 1-1.1: new full-speed USB device number 7 using xhci-mtk
[124433.021632] usb 1-1.1: New USB device found, idVendor=18d1, idProduct=503c, bcdDevice= 1.00
[124433.021656] usb 1-1.1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[124433.021667] usb 1-1.1: Product: Hammer
[124433.021677] usb 1-1.1: Manufacturer: Google Inc.
[124433.021687] usb 1-1.1: SerialNumber: 2d002d001457415434393720
[124433.027073] input: Google Inc. Hammer as /devices/platform/soc/11201000.usb/11200000.xhci/usb1/1-1/1-1.1/1-1.1:1.0/0003:18D1:503C.0006/input/input13
[124433.080461] hammer 0003:18D1:503C.0006: input,hidraw1: USB HID v1.00 Keyboard [Google Inc. Hammer] on usb-11200000.xhci-1.1/input0
[124433.080627] hammer 0003:18D1:503C.0006: Unable to read base folded state: -32 (expected 10)
[124433.086131] input: Google Inc. Hammer as /devices/platform/soc/11201000.usb/11200000.xhci/usb1/1-1/1-1.1/1-1.1:1.2/0003:18D1:503C.0007/input/input14
[124433.140171] hid-multitouch 0003:18D1:503C.0007: input,hidraw2: USB HID v1.00 Device [Google Inc. Hammer] on usb-11200000.xhci-1.1/input2
[124438.353056] usb 1-1.1: USB disconnect, device number 7
[124438.466242] usb 1-1.1: new full-speed USB device number 8 using xhci-mtk
[124438.544111] usb 1-1.1: New USB device found, idVendor=18d1, idProduct=503c, bcdDevice= 1.00
[124438.544144] usb 1-1.1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[124438.544157] usb 1-1.1: Product: Hammer
[124438.544163] usb 1-1.1: Manufacturer: Google Inc.
[124438.544169] usb 1-1.1: SerialNumber: 2d002d001457415434393720
[124438.554785] input: Google Inc. Hammer as /devices/platform/soc/11201000.usb/11200000.xhci/usb1/1-1/1-1.1/1-1.1:1.0/0003:18D1:503C.0008/input/input15
[124438.608727] hammer 0003:18D1:503C.0008: input,hidraw1: USB HID v1.00 Keyboard [Google Inc. Hammer] on usb-11200000.xhci-1.1/input0
[124438.609998] hammer 0003:18D1:503C.0008: Unable to read base folded state: -32 (expected 10)
[124438.618437] input: Google Inc. Hammer as /devices/platform/soc/11201000.usb/11200000.xhci/usb1/1-1/1-1.1/1-1.1:1.2/0003:18D1:503C.0009/input/input16
[124438.670613] hid-multitouch 0003:18D1:503C.0009: input,hidraw2: USB HID v1.00 Device [Google Inc. Hammer] on usb-11200000.xhci-1.1/input2
[124439.304051] usb 1-1.1: USB disconnect, device number 8
[124449.217243] usb 1-1.1: new full-speed USB device number 9 using xhci-mtk
[124449.295293] usb 1-1.1: New USB device found, idVendor=18d1, idProduct=503c, bcdDevice= 1.00
[124449.295312] usb 1-1.1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[124449.295318] usb 1-1.1: Product: Hammer
[124449.295324] usb 1-1.1: Manufacturer: Google Inc.
[124449.295329] usb 1-1.1: SerialNumber: 2d002d001457415434393720
[124449.616087] usb 1-1.1: USB disconnect, device number 9
[124449.794046] usb 1-1.1: new full-speed USB device number 10 using xhci-mtk
[124449.871756] usb 1-1.1: New USB device found, idVendor=18d1, idProduct=503c, bcdDevice= 1.00
[124449.871777] usb 1-1.1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[124449.871784] usb 1-1.1: Product: Hammer
[124449.871791] usb 1-1.1: Manufacturer: Google Inc.
[124449.871797] usb 1-1.1: SerialNumber: 2d002d001457415434393720
[124449.877315] input: Google Inc. Hammer as /devices/platform/soc/11201000.usb/11200000.xhci/usb1/1-1/1-1.1/1-1.1:1.0/0003:18D1:503C.000A/input/input17
[124449.929737] hammer 0003:18D1:503C.000A: input,hidraw1: USB HID v1.00 Keyboard [Google Inc. Hammer] on usb-11200000.xhci-1.1/input0
[124449.929869] hammer 0003:18D1:503C.000A: Unable to read base folded state: -32 (expected 10)
[124449.934798] input: Google Inc. Hammer as /devices/platform/soc/11201000.usb/11200000.xhci/usb1/1-1/1-1.1/1-1.1:1.2/0003:18D1:503C.000B/input/input18
[124449.987613] hid-multitouch 0003:18D1:503C.000B: input,hidraw2: USB HID v1.00 Device [Google Inc. Hammer] on usb-11200000.xhci-1.1/input2
[124564.581535] low_mem_check: 6 callbacks suppressed
[124564.581542] entering low_mem (avail RAM = 206808 kB, avail swap 782212 kB, avail file 0 kB, anon mem: 1514064 kB)
# 
```
## ```lshw``` output (Inside Crostini)
```
tysonkey@penguin:~$ sudo lshw 
penguin                     
    description: Computer
    width: 64 bits
    capabilities: smp cp15_barrier setend swp tagged_addr_disabled
  *-core
       description: Motherboard
       physical id: 0
     *-cpu:0
          description: CPU
          product: cpu
          physical id: 0
          bus info: cpu@0
          capabilities: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
     *-cpu:1
          description: CPU
          product: cpu
          physical id: 1
          bus info: cpu@1
          capabilities: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
     *-cpu:2
          description: CPU
          product: cpu
          physical id: 2
          bus info: cpu@2
          capabilities: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
     *-cpu:3
          description: CPU
          product: cpu
          physical id: 3
          bus info: cpu@3
          capabilities: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
     *-cpu:4
          description: CPU
          product: cpu
          physical id: 4
          bus info: cpu@4
          capabilities: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
     *-cpu:5
          description: CPU
          product: cpu
          physical id: 5
          bus info: cpu@5
          capabilities: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
     *-cpu:6
          description: CPU
          product: cpu
          physical id: 6
          bus info: cpu@6
          capabilities: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
     *-cpu:7
          description: CPU
          product: cpu
          physical id: 7
          bus info: cpu@7
          capabilities: fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
     *-memory
          description: System memory
          physical id: 8
          size: 2782MiB
     *-pci
          description: Host bridge
          product: 440FX - 82441FX PMC [Natoma]
          vendor: Intel Corporation
          physical id: 100
          bus info: pci@0000:00:00.0
          version: 00
          width: 32 bits
          clock: 33MHz
        *-generic:0
             description: Unassigned class
             product: Virtio console
             vendor: Red Hat, Inc
             physical id: 1
             bus info: pci@0000:00:01.0
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: bus_master cap_list
             configuration: driver=virtio-pci latency=0
             resources: irq:9 memory:1010000-1017fff
           *-virtio0 UNCLAIMED
                description: Virtual I/O device
                physical id: 0
                bus info: virtio@0
                configuration: driver=virtio_console
        *-generic:1
             description: Unassigned class
             product: Virtio block device
             vendor: Red Hat, Inc
             physical id: 2
             bus info: pci@0000:00:02.0
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: bus_master cap_list
             configuration: driver=virtio-pci latency=0
             resources: irq:10 memory:1018000-101ffff
           *-virtio1
                description: Virtual I/O device
                physical id: 0
                bus info: virtio@1
                logical name: vda
                configuration: driver=virtio_blk
        *-generic:2
             description: Unassigned class
             product: Virtio block device
             vendor: Red Hat, Inc
             physical id: 3
             bus info: pci@0000:00:03.0
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: bus_master cap_list
             configuration: driver=virtio-pci latency=0
             resources: irq:11 memory:1020000-1027fff
           *-virtio2
                description: Virtual I/O device
                physical id: 0
                bus info: virtio@2
                logical name: vdb
                configuration: driver=virtio_blk
        *-generic:3
             description: Unassigned class
             product: Virtio block device
             vendor: Red Hat, Inc
             physical id: 4
             bus info: pci@0000:00:04.0
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: bus_master cap_list
             configuration: driver=virtio-pci latency=0
             resources: irq:12 memory:1028000-102ffff
           *-virtio3
                description: Virtual I/O device
                physical id: 0
                bus info: virtio@3
                logical name: vdc
                configuration: driver=virtio_blk
        *-generic:4
             description: Unassigned class
             product: Virtio RNG
             vendor: Red Hat, Inc
             physical id: 5
             bus info: pci@0000:00:05.0
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: bus_master cap_list
             configuration: driver=virtio-pci latency=0
             resources: irq:13 memory:1030000-1037fff
           *-virtio4 UNCLAIMED
                description: Virtual I/O device
                physical id: 0
                bus info: virtio@4
        *-generic:5
             description: Unassigned class
             product: Virtio memory balloon
             vendor: Red Hat, Inc
             physical id: 6
             bus info: pci@0000:00:06.0
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: bus_master cap_list
             configuration: driver=virtio-pci latency=0
             resources: irq:14 memory:1038000-103ffff
           *-virtio5 UNCLAIMED
                description: Virtual I/O device
                physical id: 0
                bus info: virtio@5
                configuration: driver=virtio_balloon
        *-generic:6
             description: Unassigned class
             product: Virtio network device
             vendor: Red Hat, Inc
             physical id: 7
             bus info: pci@0000:00:07.0
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: bus_master cap_list
             configuration: driver=virtio-pci latency=0
             resources: irq:15 memory:1040000-1047fff
           *-virtio6 UNCLAIMED
                description: Virtual I/O device
                physical id: 0
                bus info: virtio@6
                configuration: driver=virtio_net
        *-generic:7
             description: Unassigned class
             product: Red Hat, Inc
             vendor: Red Hat, Inc
             physical id: 8
             bus info: pci@0000:00:08.0
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: bus_master cap_list
             configuration: driver=virtio-pci latency=0
             resources: irq:16 memory:1048000-104ffff
           *-virtio7 UNCLAIMED
                description: Virtual I/O device
                physical id: 0
                bus info: virtio@7
                configuration: driver=virtio_wl
        *-generic:8
             description: Unassigned class
             product: Red Hat, Inc
             vendor: Red Hat, Inc
             physical id: 9
             bus info: pci@0000:00:09.0
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: bus_master cap_list
             configuration: driver=virtio-pci latency=0
             resources: irq:17 memory:1050000-1057fff
           *-virtio8 UNCLAIMED
                description: Virtual I/O device
                physical id: 0
                bus info: virtio@8
                configuration: driver=vmw_vsock_virtio_transport
        *-multimedia
             description: Audio device
             product: 82801AA AC'97 Audio Controller
             vendor: Intel Corporation
             physical id: a
             bus info: pci@0000:00:0a.0
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: bus_master
             configuration: driver=snd_intel8x0 latency=0
             resources: irq:19 memory:1058000-10580ff memory:1059000-10593ff
        *-usb
             description: USB controller
             product: FL1000G USB 3.0 Host Controller
             vendor: Fresco Logic
             physical id: b
             bus info: pci@0000:00:0b.0
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: xhci bus_master
             configuration: driver=xhci_hcd latency=0
             resources: irq:18 memory:1060000-106ffff
  *-network
       description: Ethernet interface
       physical id: 1
       logical name: eth0
       serial: 00:16:3e:92:a8:5b
       size: 10Gbit/s
       capabilities: ethernet physical
       configuration: autonegotiation=off broadcast=yes driver=veth driverversion=1.0 duplex=full ip=100.115.92.194 link=yes multicast=yes port=twisted pair speed=10Gbit/s
```
## ```glxinfo``` output (Inside Crostini)
```
tysonkey@penguin:~$ glxinfo 
name of display: :0
display: :0  screen: 0
direct rendering: Yes
server glx vendor string: SGI
server glx version string: 1.4
server glx extensions:
    GLX_ARB_context_flush_control, GLX_ARB_create_context, 
    GLX_ARB_create_context_no_error, GLX_ARB_create_context_profile, 
    GLX_ARB_fbconfig_float, GLX_ARB_framebuffer_sRGB, GLX_ARB_multisample, 
    GLX_EXT_create_context_es2_profile, GLX_EXT_create_context_es_profile, 
    GLX_EXT_fbconfig_packed_float, GLX_EXT_framebuffer_sRGB, 
    GLX_EXT_import_context, GLX_EXT_libglvnd, GLX_EXT_no_config_context, 
    GLX_EXT_texture_from_pixmap, GLX_EXT_visual_info, GLX_EXT_visual_rating, 
    GLX_MESA_copy_sub_buffer, GLX_OML_swap_method, GLX_SGIS_multisample, 
    GLX_SGIX_fbconfig, GLX_SGIX_pbuffer, GLX_SGIX_visual_select_group, 
    GLX_SGI_make_current_read
client glx vendor string: Mesa Project and SGI
client glx version string: 1.4
client glx extensions:
    GLX_ARB_context_flush_control, GLX_ARB_create_context, 
    GLX_ARB_create_context_no_error, GLX_ARB_create_context_profile, 
    GLX_ARB_create_context_robustness, GLX_ARB_fbconfig_float, 
    GLX_ARB_framebuffer_sRGB, GLX_ARB_get_proc_address, GLX_ARB_multisample, 
    GLX_EXT_buffer_age, GLX_EXT_create_context_es2_profile, 
    GLX_EXT_create_context_es_profile, GLX_EXT_fbconfig_packed_float, 
    GLX_EXT_framebuffer_sRGB, GLX_EXT_import_context, 
    GLX_EXT_texture_from_pixmap, GLX_EXT_visual_info, GLX_EXT_visual_rating, 
    GLX_INTEL_swap_event, GLX_MESA_copy_sub_buffer, 
    GLX_MESA_multithread_makecurrent, GLX_MESA_query_renderer, 
    GLX_MESA_swap_control, GLX_OML_swap_method, GLX_OML_sync_control, 
    GLX_SGIS_multisample, GLX_SGIX_fbconfig, GLX_SGIX_pbuffer, 
    GLX_SGIX_visual_select_group, GLX_SGI_make_current_read, 
    GLX_SGI_swap_control, GLX_SGI_video_sync
GLX version: 1.4
GLX extensions:
    GLX_ARB_context_flush_control, GLX_ARB_create_context, 
    GLX_ARB_create_context_profile, GLX_ARB_fbconfig_float, 
    GLX_ARB_framebuffer_sRGB, GLX_ARB_get_proc_address, GLX_ARB_multisample, 
    GLX_EXT_create_context_es2_profile, GLX_EXT_create_context_es_profile, 
    GLX_EXT_fbconfig_packed_float, GLX_EXT_framebuffer_sRGB, 
    GLX_EXT_import_context, GLX_EXT_texture_from_pixmap, GLX_EXT_visual_info, 
    GLX_EXT_visual_rating, GLX_MESA_copy_sub_buffer, GLX_MESA_query_renderer, 
    GLX_OML_swap_method, GLX_SGIS_multisample, GLX_SGIX_fbconfig, 
    GLX_SGIX_pbuffer, GLX_SGIX_visual_select_group, GLX_SGI_make_current_read
Extended renderer info (GLX_MESA_query_renderer):
    Vendor: VMware, Inc. (0xffffffff)
    Device: llvmpipe (LLVM 7.0, 128 bits) (0xffffffff)
    Version: 19.2.8
    Accelerated: no
    Video memory: 2782MB
    Unified memory: no
    Preferred profile: core (0x1)
    Max core profile version: 3.3
    Max compat profile version: 3.1
    Max GLES1 profile version: 1.1
    Max GLES[23] profile version: 3.0
OpenGL vendor string: VMware, Inc.
OpenGL renderer string: llvmpipe (LLVM 7.0, 128 bits)
OpenGL core profile version string: 3.3 (Core Profile) Mesa 19.2.8
OpenGL core profile shading language version string: 3.30
OpenGL core profile context flags: (none)
OpenGL core profile profile mask: core profile
OpenGL core profile extensions:
    GL_AMD_conservative_depth, GL_AMD_draw_buffers_blend, 
    GL_AMD_gpu_shader_int64, GL_AMD_multi_draw_indirect, 
    GL_AMD_seamless_cubemap_per_texture, GL_AMD_shader_stencil_export, 
    GL_AMD_shader_trinary_minmax, GL_AMD_texture_texture4, 
    GL_AMD_vertex_shader_layer, GL_AMD_vertex_shader_viewport_index, 
    GL_ANGLE_texture_compression_dxt3, GL_ANGLE_texture_compression_dxt5, 
    GL_ARB_ES2_compatibility, GL_ARB_ES3_compatibility, 
    GL_ARB_arrays_of_arrays, GL_ARB_base_instance, GL_ARB_blend_func_extended, 
    GL_ARB_buffer_storage, GL_ARB_clear_buffer_object, GL_ARB_clear_texture, 
    GL_ARB_clip_control, GL_ARB_compressed_texture_pixel_storage, 
    GL_ARB_conditional_render_inverted, GL_ARB_conservative_depth, 
    GL_ARB_copy_buffer, GL_ARB_copy_image, GL_ARB_cull_distance, 
    GL_ARB_debug_output, GL_ARB_depth_buffer_float, GL_ARB_depth_clamp, 
    GL_ARB_direct_state_access, GL_ARB_draw_buffers, 
    GL_ARB_draw_buffers_blend, GL_ARB_draw_elements_base_vertex, 
    GL_ARB_draw_indirect, GL_ARB_draw_instanced, GL_ARB_enhanced_layouts, 
    GL_ARB_explicit_attrib_location, GL_ARB_explicit_uniform_location, 
    GL_ARB_fragment_coord_conventions, GL_ARB_fragment_layer_viewport, 
    GL_ARB_fragment_shader, GL_ARB_framebuffer_object, 
    GL_ARB_framebuffer_sRGB, GL_ARB_get_program_binary, 
    GL_ARB_get_texture_sub_image, GL_ARB_gpu_shader_fp64, 
    GL_ARB_gpu_shader_int64, GL_ARB_half_float_pixel, 
    GL_ARB_half_float_vertex, GL_ARB_instanced_arrays, 
    GL_ARB_internalformat_query, GL_ARB_internalformat_query2, 
    GL_ARB_invalidate_subdata, GL_ARB_map_buffer_alignment, 
    GL_ARB_map_buffer_range, GL_ARB_multi_bind, GL_ARB_multi_draw_indirect, 
    GL_ARB_occlusion_query2, GL_ARB_parallel_shader_compile, 
    GL_ARB_pipeline_statistics_query, GL_ARB_pixel_buffer_object, 
    GL_ARB_point_sprite, GL_ARB_polygon_offset_clamp, 
    GL_ARB_program_interface_query, GL_ARB_provoking_vertex, 
    GL_ARB_robustness, GL_ARB_sampler_objects, GL_ARB_seamless_cube_map, 
    GL_ARB_seamless_cubemap_per_texture, GL_ARB_separate_shader_objects, 
    GL_ARB_shader_atomic_counter_ops, GL_ARB_shader_atomic_counters, 
    GL_ARB_shader_bit_encoding, GL_ARB_shader_objects, 
    GL_ARB_shader_stencil_export, GL_ARB_shader_storage_buffer_object, 
    GL_ARB_shader_subroutine, GL_ARB_shader_texture_lod, 
    GL_ARB_shading_language_420pack, GL_ARB_shading_language_packing, 
    GL_ARB_stencil_texturing, GL_ARB_sync, GL_ARB_texture_buffer_object, 
    GL_ARB_texture_buffer_object_rgb32, GL_ARB_texture_buffer_range, 
    GL_ARB_texture_compression_bptc, GL_ARB_texture_compression_rgtc, 
    GL_ARB_texture_cube_map_array, GL_ARB_texture_float, 
    GL_ARB_texture_gather, GL_ARB_texture_mirror_clamp_to_edge, 
    GL_ARB_texture_multisample, GL_ARB_texture_non_power_of_two, 
    GL_ARB_texture_query_levels, GL_ARB_texture_query_lod, 
    GL_ARB_texture_rectangle, GL_ARB_texture_rg, GL_ARB_texture_rgb10_a2ui, 
    GL_ARB_texture_stencil8, GL_ARB_texture_storage, 
    GL_ARB_texture_storage_multisample, GL_ARB_texture_swizzle, 
    GL_ARB_texture_view, GL_ARB_timer_query, GL_ARB_transform_feedback2, 
    GL_ARB_transform_feedback3, GL_ARB_transform_feedback_instanced, 
    GL_ARB_transform_feedback_overflow_query, GL_ARB_uniform_buffer_object, 
    GL_ARB_vertex_array_bgra, GL_ARB_vertex_array_object, 
    GL_ARB_vertex_attrib_64bit, GL_ARB_vertex_attrib_binding, 
    GL_ARB_vertex_buffer_object, GL_ARB_vertex_shader, 
    GL_ARB_vertex_type_10f_11f_11f_rev, GL_ARB_vertex_type_2_10_10_10_rev, 
    GL_ARB_viewport_array, GL_ATI_blend_equation_separate, 
    GL_ATI_texture_float, GL_ATI_texture_mirror_once, GL_EXT_abgr, 
    GL_EXT_blend_equation_separate, GL_EXT_draw_buffers2, 
    GL_EXT_draw_instanced, GL_EXT_framebuffer_blit, 
    GL_EXT_framebuffer_multisample, GL_EXT_framebuffer_multisample_blit_scaled, 
    GL_EXT_framebuffer_object, GL_EXT_framebuffer_sRGB, 
    GL_EXT_packed_depth_stencil, GL_EXT_packed_float, 
    GL_EXT_pixel_buffer_object, GL_EXT_polygon_offset_clamp, 
    GL_EXT_provoking_vertex, GL_EXT_shader_integer_mix, GL_EXT_texture_array, 
    GL_EXT_texture_compression_dxt1, GL_EXT_texture_compression_rgtc, 
    GL_EXT_texture_compression_s3tc, GL_EXT_texture_integer, 
    GL_EXT_texture_mirror_clamp, GL_EXT_texture_sRGB, GL_EXT_texture_sRGB_R8, 
    GL_EXT_texture_sRGB_decode, GL_EXT_texture_shared_exponent, 
    GL_EXT_texture_snorm, GL_EXT_texture_swizzle, GL_EXT_timer_query, 
    GL_EXT_transform_feedback, GL_EXT_vertex_array_bgra, 
    GL_EXT_vertex_attrib_64bit, GL_IBM_multimode_draw_arrays, 
    GL_KHR_context_flush_control, GL_KHR_debug, GL_KHR_no_error, 
    GL_KHR_parallel_shader_compile, GL_KHR_texture_compression_astc_ldr, 
    GL_KHR_texture_compression_astc_sliced_3d, GL_MESA_pack_invert, 
    GL_MESA_shader_integer_functions, GL_MESA_texture_signed_rgba, 
    GL_MESA_ycbcr_texture, GL_NV_conditional_render, GL_NV_depth_clamp, 
    GL_NV_packed_depth_stencil, GL_OES_EGL_image, GL_S3_s3tc

OpenGL version string: 3.1 Mesa 19.2.8
OpenGL shading language version string: 1.40
OpenGL context flags: (none)
OpenGL extensions:
    GL_AMD_conservative_depth, GL_AMD_draw_buffers_blend, 
    GL_AMD_multi_draw_indirect, GL_AMD_seamless_cubemap_per_texture, 
    GL_AMD_shader_stencil_export, GL_AMD_shader_trinary_minmax, 
    GL_AMD_texture_texture4, GL_ANGLE_texture_compression_dxt3, 
    GL_ANGLE_texture_compression_dxt5, GL_APPLE_packed_pixels, 
    GL_ARB_ES2_compatibility, GL_ARB_ES3_compatibility, 
    GL_ARB_arrays_of_arrays, GL_ARB_base_instance, GL_ARB_blend_func_extended, 
    GL_ARB_buffer_storage, GL_ARB_clear_buffer_object, GL_ARB_clear_texture, 
    GL_ARB_clip_control, GL_ARB_color_buffer_float, GL_ARB_compatibility, 
    GL_ARB_compressed_texture_pixel_storage, 
    GL_ARB_conditional_render_inverted, GL_ARB_conservative_depth, 
    GL_ARB_copy_buffer, GL_ARB_copy_image, GL_ARB_cull_distance, 
    GL_ARB_debug_output, GL_ARB_depth_buffer_float, GL_ARB_depth_clamp, 
    GL_ARB_depth_texture, GL_ARB_direct_state_access, GL_ARB_draw_buffers, 
    GL_ARB_draw_buffers_blend, GL_ARB_draw_elements_base_vertex, 
    GL_ARB_draw_indirect, GL_ARB_draw_instanced, GL_ARB_enhanced_layouts, 
    GL_ARB_explicit_attrib_location, GL_ARB_explicit_uniform_location, 
    GL_ARB_fragment_coord_conventions, GL_ARB_fragment_layer_viewport, 
    GL_ARB_fragment_program, GL_ARB_fragment_program_shadow, 
    GL_ARB_fragment_shader, GL_ARB_framebuffer_object, 
    GL_ARB_framebuffer_sRGB, GL_ARB_get_program_binary, 
    GL_ARB_get_texture_sub_image, GL_ARB_half_float_pixel, 
    GL_ARB_half_float_vertex, GL_ARB_instanced_arrays, 
    GL_ARB_internalformat_query, GL_ARB_internalformat_query2, 
    GL_ARB_invalidate_subdata, GL_ARB_map_buffer_alignment, 
    GL_ARB_map_buffer_range, GL_ARB_multi_bind, GL_ARB_multi_draw_indirect, 
    GL_ARB_multisample, GL_ARB_multitexture, GL_ARB_occlusion_query, 
    GL_ARB_occlusion_query2, GL_ARB_parallel_shader_compile, 
    GL_ARB_pipeline_statistics_query, GL_ARB_pixel_buffer_object, 
    GL_ARB_point_parameters, GL_ARB_point_sprite, GL_ARB_polygon_offset_clamp, 
    GL_ARB_program_interface_query, GL_ARB_provoking_vertex, 
    GL_ARB_robustness, GL_ARB_sampler_objects, GL_ARB_seamless_cube_map, 
    GL_ARB_seamless_cubemap_per_texture, GL_ARB_separate_shader_objects, 
    GL_ARB_shader_atomic_counter_ops, GL_ARB_shader_atomic_counters, 
    GL_ARB_shader_bit_encoding, GL_ARB_shader_objects, 
    GL_ARB_shader_stencil_export, GL_ARB_shader_storage_buffer_object, 
    GL_ARB_shader_subroutine, GL_ARB_shader_texture_lod, 
    GL_ARB_shading_language_100, GL_ARB_shading_language_420pack, 
    GL_ARB_shading_language_packing, GL_ARB_shadow, GL_ARB_stencil_texturing, 
    GL_ARB_sync, GL_ARB_texture_border_clamp, GL_ARB_texture_buffer_object, 
    GL_ARB_texture_buffer_object_rgb32, GL_ARB_texture_buffer_range, 
    GL_ARB_texture_compression, GL_ARB_texture_compression_bptc, 
    GL_ARB_texture_compression_rgtc, GL_ARB_texture_cube_map, 
    GL_ARB_texture_cube_map_array, GL_ARB_texture_env_add, 
    GL_ARB_texture_env_combine, GL_ARB_texture_env_crossbar, 
    GL_ARB_texture_env_dot3, GL_ARB_texture_float, GL_ARB_texture_gather, 
    GL_ARB_texture_mirror_clamp_to_edge, GL_ARB_texture_mirrored_repeat, 
    GL_ARB_texture_multisample, GL_ARB_texture_non_power_of_two, 
    GL_ARB_texture_query_levels, GL_ARB_texture_query_lod, 
    GL_ARB_texture_rectangle, GL_ARB_texture_rg, GL_ARB_texture_rgb10_a2ui, 
    GL_ARB_texture_stencil8, GL_ARB_texture_storage, 
    GL_ARB_texture_storage_multisample, GL_ARB_texture_swizzle, 
    GL_ARB_texture_view, GL_ARB_timer_query, GL_ARB_transform_feedback2, 
    GL_ARB_transform_feedback3, GL_ARB_transform_feedback_instanced, 
    GL_ARB_transform_feedback_overflow_query, GL_ARB_transpose_matrix, 
    GL_ARB_uniform_buffer_object, GL_ARB_vertex_array_bgra, 
    GL_ARB_vertex_array_object, GL_ARB_vertex_attrib_binding, 
    GL_ARB_vertex_buffer_object, GL_ARB_vertex_program, GL_ARB_vertex_shader, 
    GL_ARB_vertex_type_10f_11f_11f_rev, GL_ARB_vertex_type_2_10_10_10_rev, 
    GL_ARB_viewport_array, GL_ARB_window_pos, GL_ATI_blend_equation_separate, 
    GL_ATI_draw_buffers, GL_ATI_fragment_shader, GL_ATI_separate_stencil, 
    GL_ATI_texture_compression_3dc, GL_ATI_texture_env_combine3, 
    GL_ATI_texture_float, GL_ATI_texture_mirror_once, GL_EXT_abgr, 
    GL_EXT_bgra, GL_EXT_blend_color, GL_EXT_blend_equation_separate, 
    GL_EXT_blend_func_separate, GL_EXT_blend_minmax, GL_EXT_blend_subtract, 
    GL_EXT_compiled_vertex_array, GL_EXT_copy_texture, GL_EXT_draw_buffers2, 
    GL_EXT_draw_instanced, GL_EXT_draw_range_elements, GL_EXT_fog_coord, 
    GL_EXT_framebuffer_blit, GL_EXT_framebuffer_multisample, 
    GL_EXT_framebuffer_multisample_blit_scaled, GL_EXT_framebuffer_object, 
    GL_EXT_framebuffer_sRGB, GL_EXT_gpu_program_parameters, 
    GL_EXT_gpu_shader4, GL_EXT_multi_draw_arrays, GL_EXT_packed_depth_stencil, 
    GL_EXT_packed_float, GL_EXT_packed_pixels, GL_EXT_pixel_buffer_object, 
    GL_EXT_point_parameters, GL_EXT_polygon_offset_clamp, 
    GL_EXT_provoking_vertex, GL_EXT_rescale_normal, GL_EXT_secondary_color, 
    GL_EXT_separate_specular_color, GL_EXT_shader_integer_mix, 
    GL_EXT_shadow_funcs, GL_EXT_stencil_two_side, GL_EXT_stencil_wrap, 
    GL_EXT_subtexture, GL_EXT_texture, GL_EXT_texture3D, 
    GL_EXT_texture_array, GL_EXT_texture_buffer_object, 
    GL_EXT_texture_compression_dxt1, GL_EXT_texture_compression_latc, 
    GL_EXT_texture_compression_rgtc, GL_EXT_texture_compression_s3tc, 
    GL_EXT_texture_cube_map, GL_EXT_texture_edge_clamp, 
    GL_EXT_texture_env_add, GL_EXT_texture_env_combine, 
    GL_EXT_texture_env_dot3, GL_EXT_texture_integer, GL_EXT_texture_lod_bias, 
    GL_EXT_texture_mirror_clamp, GL_EXT_texture_object, 
    GL_EXT_texture_rectangle, GL_EXT_texture_sRGB, GL_EXT_texture_sRGB_R8, 
    GL_EXT_texture_sRGB_decode, GL_EXT_texture_shared_exponent, 
    GL_EXT_texture_snorm, GL_EXT_texture_swizzle, GL_EXT_timer_query, 
    GL_EXT_transform_feedback, GL_EXT_vertex_array, GL_EXT_vertex_array_bgra, 
    GL_IBM_multimode_draw_arrays, GL_IBM_rasterpos_clip, 
    GL_IBM_texture_mirrored_repeat, GL_INGR_blend_func_separate, 
    GL_KHR_context_flush_control, GL_KHR_debug, GL_KHR_no_error, 
    GL_KHR_parallel_shader_compile, GL_KHR_texture_compression_astc_ldr, 
    GL_KHR_texture_compression_astc_sliced_3d, GL_MESA_pack_invert, 
    GL_MESA_shader_integer_functions, GL_MESA_texture_signed_rgba, 
    GL_MESA_window_pos, GL_MESA_ycbcr_texture, GL_NV_blend_square, 
    GL_NV_conditional_render, GL_NV_depth_clamp, GL_NV_fog_distance, 
    GL_NV_light_max_exponent, GL_NV_packed_depth_stencil, 
    GL_NV_primitive_restart, GL_NV_texgen_reflection, 
    GL_NV_texture_env_combine4, GL_NV_texture_rectangle, GL_OES_EGL_image, 
    GL_OES_read_format, GL_S3_s3tc, GL_SGIS_generate_mipmap, 
    GL_SGIS_texture_border_clamp, GL_SGIS_texture_edge_clamp, 
    GL_SGIS_texture_lod, GL_SUN_multi_draw_arrays

OpenGL ES profile version string: OpenGL ES 3.0 Mesa 19.2.8
OpenGL ES profile shading language version string: OpenGL ES GLSL ES 3.00
OpenGL ES profile extensions:
    GL_ANGLE_texture_compression_dxt3, GL_ANGLE_texture_compression_dxt5, 
    GL_APPLE_texture_max_level, GL_EXT_base_instance, 
    GL_EXT_blend_func_extended, GL_EXT_blend_minmax, GL_EXT_clip_control, 
    GL_EXT_clip_cull_distance, GL_EXT_color_buffer_float, 
    GL_EXT_compressed_ETC1_RGB8_sub_texture, GL_EXT_copy_image, 
    GL_EXT_depth_clamp, GL_EXT_discard_framebuffer, 
    GL_EXT_disjoint_timer_query, GL_EXT_draw_buffers, 
    GL_EXT_draw_buffers_indexed, GL_EXT_draw_elements_base_vertex, 
    GL_EXT_float_blend, GL_EXT_frag_depth, GL_EXT_map_buffer_range, 
    GL_EXT_multi_draw_arrays, GL_EXT_occlusion_query_boolean, 
    GL_EXT_polygon_offset_clamp, GL_EXT_read_format_bgra, 
    GL_EXT_sRGB_write_control, GL_EXT_separate_shader_objects, 
    GL_EXT_shader_integer_mix, GL_EXT_texture_border_clamp, 
    GL_EXT_texture_compression_bptc, GL_EXT_texture_compression_dxt1, 
    GL_EXT_texture_compression_rgtc, GL_EXT_texture_compression_s3tc, 
    GL_EXT_texture_compression_s3tc_srgb, GL_EXT_texture_format_BGRA8888, 
    GL_EXT_texture_query_lod, GL_EXT_texture_rg, GL_EXT_texture_sRGB_R8, 
    GL_EXT_texture_sRGB_decode, GL_EXT_texture_type_2_10_10_10_REV, 
    GL_EXT_unpack_subimage, GL_KHR_context_flush_control, GL_KHR_debug, 
    GL_KHR_no_error, GL_KHR_parallel_shader_compile, 
    GL_KHR_texture_compression_astc_ldr, 
    GL_KHR_texture_compression_astc_sliced_3d, 
    GL_MESA_shader_integer_functions, GL_NV_conditional_render, 
    GL_NV_draw_buffers, GL_NV_fbo_color_attachments, GL_NV_read_buffer, 
    GL_NV_read_depth, GL_NV_read_depth_stencil, GL_NV_read_stencil, 
    GL_OES_EGL_image, GL_OES_EGL_image_external, 
    GL_OES_EGL_image_external_essl3, GL_OES_EGL_sync, 
    GL_OES_compressed_ETC1_RGB8_texture, GL_OES_copy_image, GL_OES_depth24, 
    GL_OES_depth_texture, GL_OES_depth_texture_cube_map, 
    GL_OES_draw_buffers_indexed, GL_OES_draw_elements_base_vertex, 
    GL_OES_element_index_uint, GL_OES_fbo_render_mipmap, 
    GL_OES_get_program_binary, GL_OES_mapbuffer, GL_OES_packed_depth_stencil, 
    GL_OES_required_internalformat, GL_OES_rgb8_rgba8, 
    GL_OES_standard_derivatives, GL_OES_stencil8, GL_OES_surfaceless_context, 
    GL_OES_texture_3D, GL_OES_texture_border_clamp, GL_OES_texture_float, 
    GL_OES_texture_float_linear, GL_OES_texture_half_float, 
    GL_OES_texture_half_float_linear, GL_OES_texture_npot, 
    GL_OES_texture_stencil8, GL_OES_vertex_array_object, 
    GL_OES_vertex_half_float

270 GLX Visuals
    visual  x   bf lv rg d st  colorbuffer  sr ax dp st accumbuffer  ms  cav
  id dep cl sp  sz l  ci b ro  r  g  b  a F gb bf th cl  r  g  b  a ns b eat
----------------------------------------------------------------------------
0x023 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8  0  0  0  0  0 0 None
0x024 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8  0  0  0  0  0 0 None
0x38e 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0  0  0  0  0  0  0  0 0 None
0x38f 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0  0  0 16 16 16 16  0 0 Slow
0x390 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0  0  0  0  0  0 0 None
0x391 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0 16 16 16 16  0 0 Slow
0x392 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0  0  0  0  0  0 0 None
0x393 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0 16 16 16 16  0 0 Slow
0x394 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0 16  0  0  0  0  0  0 0 None
0x395 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0 16  0 16 16 16 16  0 0 Slow
0x396 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0  0  0  0  0  0 0 None
0x397 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0 16 16 16 16  0 0 Slow
0x398 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0  0  0  0  0  0 0 None
0x399 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0 16 16 16 16  0 0 Slow
0x39a 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0 24  0  0  0  0  0  0 0 None
0x39b 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0 24  0 16 16 16 16  0 0 Slow
0x39c 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0  0  0  0  0  0 0 None
0x39d 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0 16 16 16 16  0 0 Slow
0x39e 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0  0  0  0  0  0 0 None
0x39f 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0 16 16 16 16  0 0 Slow
0x3a0 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0 24  8  0  0  0  0  0 0 None
0x3a1 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0 24  8 16 16 16 16  0 0 Slow
0x3a2 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8 16 16 16 16  0 0 Slow
0x3a3 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8  0  0  0  0  0 0 None
0x3a4 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8 16 16 16 16  0 0 Slow
0x3a5 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0 32  0  0  0  0  0  0 0 None
0x3a6 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0 32  0 16 16 16 16  0 0 Slow
0x3a7 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0  0  0  0  0  0 0 None
0x3a8 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0 16 16 16 16  0 0 Slow
0x3a9 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0  0  0  0  0  0 0 None
0x3aa 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0 16 16 16 16  0 0 Slow
0x3ba 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0  0  0  0  0  0  0  0 0 None
0x3bb 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x3bc 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0  0  0  0  0  0  0  0 0 None
0x3bd 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x3be 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0  0  0  0  0  0  0  0 0 None
0x3bf 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x3c0 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0 16  0  0  0  0  0  0 0 None
0x3c1 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x3c2 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 16  0  0  0  0  0  0 0 None
0x3c3 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x3c4 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 16  0  0  0  0  0  0 0 None
0x3c5 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x3c6 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0 24  0  0  0  0  0  0 0 None
0x3c7 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x3c8 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 24  0  0  0  0  0  0 0 None
0x3c9 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x3ca 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 24  0  0  0  0  0  0 0 None
0x3cb 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x3cc 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0 24  8  0  0  0  0  0 0 None
0x3cd 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x3ce 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 24  8  0  0  0  0  0 0 None
0x3cf 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x3d0 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 24  8  0  0  0  0  0 0 None
0x3d1 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x3d2 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0 32  0  0  0  0  0  0 0 None
0x3d3 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x3d4 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 32  0  0  0  0  0  0 0 None
0x3d5 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x3d6 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 32  0  0  0  0  0  0 0 None
0x3d7 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x3e7 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0  0  0  0  0  0  0  0 0 None
0x3e8 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0  0  0 16 16 16 16  0 0 Slow
0x3e9 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0  0  0  0  0  0 0 None
0x3ea 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0 16 16 16 16  0 0 Slow
0x3eb 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0  0  0  0  0  0 0 None
0x3ec 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0 16 16 16 16  0 0 Slow
0x3ed 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0 16  0  0  0  0  0  0 0 None
0x3ee 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0 16  0 16 16 16 16  0 0 Slow
0x3ef 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0  0  0  0  0  0 0 None
0x3f0 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0 16 16 16 16  0 0 Slow
0x3f1 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0  0  0  0  0  0 0 None
0x3f2 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0 16 16 16 16  0 0 Slow
0x3f3 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0 24  0  0  0  0  0  0 0 None
0x3f4 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0 24  0 16 16 16 16  0 0 Slow
0x3f5 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0  0  0  0  0  0 0 None
0x3f6 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0 16 16 16 16  0 0 Slow
0x3f7 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0  0  0  0  0  0 0 None
0x3f8 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0 16 16 16 16  0 0 Slow
0x3f9 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0 24  8  0  0  0  0  0 0 None
0x3fa 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0 24  8 16 16 16 16  0 0 Slow
0x3fb 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8  0  0  0  0  0 0 None
0x3fc 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8 16 16 16 16  0 0 Slow
0x3fd 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8  0  0  0  0  0 0 None
0x3fe 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8 16 16 16 16  0 0 Slow
0x3ff 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0 32  0  0  0  0  0  0 0 None
0x400 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0 32  0 16 16 16 16  0 0 Slow
0x401 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0  0  0  0  0  0 0 None
0x402 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0 16 16 16 16  0 0 Slow
0x403 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0  0  0  0  0  0 0 None
0x404 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0 16 16 16 16  0 0 Slow
0x414 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0  0  0  0  0  0  0  0 0 None
0x415 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0  0  0 16 16 16  0  0 0 Slow
0x416 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0  0  0  0  0  0  0  0 0 None
0x417 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0  0  0 16 16 16  0  0 0 Slow
0x418 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0  0  0  0  0  0  0  0 0 None
0x419 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0  0  0 16 16 16  0  0 0 Slow
0x41a 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0 16  0  0  0  0  0  0 0 None
0x41b 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0 16  0 16 16 16  0  0 0 Slow
0x41c 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 16  0  0  0  0  0  0 0 None
0x41d 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 16  0 16 16 16  0  0 0 Slow
0x41e 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 16  0  0  0  0  0  0 0 None
0x41f 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 16  0 16 16 16  0  0 0 Slow
0x420 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0 24  0  0  0  0  0  0 0 None
0x421 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0 24  0 16 16 16  0  0 0 Slow
0x422 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 24  0  0  0  0  0  0 0 None
0x423 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 24  0 16 16 16  0  0 0 Slow
0x424 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 24  0  0  0  0  0  0 0 None
0x425 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 24  0 16 16 16  0  0 0 Slow
0x426 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0 24  8  0  0  0  0  0 0 None
0x427 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0 24  8 16 16 16  0  0 0 Slow
0x428 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 24  8  0  0  0  0  0 0 None
0x429 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 24  8 16 16 16  0  0 0 Slow
0x42a 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 24  8  0  0  0  0  0 0 None
0x42b 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 24  8 16 16 16  0  0 0 Slow
0x42c 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0 32  0  0  0  0  0  0 0 None
0x42d 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0 32  0 16 16 16  0  0 0 Slow
0x42e 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 32  0  0  0  0  0  0 0 None
0x42f 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 32  0 16 16 16  0  0 0 Slow
0x430 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 32  0  0  0  0  0  0 0 None
0x431 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 32  0 16 16 16  0  0 0 Slow
0x441 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0  0  0  0  0  0  0  0 0 None
0x442 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0  0  0 16 16 16 16  0 0 Slow
0x443 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0  0  0  0  0  0 0 None
0x444 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0 16 16 16 16  0 0 Slow
0x445 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0  0  0  0  0  0 0 None
0x446 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0 16 16 16 16  0 0 Slow
0x447 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0 16  0  0  0  0  0  0 0 None
0x448 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0 16  0 16 16 16 16  0 0 Slow
0x449 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0  0  0  0  0  0 0 None
0x44a 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0 16 16 16 16  0 0 Slow
0x44b 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0  0  0  0  0  0 0 None
0x44c 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0 16 16 16 16  0 0 Slow
0x44d 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0 24  0  0  0  0  0  0 0 None
0x44e 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0 24  0 16 16 16 16  0 0 Slow
0x44f 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0  0  0  0  0  0 0 None
0x450 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0 16 16 16 16  0 0 Slow
0x451 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0  0  0  0  0  0 0 None
0x452 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0 16 16 16 16  0 0 Slow
0x453 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0 24  8  0  0  0  0  0 0 None
0x454 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0 24  8 16 16 16 16  0 0 Slow
0x455 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8 16 16 16 16  0 0 Slow
0x456 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8  0  0  0  0  0 0 None
0x457 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8 16 16 16 16  0 0 Slow
0x458 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0 32  0  0  0  0  0  0 0 None
0x459 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0 32  0 16 16 16 16  0 0 Slow
0x45a 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0  0  0  0  0  0 0 None
0x45b 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0 16 16 16 16  0 0 Slow
0x45c 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0  0  0  0  0  0 0 None
0x45d 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0 16 16 16 16  0 0 Slow
0x46d 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0  0  0  0  0  0  0  0 0 None
0x46e 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x46f 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0  0  0  0  0  0  0  0 0 None
0x470 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x471 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0  0  0  0  0  0  0  0 0 None
0x472 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x473 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0 16  0  0  0  0  0  0 0 None
0x474 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x475 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 16  0  0  0  0  0  0 0 None
0x476 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x477 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 16  0  0  0  0  0  0 0 None
0x478 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x479 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0 24  0  0  0  0  0  0 0 None
0x47a 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x47b 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 24  0  0  0  0  0  0 0 None
0x47c 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x47d 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 24  0  0  0  0  0  0 0 None
0x47e 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x47f 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0 24  8  0  0  0  0  0 0 None
0x480 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x481 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 24  8  0  0  0  0  0 0 None
0x482 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x483 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 24  8  0  0  0  0  0 0 None
0x484 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x485 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0 32  0  0  0  0  0  0 0 None
0x486 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x487 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 32  0  0  0  0  0  0 0 None
0x488 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x489 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 32  0  0  0  0  0  0 0 None
0x48a 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x49a 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0  0  0  0  0  0  0  0 0 None
0x49b 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0  0  0 16 16 16 16  0 0 Slow
0x49c 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0  0  0  0  0  0 0 None
0x49d 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0 16 16 16 16  0 0 Slow
0x49e 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0  0  0  0  0  0 0 None
0x49f 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0 16 16 16 16  0 0 Slow
0x4a0 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0 16  0  0  0  0  0  0 0 None
0x4a1 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0 16  0 16 16 16 16  0 0 Slow
0x4a2 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0  0  0  0  0  0 0 None
0x4a3 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0 16 16 16 16  0 0 Slow
0x4a4 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0  0  0  0  0  0 0 None
0x4a5 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0 16 16 16 16  0 0 Slow
0x4a6 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0 24  0  0  0  0  0  0 0 None
0x4a7 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0 24  0 16 16 16 16  0 0 Slow
0x4a8 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0  0  0  0  0  0 0 None
0x4a9 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0 16 16 16 16  0 0 Slow
0x4aa 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0  0  0  0  0  0 0 None
0x4ab 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0 16 16 16 16  0 0 Slow
0x4ac 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0 24  8  0  0  0  0  0 0 None
0x4ad 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0 24  8 16 16 16 16  0 0 Slow
0x4ae 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8  0  0  0  0  0 0 None
0x4af 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8 16 16 16 16  0 0 Slow
0x4b0 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8  0  0  0  0  0 0 None
0x4b1 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8 16 16 16 16  0 0 Slow
0x4b2 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0 32  0  0  0  0  0  0 0 None
0x4b3 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0 32  0 16 16 16 16  0 0 Slow
0x4b4 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0  0  0  0  0  0 0 None
0x4b5 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0 16 16 16 16  0 0 Slow
0x4b6 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0  0  0  0  0  0 0 None
0x4b7 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0 16 16 16 16  0 0 Slow
0x4c7 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0  0  0  0  0  0  0  0 0 None
0x4c8 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0  0  0 16 16 16  0  0 0 Slow
0x4c9 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0  0  0  0  0  0  0  0 0 None
0x4ca 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0  0  0 16 16 16  0  0 0 Slow
0x4cb 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0  0  0  0  0  0  0  0 0 None
0x4cc 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0  0  0 16 16 16  0  0 0 Slow
0x4cd 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0 16  0  0  0  0  0  0 0 None
0x4ce 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0 16  0 16 16 16  0  0 0 Slow
0x4cf 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 16  0  0  0  0  0  0 0 None
0x4d0 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 16  0 16 16 16  0  0 0 Slow
0x4d1 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 16  0  0  0  0  0  0 0 None
0x4d2 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 16  0 16 16 16  0  0 0 Slow
0x4d3 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0 24  0  0  0  0  0  0 0 None
0x4d4 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0 24  0 16 16 16  0  0 0 Slow
0x4d5 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 24  0  0  0  0  0  0 0 None
0x4d6 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 24  0 16 16 16  0  0 0 Slow
0x4d7 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 24  0  0  0  0  0  0 0 None
0x4d8 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 24  0 16 16 16  0  0 0 Slow
0x4d9 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0 24  8  0  0  0  0  0 0 None
0x4da 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0 24  8 16 16 16  0  0 0 Slow
0x4db 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 24  8  0  0  0  0  0 0 None
0x4dc 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 24  8 16 16 16  0  0 0 Slow
0x4dd 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 24  8  0  0  0  0  0 0 None
0x4de 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 24  8 16 16 16  0  0 0 Slow
0x4df 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0 32  0  0  0  0  0  0 0 None
0x4e0 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0 32  0 16 16 16  0  0 0 Slow
0x4e1 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 32  0  0  0  0  0  0 0 None
0x4e2 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 32  0 16 16 16  0  0 0 Slow
0x4e3 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 32  0  0  0  0  0  0 0 None
0x4e4 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 32  0 16 16 16  0  0 0 Slow
0x045 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8  0  0  0  0  0 0 None
0x4f4 32 tc  0  32  0 r  . .   8  8  8  8 .  .  0  0  0  0  0  0  0  0 0 None
0x4f5 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0  0  0  0  0  0 0 None
0x4f6 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0  0  0  0  0  0 0 None
0x4f7 32 tc  0  32  0 r  . .   8  8  8  8 .  .  0 16  0  0  0  0  0  0 0 None
0x4f8 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0  0  0  0  0  0 0 None
0x4f9 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0  0  0  0  0  0 0 None
0x4fa 32 tc  0  32  0 r  . .   8  8  8  8 .  .  0 24  0  0  0  0  0  0 0 None
0x4fb 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0  0  0  0  0  0 0 None
0x4fc 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0  0  0  0  0  0 0 None
0x4fd 32 tc  0  32  0 r  . .   8  8  8  8 .  .  0 24  8  0  0  0  0  0 0 None
0x4fe 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8  0  0  0  0  0 0 None
0x4ff 32 tc  0  32  0 r  . .   8  8  8  8 .  .  0 32  0  0  0  0  0  0 0 None
0x500 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0  0  0  0  0  0 0 None
0x501 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0  0  0  0  0  0 0 None
0x502 32 tc  0  32  0 r  . .   8  8  8  8 .  s  0  0  0  0  0  0  0  0 0 None
0x503 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0  0  0  0  0  0 0 None
0x504 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0  0  0  0  0  0 0 None
0x505 32 tc  0  32  0 r  . .   8  8  8  8 .  s  0 16  0  0  0  0  0  0 0 None
0x506 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0  0  0  0  0  0 0 None
0x507 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0  0  0  0  0  0 0 None
0x508 32 tc  0  32  0 r  . .   8  8  8  8 .  s  0 24  0  0  0  0  0  0 0 None
0x509 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0  0  0  0  0  0 0 None
0x50a 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0  0  0  0  0  0 0 None
0x50b 32 tc  0  32  0 r  . .   8  8  8  8 .  s  0 24  8  0  0  0  0  0 0 None
0x50c 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8  0  0  0  0  0 0 None
0x50d 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8  0  0  0  0  0 0 None
0x50e 32 tc  0  32  0 r  . .   8  8  8  8 .  s  0 32  0  0  0  0  0  0 0 None
0x50f 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0  0  0  0  0  0 0 None
0x510 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0  0  0  0  0  0 0 None

570 GLXFBConfigs:
    visual  x   bf lv rg d st  colorbuffer  sr ax dp st accumbuffer  ms  cav
  id dep cl sp  sz l  ci b ro  r  g  b  a F gb bf th cl  r  g  b  a ns b eat
----------------------------------------------------------------------------
0x046  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0  0  0  0  0  0  0  0 0 None
0x047  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0  0  0 16 16 16 16  0 0 Slow
0x048  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0  0  0  0  0  0  0  0 0 None
0x049  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0  0  0 16 16 16 16  0 0 Slow
0x04a  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0  0  0  0  0  0  0  0 0 None
0x04b  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0  0  0 16 16 16 16  0 0 Slow
0x04c  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0 16  0  0  0  0  0  0 0 None
0x04d  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0 16  0 16 16 16 16  0 0 Slow
0x04e  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 16  0  0  0  0  0  0 0 None
0x04f  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 16  0 16 16 16 16  0 0 Slow
0x050  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 16  0  0  0  0  0  0 0 None
0x051  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 16  0 16 16 16 16  0 0 Slow
0x052  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0 24  0  0  0  0  0  0 0 None
0x053  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0 24  0 16 16 16 16  0 0 Slow
0x054  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 24  0  0  0  0  0  0 0 None
0x055  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 24  0 16 16 16 16  0 0 Slow
0x056  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 24  0  0  0  0  0  0 0 None
0x057  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 24  0 16 16 16 16  0 0 Slow
0x058  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0 24  8  0  0  0  0  0 0 None
0x059  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0 24  8 16 16 16 16  0 0 Slow
0x05a  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 24  8  0  0  0  0  0 0 None
0x05b  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 24  8 16 16 16 16  0 0 Slow
0x05c  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 24  8  0  0  0  0  0 0 None
0x05d  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 24  8 16 16 16 16  0 0 Slow
0x05e  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0 32  0  0  0  0  0  0 0 None
0x05f  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0 32  0 16 16 16 16  0 0 Slow
0x060  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 32  0  0  0  0  0  0 0 None
0x061  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 32  0 16 16 16 16  0 0 Slow
0x062  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 32  0  0  0  0  0  0 0 None
0x063  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 32  0 16 16 16 16  0 0 Slow
0x073  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0  0  0  0  0  0  0  0 0 None
0x074  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x075  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0  0  0  0  0  0  0  0 0 None
0x076  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x077  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0  0  0  0  0  0  0  0 0 None
0x078  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x079  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0 16  0  0  0  0  0  0 0 None
0x07a  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x07b  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 16  0  0  0  0  0  0 0 None
0x07c  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x07d  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 16  0  0  0  0  0  0 0 None
0x07e  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x07f  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0 24  0  0  0  0  0  0 0 None
0x080  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x081  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 24  0  0  0  0  0  0 0 None
0x082  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x083  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 24  0  0  0  0  0  0 0 None
0x084  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x085  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0 24  8  0  0  0  0  0 0 None
0x086  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x087  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 24  8  0  0  0  0  0 0 None
0x088  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x089  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 24  8  0  0  0  0  0 0 None
0x08a  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x08b  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0 32  0  0  0  0  0  0 0 None
0x08c  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x08d  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 32  0  0  0  0  0  0 0 None
0x08e  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x08f  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 32  0  0  0  0  0  0 0 None
0x090  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x0a0  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0  0  0  0  0  0  0  0 0 None
0x0a1  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0  0  0 16 16 16 16  0 0 Slow
0x0a2  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0  0  0  0  0  0  0  0 0 None
0x0a3  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0  0  0 16 16 16 16  0 0 Slow
0x0a4  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0  0  0  0  0  0  0  0 0 None
0x0a5  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0  0  0 16 16 16 16  0 0 Slow
0x0a6  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0 16  0  0  0  0  0  0 0 None
0x0a7  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0 16  0 16 16 16 16  0 0 Slow
0x0a8  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 16  0  0  0  0  0  0 0 None
0x0a9  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 16  0 16 16 16 16  0 0 Slow
0x0aa  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 16  0  0  0  0  0  0 0 None
0x0ab  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 16  0 16 16 16 16  0 0 Slow
0x0ac  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0 24  0  0  0  0  0  0 0 None
0x0ad  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0 24  0 16 16 16 16  0 0 Slow
0x0ae  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 24  0  0  0  0  0  0 0 None
0x0af  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 24  0 16 16 16 16  0 0 Slow
0x0b0  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 24  0  0  0  0  0  0 0 None
0x0b1  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 24  0 16 16 16 16  0 0 Slow
0x0b2  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0 24  8  0  0  0  0  0 0 None
0x0b3  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0 24  8 16 16 16 16  0 0 Slow
0x0b4  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 24  8  0  0  0  0  0 0 None
0x0b5  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 24  8 16 16 16 16  0 0 Slow
0x0b6  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 24  8  0  0  0  0  0 0 None
0x0b7  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 24  8 16 16 16 16  0 0 Slow
0x0b8  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0 32  0  0  0  0  0  0 0 None
0x0b9  0 tc  0  32  0 r  . .  10 10 10  2 .  .  0 32  0 16 16 16 16  0 0 Slow
0x0ba  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 32  0  0  0  0  0  0 0 None
0x0bb  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 32  0 16 16 16 16  0 0 Slow
0x0bc  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 32  0  0  0  0  0  0 0 None
0x0bd  0 tc  0  32  0 r  y .  10 10 10  2 .  .  0 32  0 16 16 16 16  0 0 Slow
0x0cd  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0  0  0  0  0  0  0  0 0 None
0x0ce  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x0cf  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0  0  0  0  0  0  0  0 0 None
0x0d0  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x0d1  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0  0  0  0  0  0  0  0 0 None
0x0d2  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x0d3  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0 16  0  0  0  0  0  0 0 None
0x0d4  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x0d5  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 16  0  0  0  0  0  0 0 None
0x0d6  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x0d7  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 16  0  0  0  0  0  0 0 None
0x0d8  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x0d9  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0 24  0  0  0  0  0  0 0 None
0x0da  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x0db  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 24  0  0  0  0  0  0 0 None
0x0dc  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x0dd  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 24  0  0  0  0  0  0 0 None
0x0de  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x0df  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0 24  8  0  0  0  0  0 0 None
0x0e0  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x0e1  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 24  8  0  0  0  0  0 0 None
0x0e2  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x0e3  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 24  8  0  0  0  0  0 0 None
0x0e4  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x0e5  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0 32  0  0  0  0  0  0 0 None
0x0e6  0 tc  0  30  0 r  . .  10 10 10  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x0e7  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 32  0  0  0  0  0  0 0 None
0x0e8  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x0e9  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 32  0  0  0  0  0  0 0 None
0x0ea  0 tc  0  30  0 r  y .  10 10 10  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x0fa 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0  0  0  0  0  0  0  0 0 None
0x0fb 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0  0  0 16 16 16 16  0 0 Slow
0x0fc 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0  0  0  0  0  0 0 None
0x0fd 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0 16 16 16 16  0 0 Slow
0x0fe 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0  0  0  0  0  0 0 None
0x0ff 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0 16 16 16 16  0 0 Slow
0x100 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0 16  0  0  0  0  0  0 0 None
0x101 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0 16  0 16 16 16 16  0 0 Slow
0x102 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0  0  0  0  0  0 0 None
0x103 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0 16 16 16 16  0 0 Slow
0x104 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0  0  0  0  0  0 0 None
0x105 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0 16 16 16 16  0 0 Slow
0x106 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0 24  0  0  0  0  0  0 0 None
0x107 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0 24  0 16 16 16 16  0 0 Slow
0x108 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0  0  0  0  0  0 0 None
0x109 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0 16 16 16 16  0 0 Slow
0x10a 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0  0  0  0  0  0 0 None
0x10b 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0 16 16 16 16  0 0 Slow
0x10c 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0 24  8  0  0  0  0  0 0 None
0x10d 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0 24  8 16 16 16 16  0 0 Slow
0x10e 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8  0  0  0  0  0 0 None
0x10f 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8 16 16 16 16  0 0 Slow
0x110 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8  0  0  0  0  0 0 None
0x111 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8 16 16 16 16  0 0 Slow
0x112 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0 32  0  0  0  0  0  0 0 None
0x113 24 tc  0  32  0 r  . .   8  8  8  8 .  .  0 32  0 16 16 16 16  0 0 Slow
0x114 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0  0  0  0  0  0 0 None
0x115 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0 16 16 16 16  0 0 Slow
0x116 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0  0  0  0  0  0 0 None
0x117 24 tc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0 16 16 16 16  0 0 Slow
0x127 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0  0  0  0  0  0  0  0 0 None
0x128 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x129 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0  0  0  0  0  0  0  0 0 None
0x12a 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x12b 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0  0  0  0  0  0  0  0 0 None
0x12c 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x12d 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0 16  0  0  0  0  0  0 0 None
0x12e 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x12f 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 16  0  0  0  0  0  0 0 None
0x130 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x131 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 16  0  0  0  0  0  0 0 None
0x132 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x133 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0 24  0  0  0  0  0  0 0 None
0x134 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x135 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 24  0  0  0  0  0  0 0 None
0x136 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x137 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 24  0  0  0  0  0  0 0 None
0x138 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x139 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0 24  8  0  0  0  0  0 0 None
0x13a 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x13b 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 24  8  0  0  0  0  0 0 None
0x13c 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x13d 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 24  8  0  0  0  0  0 0 None
0x13e 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x13f 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0 32  0  0  0  0  0  0 0 None
0x140 24 tc  0  24  0 r  . .   8  8  8  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x141 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 32  0  0  0  0  0  0 0 None
0x142 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x143 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 32  0  0  0  0  0  0 0 None
0x144 24 tc  0  24  0 r  y .   8  8  8  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x154 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0  0  0  0  0  0  0  0 0 None
0x155 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0  0  0 16 16 16 16  0 0 Slow
0x156 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0  0  0  0  0  0 0 None
0x157 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0 16 16 16 16  0 0 Slow
0x158 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0  0  0  0  0  0 0 None
0x159 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0 16 16 16 16  0 0 Slow
0x15a 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0 16  0  0  0  0  0  0 0 None
0x15b 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0 16  0 16 16 16 16  0 0 Slow
0x15c 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0  0  0  0  0  0 0 None
0x15d 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0 16 16 16 16  0 0 Slow
0x15e 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0  0  0  0  0  0 0 None
0x15f 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0 16 16 16 16  0 0 Slow
0x160 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0 24  0  0  0  0  0  0 0 None
0x161 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0 24  0 16 16 16 16  0 0 Slow
0x162 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0  0  0  0  0  0 0 None
0x163 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0 16 16 16 16  0 0 Slow
0x164 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0  0  0  0  0  0 0 None
0x165 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0 16 16 16 16  0 0 Slow
0x166 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0 24  8  0  0  0  0  0 0 None
0x167 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0 24  8 16 16 16 16  0 0 Slow
0x168 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8  0  0  0  0  0 0 None
0x169 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8 16 16 16 16  0 0 Slow
0x16a 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8  0  0  0  0  0 0 None
0x16b 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8 16 16 16 16  0 0 Slow
0x16c 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0 32  0  0  0  0  0  0 0 None
0x16d 24 tc  0  32  0 r  . .   8  8  8  8 .  s  0 32  0 16 16 16 16  0 0 Slow
0x16e 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0  0  0  0  0  0 0 None
0x16f 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0 16 16 16 16  0 0 Slow
0x170 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0  0  0  0  0  0 0 None
0x171 24 tc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0 16 16 16 16  0 0 Slow
0x181 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0  0  0  0  0  0  0  0 0 None
0x182 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0  0  0 16 16 16  0  0 0 Slow
0x183 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0  0  0  0  0  0  0  0 0 None
0x184 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0  0  0 16 16 16  0  0 0 Slow
0x185 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0  0  0  0  0  0  0  0 0 None
0x186 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0  0  0 16 16 16  0  0 0 Slow
0x187 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0 16  0  0  0  0  0  0 0 None
0x188 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0 16  0 16 16 16  0  0 0 Slow
0x189 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 16  0  0  0  0  0  0 0 None
0x18a 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 16  0 16 16 16  0  0 0 Slow
0x18b 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 16  0  0  0  0  0  0 0 None
0x18c 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 16  0 16 16 16  0  0 0 Slow
0x18d 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0 24  0  0  0  0  0  0 0 None
0x18e 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0 24  0 16 16 16  0  0 0 Slow
0x18f 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 24  0  0  0  0  0  0 0 None
0x190 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 24  0 16 16 16  0  0 0 Slow
0x191 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 24  0  0  0  0  0  0 0 None
0x192 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 24  0 16 16 16  0  0 0 Slow
0x193 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0 24  8  0  0  0  0  0 0 None
0x194 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0 24  8 16 16 16  0  0 0 Slow
0x195 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 24  8  0  0  0  0  0 0 None
0x196 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 24  8 16 16 16  0  0 0 Slow
0x197 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 24  8  0  0  0  0  0 0 None
0x198 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 24  8 16 16 16  0  0 0 Slow
0x199 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0 32  0  0  0  0  0  0 0 None
0x19a 24 tc  0  24  0 r  . .   8  8  8  0 .  s  0 32  0 16 16 16  0  0 0 Slow
0x19b 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 32  0  0  0  0  0  0 0 None
0x19c 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 32  0 16 16 16  0  0 0 Slow
0x19d 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 32  0  0  0  0  0  0 0 None
0x19e 24 tc  0  24  0 r  y .   8  8  8  0 .  s  0 32  0 16 16 16  0  0 0 Slow
0x1ae  0 tc  0  16  0 r  . .   5  6  5  0 .  .  0  0  0  0  0  0  0  0 0 None
0x1af  0 tc  0  16  0 r  . .   5  6  5  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x1b0  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0  0  0  0  0  0  0  0 0 None
0x1b1  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x1b2  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0  0  0  0  0  0  0  0 0 None
0x1b3  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x1b4  0 tc  0  16  0 r  . .   5  6  5  0 .  .  0 16  0  0  0  0  0  0 0 None
0x1b5  0 tc  0  16  0 r  . .   5  6  5  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x1b6  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0 16  0  0  0  0  0  0 0 None
0x1b7  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x1b8  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0 16  0  0  0  0  0  0 0 None
0x1b9  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x1ba  0 tc  0  16  0 r  . .   5  6  5  0 .  .  0 24  0  0  0  0  0  0 0 None
0x1bb  0 tc  0  16  0 r  . .   5  6  5  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x1bc  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0 24  0  0  0  0  0  0 0 None
0x1bd  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x1be  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0 24  0  0  0  0  0  0 0 None
0x1bf  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x1c0  0 tc  0  16  0 r  . .   5  6  5  0 .  .  0 24  8  0  0  0  0  0 0 None
0x1c1  0 tc  0  16  0 r  . .   5  6  5  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x1c2  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0 24  8  0  0  0  0  0 0 None
0x1c3  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x1c4  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0 24  8  0  0  0  0  0 0 None
0x1c5  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x1c6  0 tc  0  16  0 r  . .   5  6  5  0 .  .  0 32  0  0  0  0  0  0 0 None
0x1c7  0 tc  0  16  0 r  . .   5  6  5  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x1c8  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0 32  0  0  0  0  0  0 0 None
0x1c9  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x1ca  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0 32  0  0  0  0  0  0 0 None
0x1cb  0 tc  0  16  0 r  y .   5  6  5  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x1db  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0  0  0  0  0  0  0  0 0 None
0x1dc  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0  0  0 16 16 16 16  0 0 Slow
0x1dd  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0  0  0  0  0  0  0  0 0 None
0x1de  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0  0  0 16 16 16 16  0 0 Slow
0x1df  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0  0  0  0  0  0  0  0 0 None
0x1e0  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0  0  0 16 16 16 16  0 0 Slow
0x1e1  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0 16  0  0  0  0  0  0 0 None
0x1e2  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0 16  0 16 16 16 16  0 0 Slow
0x1e3  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 16  0  0  0  0  0  0 0 None
0x1e4  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 16  0 16 16 16 16  0 0 Slow
0x1e5  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 16  0  0  0  0  0  0 0 None
0x1e6  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 16  0 16 16 16 16  0 0 Slow
0x1e7  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0 24  0  0  0  0  0  0 0 None
0x1e8  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0 24  0 16 16 16 16  0 0 Slow
0x1e9  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 24  0  0  0  0  0  0 0 None
0x1ea  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 24  0 16 16 16 16  0 0 Slow
0x1eb  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 24  0  0  0  0  0  0 0 None
0x1ec  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 24  0 16 16 16 16  0 0 Slow
0x1ed  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0 24  8  0  0  0  0  0 0 None
0x1ee  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0 24  8 16 16 16 16  0 0 Slow
0x1ef  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 24  8  0  0  0  0  0 0 None
0x1f0  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 24  8 16 16 16 16  0 0 Slow
0x1f1  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 24  8  0  0  0  0  0 0 None
0x1f2  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 24  8 16 16 16 16  0 0 Slow
0x1f3  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0 32  0  0  0  0  0  0 0 None
0x1f4  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0 32  0 16 16 16 16  0 0 Slow
0x1f5  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 32  0  0  0  0  0  0 0 None
0x1f6  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 32  0 16 16 16 16  0 0 Slow
0x1f7  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 32  0  0  0  0  0  0 0 None
0x1f8  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 32  0 16 16 16 16  0 0 Slow
0x208  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0  0  0  0  0  0  0  0 0 None
0x209  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x20a  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0  0  0  0  0  0  0  0 0 None
0x20b  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x20c  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0  0  0  0  0  0  0  0 0 None
0x20d  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x20e  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0 16  0  0  0  0  0  0 0 None
0x20f  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x210  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 16  0  0  0  0  0  0 0 None
0x211  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x212  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 16  0  0  0  0  0  0 0 None
0x213  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x214  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0 24  0  0  0  0  0  0 0 None
0x215  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x216  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 24  0  0  0  0  0  0 0 None
0x217  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x218  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 24  0  0  0  0  0  0 0 None
0x219  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x21a  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0 24  8  0  0  0  0  0 0 None
0x21b  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x21c  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 24  8  0  0  0  0  0 0 None
0x21d  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x21e  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 24  8  0  0  0  0  0 0 None
0x21f  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x220  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0 32  0  0  0  0  0  0 0 None
0x221  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x222  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 32  0  0  0  0  0  0 0 None
0x223  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x224  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 32  0  0  0  0  0  0 0 None
0x225  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x235  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0  0  0  0  0  0  0  0 0 None
0x236  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0  0  0 16 16 16 16  0 0 Slow
0x237  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0  0  0  0  0  0  0  0 0 None
0x238  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0  0  0 16 16 16 16  0 0 Slow
0x239  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0  0  0  0  0  0  0  0 0 None
0x23a  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0  0  0 16 16 16 16  0 0 Slow
0x23b  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0 16  0  0  0  0  0  0 0 None
0x23c  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0 16  0 16 16 16 16  0 0 Slow
0x23d  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 16  0  0  0  0  0  0 0 None
0x23e  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 16  0 16 16 16 16  0 0 Slow
0x23f  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 16  0  0  0  0  0  0 0 None
0x240  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 16  0 16 16 16 16  0 0 Slow
0x241  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0 24  0  0  0  0  0  0 0 None
0x242  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0 24  0 16 16 16 16  0 0 Slow
0x243  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 24  0  0  0  0  0  0 0 None
0x244  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 24  0 16 16 16 16  0 0 Slow
0x245  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 24  0  0  0  0  0  0 0 None
0x246  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 24  0 16 16 16 16  0 0 Slow
0x247  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0 24  8  0  0  0  0  0 0 None
0x248  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0 24  8 16 16 16 16  0 0 Slow
0x249  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 24  8  0  0  0  0  0 0 None
0x24a  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 24  8 16 16 16 16  0 0 Slow
0x24b  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 24  8  0  0  0  0  0 0 None
0x24c  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 24  8 16 16 16 16  0 0 Slow
0x24d  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0 32  0  0  0  0  0  0 0 None
0x24e  0 dc  0  32  0 r  . .  10 10 10  2 .  .  0 32  0 16 16 16 16  0 0 Slow
0x24f  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 32  0  0  0  0  0  0 0 None
0x250  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 32  0 16 16 16 16  0 0 Slow
0x251  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 32  0  0  0  0  0  0 0 None
0x252  0 dc  0  32  0 r  y .  10 10 10  2 .  .  0 32  0 16 16 16 16  0 0 Slow
0x262  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0  0  0  0  0  0  0  0 0 None
0x263  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x264  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0  0  0  0  0  0  0  0 0 None
0x265  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x266  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0  0  0  0  0  0  0  0 0 None
0x267  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x268  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0 16  0  0  0  0  0  0 0 None
0x269  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x26a  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 16  0  0  0  0  0  0 0 None
0x26b  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x26c  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 16  0  0  0  0  0  0 0 None
0x26d  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x26e  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0 24  0  0  0  0  0  0 0 None
0x26f  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x270  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 24  0  0  0  0  0  0 0 None
0x271  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x272  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 24  0  0  0  0  0  0 0 None
0x273  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x274  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0 24  8  0  0  0  0  0 0 None
0x275  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x276  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 24  8  0  0  0  0  0 0 None
0x277  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x278  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 24  8  0  0  0  0  0 0 None
0x279  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x27a  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0 32  0  0  0  0  0  0 0 None
0x27b  0 dc  0  30  0 r  . .  10 10 10  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x27c  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 32  0  0  0  0  0  0 0 None
0x27d  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x27e  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 32  0  0  0  0  0  0 0 None
0x27f  0 dc  0  30  0 r  y .  10 10 10  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x28f 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0  0  0  0  0  0  0  0 0 None
0x290 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0  0  0 16 16 16 16  0 0 Slow
0x291 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0  0  0  0  0  0 0 None
0x292 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0 16 16 16 16  0 0 Slow
0x293 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0  0  0  0  0  0 0 None
0x294 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0 16 16 16 16  0 0 Slow
0x295 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0 16  0  0  0  0  0  0 0 None
0x296 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0 16  0 16 16 16 16  0 0 Slow
0x297 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0  0  0  0  0  0 0 None
0x298 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0 16 16 16 16  0 0 Slow
0x299 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0  0  0  0  0  0 0 None
0x29a 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0 16 16 16 16  0 0 Slow
0x29b 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0 24  0  0  0  0  0  0 0 None
0x29c 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0 24  0 16 16 16 16  0 0 Slow
0x29d 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0  0  0  0  0  0 0 None
0x29e 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0 16 16 16 16  0 0 Slow
0x29f 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0  0  0  0  0  0 0 None
0x2a0 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0 16 16 16 16  0 0 Slow
0x2a1 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0 24  8  0  0  0  0  0 0 None
0x2a2 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0 24  8 16 16 16 16  0 0 Slow
0x2a3 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8  0  0  0  0  0 0 None
0x2a4 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8 16 16 16 16  0 0 Slow
0x2a5 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8  0  0  0  0  0 0 None
0x2a6 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8 16 16 16 16  0 0 Slow
0x2a7 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0 32  0  0  0  0  0  0 0 None
0x2a8 24 dc  0  32  0 r  . .   8  8  8  8 .  .  0 32  0 16 16 16 16  0 0 Slow
0x2a9 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0  0  0  0  0  0 0 None
0x2aa 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0 16 16 16 16  0 0 Slow
0x2ab 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0  0  0  0  0  0 0 None
0x2ac 24 dc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0 16 16 16 16  0 0 Slow
0x2bc 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0  0  0  0  0  0  0  0 0 None
0x2bd 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x2be 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0  0  0  0  0  0  0  0 0 None
0x2bf 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x2c0 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0  0  0  0  0  0  0  0 0 None
0x2c1 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x2c2 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0 16  0  0  0  0  0  0 0 None
0x2c3 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x2c4 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 16  0  0  0  0  0  0 0 None
0x2c5 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x2c6 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 16  0  0  0  0  0  0 0 None
0x2c7 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x2c8 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0 24  0  0  0  0  0  0 0 None
0x2c9 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x2ca 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 24  0  0  0  0  0  0 0 None
0x2cb 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x2cc 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 24  0  0  0  0  0  0 0 None
0x2cd 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x2ce 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0 24  8  0  0  0  0  0 0 None
0x2cf 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x2d0 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 24  8  0  0  0  0  0 0 None
0x2d1 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x2d2 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 24  8  0  0  0  0  0 0 None
0x2d3 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x2d4 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0 32  0  0  0  0  0  0 0 None
0x2d5 24 dc  0  24  0 r  . .   8  8  8  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x2d6 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 32  0  0  0  0  0  0 0 None
0x2d7 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x2d8 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 32  0  0  0  0  0  0 0 None
0x2d9 24 dc  0  24  0 r  y .   8  8  8  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x2e9 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0  0  0  0  0  0  0  0 0 None
0x2ea 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0  0  0 16 16 16 16  0 0 Slow
0x2eb 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0  0  0  0  0  0 0 None
0x2ec 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0 16 16 16 16  0 0 Slow
0x2ed 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0  0  0  0  0  0 0 None
0x2ee 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0 16 16 16 16  0 0 Slow
0x2ef 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0 16  0  0  0  0  0  0 0 None
0x2f0 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0 16  0 16 16 16 16  0 0 Slow
0x2f1 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0  0  0  0  0  0 0 None
0x2f2 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0 16 16 16 16  0 0 Slow
0x2f3 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0  0  0  0  0  0 0 None
0x2f4 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0 16 16 16 16  0 0 Slow
0x2f5 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0 24  0  0  0  0  0  0 0 None
0x2f6 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0 24  0 16 16 16 16  0 0 Slow
0x2f7 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0  0  0  0  0  0 0 None
0x2f8 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0 16 16 16 16  0 0 Slow
0x2f9 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0  0  0  0  0  0 0 None
0x2fa 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0 16 16 16 16  0 0 Slow
0x2fb 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0 24  8  0  0  0  0  0 0 None
0x2fc 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0 24  8 16 16 16 16  0 0 Slow
0x2fd 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8  0  0  0  0  0 0 None
0x2fe 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8 16 16 16 16  0 0 Slow
0x2ff 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8  0  0  0  0  0 0 None
0x300 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8 16 16 16 16  0 0 Slow
0x301 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0 32  0  0  0  0  0  0 0 None
0x302 24 dc  0  32  0 r  . .   8  8  8  8 .  s  0 32  0 16 16 16 16  0 0 Slow
0x303 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0  0  0  0  0  0 0 None
0x304 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0 16 16 16 16  0 0 Slow
0x305 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0  0  0  0  0  0 0 None
0x306 24 dc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0 16 16 16 16  0 0 Slow
0x316 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0  0  0  0  0  0  0  0 0 None
0x317 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0  0  0 16 16 16  0  0 0 Slow
0x318 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0  0  0  0  0  0  0  0 0 None
0x319 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0  0  0 16 16 16  0  0 0 Slow
0x31a 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0  0  0  0  0  0  0  0 0 None
0x31b 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0  0  0 16 16 16  0  0 0 Slow
0x31c 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0 16  0  0  0  0  0  0 0 None
0x31d 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0 16  0 16 16 16  0  0 0 Slow
0x31e 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 16  0  0  0  0  0  0 0 None
0x31f 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 16  0 16 16 16  0  0 0 Slow
0x320 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 16  0  0  0  0  0  0 0 None
0x321 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 16  0 16 16 16  0  0 0 Slow
0x322 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0 24  0  0  0  0  0  0 0 None
0x323 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0 24  0 16 16 16  0  0 0 Slow
0x324 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 24  0  0  0  0  0  0 0 None
0x325 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 24  0 16 16 16  0  0 0 Slow
0x326 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 24  0  0  0  0  0  0 0 None
0x327 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 24  0 16 16 16  0  0 0 Slow
0x328 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0 24  8  0  0  0  0  0 0 None
0x329 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0 24  8 16 16 16  0  0 0 Slow
0x32a 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 24  8  0  0  0  0  0 0 None
0x32b 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 24  8 16 16 16  0  0 0 Slow
0x32c 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 24  8  0  0  0  0  0 0 None
0x32d 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 24  8 16 16 16  0  0 0 Slow
0x32e 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0 32  0  0  0  0  0  0 0 None
0x32f 24 dc  0  24  0 r  . .   8  8  8  0 .  s  0 32  0 16 16 16  0  0 0 Slow
0x330 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 32  0  0  0  0  0  0 0 None
0x331 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 32  0 16 16 16  0  0 0 Slow
0x332 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 32  0  0  0  0  0  0 0 None
0x333 24 dc  0  24  0 r  y .   8  8  8  0 .  s  0 32  0 16 16 16  0  0 0 Slow
0x343  0 dc  0  16  0 r  . .   5  6  5  0 .  .  0  0  0  0  0  0  0  0 0 None
0x344  0 dc  0  16  0 r  . .   5  6  5  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x345  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0  0  0  0  0  0  0  0 0 None
0x346  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x347  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0  0  0  0  0  0  0  0 0 None
0x348  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0  0  0 16 16 16  0  0 0 Slow
0x349  0 dc  0  16  0 r  . .   5  6  5  0 .  .  0 16  0  0  0  0  0  0 0 None
0x34a  0 dc  0  16  0 r  . .   5  6  5  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x34b  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0 16  0  0  0  0  0  0 0 None
0x34c  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x34d  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0 16  0  0  0  0  0  0 0 None
0x34e  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0 16  0 16 16 16  0  0 0 Slow
0x34f  0 dc  0  16  0 r  . .   5  6  5  0 .  .  0 24  0  0  0  0  0  0 0 None
0x350  0 dc  0  16  0 r  . .   5  6  5  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x351  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0 24  0  0  0  0  0  0 0 None
0x352  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x353  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0 24  0  0  0  0  0  0 0 None
0x354  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0 24  0 16 16 16  0  0 0 Slow
0x355  0 dc  0  16  0 r  . .   5  6  5  0 .  .  0 24  8  0  0  0  0  0 0 None
0x356  0 dc  0  16  0 r  . .   5  6  5  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x357  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0 24  8  0  0  0  0  0 0 None
0x358  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x359  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0 24  8  0  0  0  0  0 0 None
0x35a  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0 24  8 16 16 16  0  0 0 Slow
0x35b  0 dc  0  16  0 r  . .   5  6  5  0 .  .  0 32  0  0  0  0  0  0 0 None
0x35c  0 dc  0  16  0 r  . .   5  6  5  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x35d  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0 32  0  0  0  0  0  0 0 None
0x35e  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x35f  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0 32  0  0  0  0  0  0 0 None
0x360  0 dc  0  16  0 r  y .   5  6  5  0 .  .  0 32  0 16 16 16  0  0 0 Slow
0x370 32 tc  0  32  0 r  . .   8  8  8  8 .  .  0  0  0  0  0  0  0  0 0 None
0x371 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0  0  0  0  0  0 0 None
0x372 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0  0  0  0  0  0  0  0 0 None
0x373 32 tc  0  32  0 r  . .   8  8  8  8 .  .  0 16  0  0  0  0  0  0 0 None
0x374 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0  0  0  0  0  0 0 None
0x375 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0 16  0  0  0  0  0  0 0 None
0x376 32 tc  0  32  0 r  . .   8  8  8  8 .  .  0 24  0  0  0  0  0  0 0 None
0x377 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0  0  0  0  0  0 0 None
0x378 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  0  0  0  0  0  0 0 None
0x379 32 tc  0  32  0 r  . .   8  8  8  8 .  .  0 24  8  0  0  0  0  0 0 None
0x37a 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8  0  0  0  0  0 0 None
0x37b 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0 24  8  0  0  0  0  0 0 None
0x37c 32 tc  0  32  0 r  . .   8  8  8  8 .  .  0 32  0  0  0  0  0  0 0 None
0x37d 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0  0  0  0  0  0 0 None
0x37e 32 tc  0  32  0 r  y .   8  8  8  8 .  .  0 32  0  0  0  0  0  0 0 None
0x37f 32 tc  0  32  0 r  . .   8  8  8  8 .  s  0  0  0  0  0  0  0  0 0 None
0x380 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0  0  0  0  0  0 0 None
0x381 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0  0  0  0  0  0  0  0 0 None
0x382 32 tc  0  32  0 r  . .   8  8  8  8 .  s  0 16  0  0  0  0  0  0 0 None
0x383 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0  0  0  0  0  0 0 None
0x384 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0 16  0  0  0  0  0  0 0 None
0x385 32 tc  0  32  0 r  . .   8  8  8  8 .  s  0 24  0  0  0  0  0  0 0 None
0x386 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0  0  0  0  0  0 0 None
0x387 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  0  0  0  0  0  0 0 None
0x388 32 tc  0  32  0 r  . .   8  8  8  8 .  s  0 24  8  0  0  0  0  0 0 None
0x389 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8  0  0  0  0  0 0 None
0x38a 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0 24  8  0  0  0  0  0 0 None
0x38b 32 tc  0  32  0 r  . .   8  8  8  8 .  s  0 32  0  0  0  0  0  0 0 None
0x38c 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0  0  0  0  0  0 0 None
0x38d 32 tc  0  32  0 r  y .   8  8  8  8 .  s  0 32  0  0  0  0  0  0 0 None
```
