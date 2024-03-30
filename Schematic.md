# K5 - KiCad-Source
"Quality depends on the community!"
<br>
<img width="600" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/97a4e0c8-1384-4390-810e-1628b1ee7f9b"><br>
[K5 - KiCad-Source-Path](https://github.com/ludwich66/Quansheng_UV-K5_Wiki/tree/main/hardware/KiCad/Kicad_UVK5_reversing20230909)

[Akku.kicad_sch](https://github.com/ludwich66/Quansheng_UV-K5_Wiki/blob/main/hardware/KiCad/Kicad_UVK5_reversing20230909/Akku.kicad_sch)
<br>
[CPU.kicad_sch](https://github.com/ludwich66/Quansheng_UV-K5_Wiki/blob/main/hardware/KiCad/Kicad_UVK5_reversing20230909/CPU.kicad_sch)
<br>
[FM_BK1080.kicad_sch](https://github.com/ludwich66/Quansheng_UV-K5_Wiki/blob/main/hardware/KiCad/Kicad_UVK5_reversing20230909/FM_BK1080.kicad_sch)
<br>
[Gabiz_ro.kicad_sch](https://github.com/ludwich66/Quansheng_UV-K5_Wiki/blob/main/hardware/KiCad/Kicad_UVK5_reversing20230909/Gabiz_ro.kicad_sch)
<br>
[Keypad.kicad_sch](https://github.com/ludwich66/Quansheng_UV-K5_Wiki/blob/main/hardware/KiCad/Kicad_UVK5_reversing20230909/Keypad.kicad_sch)
<br>
[Logic.kicad_sch](https://github.com/ludwich66/Quansheng_UV-K5_Wiki/blob/main/hardware/KiCad/Kicad_UVK5_reversing20230909/Logic.kicad_sch)
<br>
[RX_path_sch.kicad_sch](https://github.com/ludwich66/Quansheng_UV-K5_Wiki/blob/main/hardware/KiCad/Kicad_UVK5_reversing20230909/RX_path_sch.kicad_sch)
<br>
[TX_chain_sch.kicad_sch](https://github.com/ludwich66/Quansheng_UV-K5_Wiki/blob/main/hardware/KiCad/Kicad_UVK5_reversing20230909/TX_chain_sch.kicad_sch)
<br>
[USB-Charge.kicad_sch](https://github.com/ludwich66/Quansheng_UV-K5_Wiki/blob/main/hardware/KiCad/Kicad_UVK5_reversing20230909/USB-Charge.kicad_sch)
<br>
[USB2SERIAL.kicad_sch](https://github.com/ludwich66/Quansheng_UV-K5_Wiki/blob/main/hardware/KiCad/Kicad_UVK5_reversing20230909/USB2SERIAL.kicad_sch)
<br>
[UVK5_reversing.kicad_sch](https://github.com/ludwich66/Quansheng_UV-K5_Wiki/blob/main/hardware/KiCad/Kicad_UVK5_reversing20230909/UVK5_reversing.kicad_sch)
<br>
[audio.kicad_sch](https://github.com/ludwich66/Quansheng_UV-K5_Wiki/blob/main/hardware/KiCad/Kicad_UVK5_reversing20230909/audio.kicad_sch)
***
See Subpages

* [Schematic's from Gabi](https://github.com/ludwich66/Quansheng_UV-K5_Wiki/wiki/Schematics)
* [Schematic_RX](https://github.com/ludwich66/Quansheng_UV-K5_Wiki/wiki/Schematic_RX)
* [Schematic_TX](https://github.com/ludwich66/Quansheng_UV-K5_Wiki/wiki/Schematic_TX)
* [Schematic_Power_USB](https://github.com/ludwich66/Quansheng_UV-K5_Wiki/wiki/Schematic_Power_USB)
* [Schematic_Charger KiCad](https://github.com/ludwich66/Quansheng_UV-K5_Firmware/wiki/Schematic_Charger)
* [Schematic_Akku](https://github.com/ludwich66/Quansheng_UV-K5_Firmware/wiki/Schematic_Akku)



***
DP32G030 MPU // PIN-Assignment

PA03 Keypad C1
PA04 Keypad C2
PA05 Keypad C3
PA06 Keypad C4
PA07 K - UART1 TX
PA08 K - UART1 RX
PA09 Battery voltage        (opt: SPI0 SSN)
PA10 Keypad R1 + EEPROM_SCL (opt: SPI0 CLK)
PA11 Keypad R2 + EEPROM_SDA (opt: SPI0 MISO)
PA12 Keypad R3 + VOICE_0    (opt: SPI0 MOSI)
PA13 Keypad R4 + VOICE_1
PA14 Battery Current

PB06 BACKLIGHT
PB07 ST7565_??? P10                  (opt: SPI0 SSN, I2C0 SCL, UART0 TX)
PB08 ST7565_SCL P7                   (opt: SPI0 CLK, I2C0 SDA, UART0 RX)
PB09 ST7565_A0  P8                   (opt: SPI0 MISO)
PB10 ST7565_SI  P6                   (opt: SPI0 MOSI)
PB11 ST7565_RES P12 + SWD_IO  + TP14
PB14 BK4819_GPIO2   + SWD_CLK + TP13 (opt: UART2 TX)
PB15 BK1080 RF On/Off                (opt: UART2 RX)

PC0 BK4819_SCN
PC1 BK4819_SCL
PC2 BK4819_SDA
PC3 FLASHLIGHT
PC4 Speaker Amp On/Off
PC5 PTT