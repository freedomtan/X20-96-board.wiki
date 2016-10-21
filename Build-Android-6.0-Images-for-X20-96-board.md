# How to build Android 6.0 images for X20 96 board
1. get Android 6.0 source (see [AOSP's instruction](https://source.android.com/source/downloading.html) or download the source provided by Archermind/MediaTek/Linaro from [Linaro](https://builds.96boards.org/releases/helio-x20/mediatek/aosp/latest/my_android.tar.gz)). Let the top directory be $MYANDROID
2. Get vendor specific and some proprietary binary stuff also from [Linaro](https://builds.96boards.org/releases/helio-x20/mediatek/aosp/latest/sla.tar.gz). 
        
        > cd $MYANDROID
        > tar --strip-components=1 -xzf sla.tar.gz

3. In $MYANDROID, get kernel source (from [Archermind's repo] (https://github.com/helio-x20/linux/tree/helio-x20), [my testing repo](https://github.com/freedomtan/kernel-3.18-X20-96-board/), or [Linaro](https://builds.96boards.org/releases/helio-x20/mediatek/aosp/latest/kernel_amt.tar.gz)) and name it as kernel-3.18 (e.g., 'git clone https://github.com/freedomtan/kernel-3.18-X20-96-board/ kernel-3.18')
4. do something you know

   > source build/envsetup.sh
   > lunch full_amt6797_64_open-eng
   > make -j 24 

5. as you know, if you only want to build boot.img,
    
   > make -j 24 booimage 