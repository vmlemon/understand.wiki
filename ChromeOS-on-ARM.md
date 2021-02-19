## Astah Professional installation
* Astah Professional requires that the Java Development Kit be installed, and will complain about certain versions being unsupported. Versions for ARM64 are available, from the [AdoptOpenJDK](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=hotspot) project, that are compatible with Crostini.
* Download the [`OpenJDK8U-jdk_aarch64_linux_hotspot_jdk8u282-b08.tar.gz`](https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/download/jdk8u282-b08/OpenJDK8U-jdk_aarch64_linux_hotspot_jdk8u282-b08.tar.gz) TARBall, and extract it to `/opt`
* Use the Debian packages, from https://astah.net/downloads/, to install Astah products, with `dpkg -i`

* It is now possible to run `/opt/jdk8u282-b08/bin/java -Xms16m -Xmx384m -Djava.library.path=/usr/lib/astah_professional/lib/rlm -splash:/usr/lib/astah_professional/astah_splash_professional.png -jar /usr/lib/astah_professional/astah-pro.jar`, to launch Astah. Larger models will require the stack/heap allocation adjusting, to enable PNG exporting to work reliably.
* On high-DPI devices, like the Lenovo ChromeBook Duet, workarounds may be necessary to tune the scaling of Astah windows, to make working more comfortable

## BorgBackup (Native)
* ChromeOS has a complex mesh of virtualised, and native file systems, and provides differing levels of access to user, and operating system data, depending on whether you are working in Crouton, Crostini, the Android runtime environment, or on the bare Developer Mode shell (CROSH)
* Whilst it is possible to use TAR-over-SSH to back up the raw NAND blocks, or the root filesystem to a Borg instance, without installing Borg on ChromeOS, from within a root CROSH environment, this will not work with services like BorgBase, that do not provide a freely-usable shell environment
* [CromeBrew](https://github.com/skycocker/chromebrew) can be used, to install a low-level set of tools, including Python 3, PIP, the OpenSSL headers, and and the `libacl` development package, as prerequisites for BorgBackup
* After installing these, using the `crew` command, `pip3.9 install borgbackup` can be used, to install Borg
* To be able to access all files within the file system, the `borg` utility should be run using `sudo`