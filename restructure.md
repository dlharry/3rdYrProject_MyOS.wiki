2024.2.26-2.27

The restructured folder contains below:

`src` Code of linker, bootup, kernel, memory management, gpio setup, mini_uart setup and some utils like delay(), put32, get32.
`include` header files
`config.txt` to replace the config.txt in original system, respond to specifying kernel using and setting up raspberry pi firmware
`makefile` compile with make

Header files:

All address mapped in headers from [Raspberrypi processor documentation](https://www.raspberrypi.com/documentation/computers/processors.html), raspberry pi 4 uses BCM2711 which is an upgrade version of BCM2835, the memory mapping of 2 are essentially the same.

`peripherals`

