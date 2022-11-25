## BKB standard

The "BKB standard" is a standard pinout that was defined by a committee of designers on the BastardKB Discord server when the first RP2040 were created in 2022.

![BKB standard pinout, on the Elite-Pi](https://d33wubrfki0l68.cloudfront.net/d42e46a6982528aa7328b87dc758414ebabc5dbf/22e62/assets/images/elite-pi_pinout-both-49caa4613444b03c72bc0c06bd622835.png)

These boards are designed to be a drop-in replacement for keyboards wanting an upgrade from ATmega32u4 based pro micros (_eg._ Elite-C).

They are using the [RP2040 microcontroller chip](https://www.raspberrypi.com/products/rp2040/) designed by [Raspberry Pi](https://www.raspberrypi.com/), which features dual M0+ processors at up to 133MHz

## Compatibility table

Controller | Compatible | Flash size | Vbus detection | Notes
---------- | ---------- | ---------- | -------------- | -----
[0xB2 Splinky](https://github.com/plut0nium/0xB2/) | Yes | Up to 16MB | Yes | Included in [Bastard Keyboards](https://bastardkb.com) kits
[Elite-Pi](https://docs.keeb.io/elite-pi-guide) | Yes | 16MB | Yes |
[Liatris](https://splitkb.com/products/liatris) | Yes | 16MB | Yes | By [splitkb.com](https://splitkb.com). Not available yet.
[Sea-picro](https://github.com/joshajohnson/sea-picro) | Yes | 16MB | Yes | [One Button Reset / Bootloader Circuit](https://github.com/joshajohnson/sea-picro#one-button-reset--bootloader-circuit)
[SparkFun Pro Micro - RP2040](https://www.sparkfun.com/products/18288) | No* (correct pinout, but no bottom row) | 16MB | No | The QWICC connector causes tolerance issues with the BKB adapter
[Adafruit KB2040 - RP2040 Kee Boar Driver](https://www.adafruit.com/product/5302) | No (different pinout) | 8MB | No |
