2024.2.26-2.27

The restructured folder contains below:

`src` Code of linker, bootup, kernel, memory management, gpio setup, mini_uart setup and some utils like delay(), put32, get32.
`include` header files
`config.txt` to replace the config.txt in original system, respond to specifying kernel using and setting up raspberry pi firmware
`makefile` compile with make

Header files:

All address mapped in headers from [Raspberrypi processor documentation](https://www.raspberrypi.com/documentation/computers/processors.html) and [raspberrypi's linux source code](https://github.com/raspberrypi/linux/blob/rpi-6.1.y/arch/arm/boot/dts/bcm2711.dtsi)

    /*
		 * Defined ranges:
		 *   Common BCM283x peripherals
		 *   BCM2711-specific peripherals
		 *   ARM-local peripherals
		 */
		ranges = <0x7e000000  0x0 0xfe000000  0x01800000>,
			 <0x7c000000  0x0 0xfc000000  0x02000000>,
			 <0x40000000  0x0 0xff800000  0x00800000>;    
, raspberry pi 4 uses BCM2711 which is an upgrade version of BCM2835, the peripherals' base address is `0xfe000000` and the offsets are defined in manual.

`peripherals`:  
`aux.h` define `REGS_AUX` for aux regs memory  
`base.h` define `PBASE` when detected correct version  
`gpio.h` define `REGS_GPIO` for gpio regs memory  

`common.h` define some useful data type  
`gpio.h` define user gpio functions  
`mini_uart.h` define uart functions  
`mm.h` memory management header file  
`utils.h` define utils functions


