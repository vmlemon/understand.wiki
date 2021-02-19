The Lenovo ChromeBook Duet is based on the MediaTek [Helio P60T](https://www.mediatek.com/products/smartphones/mediatek-helio-p60) ARM SoC (contains 8 usable cores, and an ARM Mali-family GPU, but not a cellular baseband, unlike its P60 sibling) the "Kukui" board reference platform, which is shared by several other ChromeBooks from Lenovo. It has received several ChromeOS [updates](https://cros-updates-serving.appspot.com/), since its initial release.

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

```dmesg``` output (Inside Crostini, after several hours of use)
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