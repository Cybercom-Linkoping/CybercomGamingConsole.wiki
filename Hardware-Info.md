# About the SoC (System on Chip)  

Allwinner R8, datasheet and manual can be found here: <http://linux-sunxi.org/R8>  
The source for the device tree can be found under: arch/arm/boot/dts/sun5i-r8-chip.dts in the kernel source.  
The preflashed image and device tree is probably buildable with the CHIP SDK.  
TBD: Add version  
Chip hardware documentation (schematics etc): <https://github.com/NextThingCo/CHIP-Hardware>  

# GPIO

See <http://docs.getchip.com/#how-the-system-sees-gpio>

# About I2C/SMbus

<https://www.kernel.org/doc/Documentation/i2c/smbus-protocol>  
Interfacing an I2C device from the command line:  
Use commands provided by package i2c-tools. Devices should be readily available (/dev/i2c-1 and /dev/i2c-2)  
<http://elinux.org/Interfacing_with_I2C_Devices>  
<http://linux.die.net/man/8/i2cdetect>  
<http://linux.die.net/man/8/i2cget>  
<http://linux.die.net/man/8/i2cset>  
Interfacing an I2C/SMbus device from a C program:  
<https://www.kernel.org/doc/Documentation/i2c/dev-interface>  
<https://xgoat.com/wp/2007/11/11/using-i2c-from-userspace-in-linux/>  

# About the A/D-converter (ADS1015)

Datasheet: <http://www.ti.com.cn/cn/lit/ds/symlink/ads1015.pdf>  
Goal: Do one-shot readings at specific intervals (maybe 100 ms)  
To do that, one needs to write to the config register (0x01) and then read from the conversion register (0x00).  
`sudo i2cset -y 1 0x48 0x01 <value> w`  
`sudo i2cget -y 1 0x48 0x00 w`  
where 1 is the bus number and 0x48 the address of the A/D-converter

# About the screen

General info about framebuffer: <https://en.wikipedia.org/wiki/Linux_framebuffer>  
Info about the screen: <https://www.adafruit.com/product/2050> (sadly, instructions are for Arduino)  
Datasheet: <https://cdn-shop.adafruit.com/datasheets/HX8357-D_DS_April2012.pdf>  
Instructions for Raspberry Pi (hopefully the same screen): <https://learn.adafruit.com/adafruit-pitft-3-dot-5-touch-screen-for-raspberry-pi> - how much can we use?  

## Instruction for the display

![Back of the display](https://raw.githubusercontent.com/Cybercom-Linkoping/CybercomGamingConsole/master/images/display_back.png)  

1. Solder the blob where the arrow points to in the picture above.  
2. Connect the pins in the corner (red marking) according to the "connections page" on this wiki.  
3. Check out the branch "drimtajm" from this repo and go to folder linux: <https://github.com/Cybercom-Linkoping/CybercomGamingConsole/tree/drimtajm/linux>  
4. Make sure, you have a Chip with kernel 4.4.13 (check with uname -a)  
5. Copy the entire folder "4.4.13drimtajm+" to /lib/modules on your chip  
6. Copy "config-4.4.13drimtajm+" and "System.map-4-4-13drimtajm+" to /boot on your chip  
7. Copy "dtb-4.4.13drimtajm+" to /boot/sun5i-r8-chip.dtb (overwrite the existing file)  
8. Copy "vmlinuz-4.4.13drimtajm+" to /boot/zImage (overwrite the existing file)  
9. Reboot  
  
You should now be able to access the display through /dev/fb1.  
There is an example file under src: <https://github.com/Cybercom-Linkoping/CybercomGamingConsole/blob/drimtajm/src/framebuffer_example.c> Just compile it and run the executable.  

### Update (2016-12-30)  
New device tree blob for display support is <https://github.com/Cybercom-Linkoping/CybercomGamingConsole/tree/drimtajm/linux/sun5i-r8-chip.dtb>. Just copy it to /boot.  
Then, you need to change the u-boot parameters. When the chip boots (connect the serial cable), press any key when it says "Hit any key to stop autoboot". If you see a prompt like this: "=>", you have successfully entered u-boot. U-boot is our system's bootloader and it is responsible for loading the kernel. Documentation can be found here: <http://www.denx.de/wiki/publish/DULG/to-delete/UBootCommandLineInterface.html> There are a number of environment variables which can be printed with "printenv", but we only need to change the boot arguments.  
Enter "setenv bootargs 'root=ubi0:rootfs rootfstype=ubifs rw earlyprintk ubi.mtd=4 console=tty0 console=ttyS0,115200 fbcon=rotate:1 fbcon=font:VGA8x16'" at the prompt, followed by "saveenv". Finally, enter "boot" which will boot the system. Done!  
If your system tries to boot into graphics mode, just uninstall the window manager lightdm ("sudo apt remove lightdm") and your chip will remain in the console.  
Our display is 480 pixels wide and 320 pixels high, so with a font of 8x16, that gives us 60 columns and 20 lines for the console. The game ctris (get it with "git clone https://github.com/dominikhackl/ctris") requires 80 columns and 24 lines, so I modified it to be able to play in our console. You can find a git patch for it here: <https://github.com/Cybercom-Linkoping/CybercomGamingConsole/tree/drimtajm/linux/src>  
Good luck and have fun!  
  
## Instructions for audio  

Connect (see the connections page), install mpg123 (sudo apt-get install mpg123), download an mp3 (wget <url>) and play it (mpg123 <your file>.mp3).  
[Example mp3](http://www.natprov.nordiska.uu.se/digitalAssets/529/c_529436-l_3-k_01rottkort-fotboll-.mp3)  
Volumne can be adjusted with amixer.