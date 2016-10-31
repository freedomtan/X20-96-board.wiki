# Boot Cores in big Cluster

To power up CPUs in the big cluster, some modifications are needed, because current shipping preloader turns off power rails of the big cluster. Surely, it's possible to turn on those power rails in the Linux kernel, but as time of writing, we don't have i2c and pinctrl for MT6797 to talk DA9214, the PMIC for the big cluster.

1. I have preloader image with released stuff turned on. 
2. One line modification to ATF is necessary. See the patch
3. I have (my boot image) [https://www.dropbox.com/s/431tgfk0tabkxgi/mainlineboot.img] with all the 10 cores enabled for your reference.