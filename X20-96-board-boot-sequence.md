## Boot sequence

Boot up sequence of current shipping binary (all of them come with source except the preloader)

bootroom -> preloader (preloader_amt6797_64_open.bin) -> ARM Trusted Firmware (trustzone.bin, ARM's ATF 1.0 w/ Mediatek TEE) -> bootloader (lk.bin, heavily modified [Little Kernel](https://github.com/littlekernel/lk)) -> ATF -> Linux kernel