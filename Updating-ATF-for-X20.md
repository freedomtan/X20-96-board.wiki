I am working on bringing X20's ATF-1.0-based code to 1.3-based and cleaning it up. Currently,

1. it's 1.3-based
2. both ENABLE_PLAT_COMPAT=0 and ENABLE_PLAT_COMPAT=1 work
3. with mainline kernel, cpu hotplug and reboot via PSCI work

## TODO
1. make cpuidle via PSCI work: the kernel-3.18 released by Archermind/MTK doesn't know have full PSCI-based cpuidle, it has lots of code to control System Power Manager (SPM, an MCU to controller power related stuff) in Linux kernel.

[1] https://github.com/freedomtan/arm-trusted-firmware/commits/v1.3-mt6797-from-scratch