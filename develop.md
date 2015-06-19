Welcome to the kernel-rockchip-next wiki!

#Build kernel:

export ARCH=arm

export CROSS_COMPILE=/path/to/your/toolchain/arm-eabi-

make rockchip_defconfig

make zImage

DTB=rk3288-popmetal.dtb

\#DTB=rk3066a-rayeager.dtb

make $DTB

cat arch/arm/boot/zImage arch/arm/boot/dts/$DTB > arch/arm/boot/kernel

./mkkrnlimg arch/arm/boot/kernel kernel.img
 
#tty serial: ttyS2,115200

#cmdline example:
    CMDLINE:earlyprintk=ttyS2,115200 console=ttyS2,115200 init=/init root=/dev/mmcblk0p7 rw rootwait mtdparts=rk29xxnand:0x00002000@0x00002000(uboot),0x00002000@0x00004000(misc),0x00008000@0x00006000(resource),0x00008000@0x0000e000(kernel),0x00008000@0x00016000(boot),0x00008000@0x001d000(recovery),-@0x0026000(system)