# booting mainline on the X20 96 board
0. Some modifications to the lk (the bootloader) is necessary. The most important on is to disable an external watchdog timer (WDT). The WDT will reboot the system if it's not touched for a certain period of time. The lk binary shipped with board came with the WDT enabled, but the kernel doesn't have the driver to talk the WDT yet. 
1. As time of writing, X20 (MediaTek MT6797) related code is not upstreamed yet. You need find some patches from [LKML] (https://lkml.org/) or the [linux-mediatek] (http://lists.infradead.org/pipermail/linux-mediatek/). I collected some of them for your convenience. E.g., to boot v4.9-rc1, apply patches from [4.9-rc1 branch of the patch collection] (https://github.com/freedomtan/patches-mainline-x20-96board/tree/4.9-rc1)
2. build the kernel. Note that you need gzipped kernel and dtb appended to the end of the gzipped kernel. E.g.,
 
    > make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-  O=build   -j 24 Image.gz dtbs

    > cat arch/arm64/boot/Image.gz arch/arm64/boot/dts/mediatek/mt6797-evb.dtb > arch/arm64/boot/Image.gz-dtb

3. Prepared a rootfs image in gzipped cpio-formated initrd, let the image be ./ramdisk.img
4. get Android mkbootimg binary (or build it from source code)
5. pack the kernel and the rootfs image into boot image

    > mkbootimg  --kernel arch/arm64/boot/Image.gz-dtb  --ramdisk ramdisk.img --cmdline "bootopt=64S3,32N2,64N2" --base 0x40000000 --kernel_offset 0x00080000 --ramdisk_offset 0x05000000 --tags_offset 0x4000000 --output  mainlineboot.img

6. boot the board to fastboot mode (see [this document] (https://github.com/96boards/documentation/blob/master/ConsumerEdition/MediaTekX20/Installation/BoardRecovery.md) on how to boot into fastboot with xflash)
7. flash the boot image and reboot

    > fastboot flash boot mainlineboot.img; fastboot reboot

