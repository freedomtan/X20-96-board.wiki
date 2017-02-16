# booting mainline on the X20 96 board
0. Prepare connection to the first UART port (UART0 on 40-pin Low Speed (LS) expansion connector), make sure that the configuration for the port are correct (921600, N, 8, 1). You may need something like this [UART adapter board] (https://www.96boards.org/products/mezzanine/uarts/)
1. Some modifications to lk, the bootloader, may be necessary. The most important one is to skip reading atag information saved by ATF (see [the patch](https://github.com/freedomtan/lk-x20-96-board/commit/12eb974403da17613e26fc3f78a950a35c76d589)). The other is a watchdog timer (WDT) problem. The WDT will reboot the system if it's not touched for a certain period of time. The lk binary shipped with the board come with the WDT enabled, but the kernel doesn't have device tree node to enable the WDT driver. Either disabling the WDT in lk (see [the patch] (https://github.com/freedomtan/lk-x20-96-board/commit/16d26d50db8dae031cbbf0c4602dc037caf9281a)) or adding [device tree node for the WDT] (https://github.com/freedomtan/patches-mainline-x20-96board/blob/98ca94b5ca59b79b79f9956723f9266e99de72ee/others/0002-add-device-node-for-WDT.patch) will work. See Section 2.2 (pp. 591-604) of [MT6797 LTE-A Smartphone Application Processor Register Table for Development Board (Part I)] (https://www.dropbox.com/s/fsdm7qvfsx9vrdz/MT6797%20LTE-A%20Smartphone%20Application%20Processor%20Software%20Register%20Table%20for%20development%20board%20%28Part%20I%29%20V1.0.pdf?dl=0) for description of the registers of the WDT. 
2. At time of writing, X20 (MediaTek MT6797) related code is not upstreamed yet. You need find some patches from [LKML] (https://lkml.org/) or the [linux-mediatek] (http://lists.infradead.org/pipermail/linux-mediatek/). I collected some of them for your convenience. E.g., to boot v4.9-rc1, apply patches from [4.9-rc1 branch of the patch collection] (https://github.com/freedomtan/patches-mainline-x20-96board/tree/4.9-rc1) first.
3. Build the kernel. Note that you need gzipped kernel and dtb appended to the end of the gzipped kernel. E.g.,
 
    > make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-  O=build   -j 24 Image.gz dtbs

    > cat arch/arm64/boot/Image.gz arch/arm64/boot/dts/mediatek/mt6797-evb.dtb > arch/arm64/boot/Image.gz-dtb

4. Prepare a rootfs image in gzipped cpio-formated initrd, let the image be ./ramdisk.img
5. Get Android mkbootimg binary (or build it from source code)
6. pack the kernel and the rootfs image into boot image

    > mkbootimg  --kernel arch/arm64/boot/Image.gz-dtb  --ramdisk ramdisk.img --cmdline "bootopt=64S3,32N2,64N2" --base 0x40000000 --kernel_offset 0x00080000 --ramdisk_offset 0x05000000 --tags_offset 0x4000000 --output  mainlineboot.img

6. Boot the board to fastboot mode (see [this document] (https://github.com/96boards/documentation/blob/master/ConsumerEdition/MediaTekX20/Installation/BoardRecovery.md) on how to boot into fastboot with xflash)
7. Flash the boot image and reboot

    > fastboot flash boot mainlineboot.img; fastboot reboot


## Note that you should add "maxcpus=n", where n <= 8, to kernel command line if big cluster problems are not handle. See [enabling big cluster] (boot-big-cluster) on how to boot cores in the big cluster.

### other features:
* reboot: reboot via PSCI doesn't work, because ATF doesn't have proper code there. You need something like, `mmio_setbits_32(MTK_WDT_SWRST, MTK_WDT_SWRST_KEY);` to as the WDT to reboot the system. See the [patch](https://github.com/freedomtan/atf-1.0-x20/commit/3fdcf7a6b3ca84185d4a985de98ce6a4d9c5f232) I used.
* Energy-Aware Scheduling (EAS): It's possible to enable EAS on mainline kernel, However, it's kinda useless since CPUFreq and CPUIdle for mainline are not ready yet. If you want to test it anyway, see the my [test branch] (https://github.com/freedomtan/linux/commits/v4.9-rc3-mt6797-eas-test) which has patches from capacity_awareness_v4_arm64_v1 and eas/next/integration_20160902_1524 of ARM's [linux-power] (http://www.linux-arm.org/git?p=linux-power.git) repo