MSP430 Interp
* Runs a virtual MSP430 MCU
** Untested support for MSP430X features.
* Tries to be reasonably cycle accurate with the real HW.
** Also aims to be fast enough to run the virtual MCUs in real-time.
* Implements various peripheral hardware.

Normal MSP430 uses a 16 bit address space
* 0000..00FF: 8 bit peripherals
* 0100..01FF: 16 bit peripherals
* 0200..09FF: RAM (Primary)
* 1000..10FF: Data ROM
* 1100..38FF: RAM (Alternate)
* xxxx..FFFF: ROM

MSP430X extends the address space to 20 bits.

Addresses beyond 20 bits may be used internally by the interpreter.
