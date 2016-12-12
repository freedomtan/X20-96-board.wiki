Running Debian ARM64 rootfs on X20 96Board with 3.18 kernel is kinda trivial.

1. build ARM64 Debian rootfs as described in the [ARM64 Port](https://wiki.debian.org/Arm64Port) page and put the rootfs into an SD-card

2. Configure the 3.18 kernel

   2.1. boot from SD-card (by setting ''CONFIG_CMDLINE_FORCE=y'', adding ''root=/dev/mmcblk1p1'' in ''CONFIG_CMDLINE'', and disabling booting from initrd image)

   2.2. with ''CONFIG_DEVTMPFS=y''


