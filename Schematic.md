# K5 - KiCad-Source
"Quality depends on the community!"
<br>
The complete circuit diagram was created in the following steps.
Desolder and measure components (Parts List).
Grinding the four copper layers of the PCB with trace analysis.
Creating the schematic as a network.
Optimize the schematic structure of the functional groups.
<br><br>
<img width="600" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/b8c010d8-d9c7-40ee-bf95-8e70369bd27b">

[mentalDetector ReversingPCB1.4 / Full Schematik](https://github.com/mentalDetector/Quansheng_UV-K5_PCB_R51-V1.4_PCB_Reversing_Rev._0.9)

***
**Old Stuff**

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

PA03 Keypad C1<br>
PA04 Keypad C2<br>
PA05 Keypad C3<br>
PA06 Keypad C4<br>
PA07 K - UART1 TX<br>
PA08 K - UART1 RX<br>
PA09 Battery voltage        (opt: SPI0 SSN)<br>
PA10 Keypad R1 + EEPROM_SCL (opt: SPI0 CLK)<br>
PA11 Keypad R2 + EEPROM_SDA (opt: SPI0 MISO)<br>
PA12 Keypad R3 + VOICE_0    (opt: SPI0 MOSI)<br>
PA13 Keypad R4 + VOICE_1<br>
PA14 Battery Current<br>
<br>
PB06 BACKLIGHT<br>
PB07 ST7565_??? P10                  (opt: SPI0 SSN, I2C0 SCL, UART0 TX)<br>
PB08 ST7565_SCL P7                   (opt: SPI0 CLK, I2C0 SDA, UART0 RX)<br>
PB09 ST7565_A0  P8                   (opt: SPI0 MISO)<br>
PB10 ST7565_SI  P6                   (opt: SPI0 MOSI)<br>
PB11 ST7565_RES P12 + SWD_IO  + TP14<br>
PB14 BK4819_GPIO2   + SWD_CLK + TP13 (opt: UART2 TX)<br>
PB15 BK1080 RF On/Off                (opt: UART2 RX)<br>
<br>
PC0 BK4819_SCN<br>
PC1 BK4819_SCL<br>
PC2 BK4819_SDA<br>
PC3 FLASHLIGHT<br>
PC4 Speaker Amp On/Off<br>
PC5 PTT<br>