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