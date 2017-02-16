# Boot Cores in big Cluster with mainline kenrel

To power up CPUs in the big cluster, some modifications are needed, because current shipping preloader turns off power rails of the big cluster. Surely, it's possible to turn on those power rails in the Linux kernel, but at time of writing, we don't have i2c and pinctrl for MT6797 to talk to DA9214, the PMIC for the big cluster, yet.

1. I have a [preloader image](https://www.dropbox.com/s/e92n89lamj0iuut/preloader_amt6797_64_open.bin.big-enabled?dl=0) with related stuff turned on. 
2. [One line modification](https://github.com/freedomtan/atf-1.0-x20/commit/3d832090ede054e44ad95cdd12d216269ff19b8c) to ATF is necessary.
3. I have [my boot image](https://www.dropbox.com/s/431tgfk0tabkxgi/mainlineboot.img?dl=1) with all the 10 cores enabled for your reference.