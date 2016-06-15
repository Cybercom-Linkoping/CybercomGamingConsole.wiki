Documentation <http://docs.getchip.com/>  
Serial connection: <http://docs.getchip.com/#usb-to-uart-serial-connection>  
Forum <https://bbs.nextthing.co/>  
Facebook <https://www.facebook.com/NextThingCo/>  
Yocto BSP layer <https://github.com/agherzan/meta-chip>   


Compiling the Linux kernel for the CHIP: <http://www.raspibo.org/wiki/index.php/Compile_the_Linux_kernel_for_Chip:_my_personal_HOWTO>  
What's missing from that howto: To make changes to the device tree, simply edit the device tree source files under arch/arm/boot/dts (start in sun5i-r8-chip.dts) and compile the device tree with "make ARCH=arm CROSS_COMPILE=/usr/bin/arm-linux-gnueabihf- dtbs" from the root of the kernel source tree. Copy the newly built device tree blob (sun5i-r8-chip.dtb) to the boot partition on the CHIP.  
<http://www.raspibo.org/wiki/index.php/HOW-TO_compile_Chip%27s_Linux_kernel_and_modules_on_Chip_itself>  
