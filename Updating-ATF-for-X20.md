I am working on bringing X20's ATF-1.0-based code to 1.3-based and cleaning it up. Currently,

1. it's 1.3-based
2. both ENABLE_PLAT_COMPAT=0 and ENABLE_PLAT_COMPAT=1 work
3. with mainline kernel, cpu hotplug and reboot via PSCI work

## TODO
1. make cpuidle via PSCI work

[1] https://github.com/freedomtan/arm-trusted-firmware/commits/v1.3-mt6797-from-scratch