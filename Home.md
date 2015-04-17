Welcome to the course_os wiki!

# Building CourseOS

## Issues For Ubuntu Users

- Install `zlib` package. Run `sudo apt-get install zlib1g-dev`.
- Install `libncurses5` package. Run `sudo apt-get install libncurses5-dev`.
- Install `texinfo` package. Run `sudo apt-get install texinfo`.
- Install `glib`. Information can be found [here](http://www.linuxfromscratch.org/blfs/view/6.3/general/glib2.html).

## Building the toolchain
`cd toolchain && ./build.sh`

## Building u-boot
`cd u-boot && make`

## Building the kernel
`cd kernel && make`

## Building hello
`cd user/libc && make`  

`cd user/hello && make`

# Running CourseOS

`cd kernel && make run`

`VersatilePB # bootm 0x24DB0`

(offset might change. Use `printf "bootm 0x%X\n" $(expr $(stat -c%s ../u-boot/u-boot-2010.03/u-boot.bin) + 65536)` to calculate.)

# Some useful resources

[ARM instruction reference](http://infocenter.arm.com/help/topic/com.arm.doc.qrc0001l/QRC0001_UAL.pdf)

CPU used in the RPi: [ARM1176 Processor](http://www.arm.com/products/processors/classic/arm11/arm1176.php)
ARMv6 architecture. 

[ARM Reference Manual](https://www.scss.tcd.ie/~waldroj/3d1/arm_arm.pdf)

[ARM Procedure Call Standard](http://infocenter.arm.com/help/topic/com.arm.doc.ihi0042e/IHI0042E_aapcs.pdf)

The board we simulate with qemu: [Versatile PB](http://infocenter.arm.com/help/topic/com.arm.doc.dui0225d/DUI0225D_versatile_application_baseboard_arm926ej_s_ug.pdf)

QEMU's memory map for Versatile PB: [versatilepb.c](http://git.savannah.gnu.org/cgit/qemu.git/tree/hw/versatilepb.c)