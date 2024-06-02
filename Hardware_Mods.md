# 1. Sound

<img width="600" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/7e408fac-2379-46d8-a14e-c20e10f2b681">
<br>
<img width="226" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/1966ea51-a752-442b-9111-7994c802b85f">
<br>

1. violet ⇅ 1nF (Part 526)<br>
2. red ⇅ 1µF (Part 528)

Picture of the original Speaker AEC 16Ω / 1W / Diameter 36mm<br>
<img width="200" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/4031ce96-7302-4f5e-b03c-41d835e79f2a">


[YouTube Quansheng UV K5 Poprawa audio Audio Fix](https://www.youtube.com/watch?v=DYbe7PVnCsc&t=5s)

***

<img width="600" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/0581399f-fdf2-41b6-971d-51a20a20e985"><br>
<img width="600" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/40b9697b-411f-4a08-8b09-2bf3b42278ac">
<br>
who did it?<br> 
Matteo?<br> 
BK7IKD<br>
<br>
[YT-Video "Quansheng uv-k5 - audio Hi-Cut (1nF capacitor) hardware mod. AirBand test." from Andrzej Kuczwara](https://www.youtube.com/watch?v=j4ccuYOg2NU)
<br>
# 2a. Add possiblity to use USB-PD-Cable (USB-C-to-USB-C) <br> or USB-A-to-USB-C-Cable

Insert 2 resistors of 5.1 kΩ each from ground to the CC pins (A5 / B5). This hack requires a good eye and good nerves ;-)<br>
Wiring the two configuration pins CC with 5.1kΩ resistor signals the PD charger that it can apply 5V.<br> Without this resistor-combination, no voltage is applied.
<br>
<br>
<img width="600" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/e0ee1d09-cb92-4150-912b-c4f917b5ea79">

<br>

USB-C Port |  |  |  |  |  |  |  |  |  |  |  | USB-C
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Soldersite  | **GND**| Vbus | **CC** | SBU | bD- | aD+ | aD- | bD+ | **CC**  | SBU | Vbus | **GND**
  |▮ ▮|▮ ▮|▮|▮|▮|▮|▮|▮|▮|▮|▮ ▮|▮ ▮
  |   ┃  |   | ┃ |  |  |  |  |  | ┃ |  |  | 
  |   ┃  |  | 5,1kΩ  |  |  |  |  |  | 5,1kΩ |  |  | 
  |   ┃  |    | ┃ |  |  |  |  |  |┃  |  |  |
  |   ┗  | ━ |┻| ━━ | ━  | ━  | ━  | ━ | ┛  ||  | 


<img width="203" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/eaa41ae1-d6f2-45a1-b253-70a95c51df99">


<img width="600" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/79a76a31-6c8b-4c9c-968b-cb66362b6c9a">




↧↥ ⇅ 
# 2b. USB-C Mod with Custom Made Flex-PCB
Source: Telegram, 2023-09-11<br>
User: Matt<br>
<img width="600" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/e73ad10c-0d25-4bda-bcbf-4dd7bc76af3b">


***
# 3. Fix Solder-Blob on PCB 1.4<br>
Source: Phil McAllen<br>
1.Step: Carefully lift the display frame<br>
<img width="200" alt="image1" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/c6e33274-da76-43e6-9520-f623f301dacb">
<img width="200" alt="image2" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/1332a5bf-f9f5-43d3-a526-b74b5d646287">
<img width="200" alt="image3" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/b3d8c4aa-ed2d-4d4d-8ea6-71ab69709814">
<img width="200" alt="image4" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/b68ba22c-3bd9-40f9-9e4b-fe97394f0a93">

<br>
<br>
2.Step: Check PCB and clean this Bridge (see next section too)<br>
On PCB 1.4 is a Trace between Cap and Connector, Solder-Blob is in this Version not a Problem!<br>
<img width="270" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/264cbef6-2982-4494-9741-3474fcc22967">
<img width="300" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/6ea1a9f7-49de-4b7e-82e9-ad5d1ebee52d">

***

# 4. Fix Sound-Connector Soldering Blob
Source: Telegram RU, 2023-12-21<br>
User: SochiFix, Erik S<br>
Descryption: on many devices are soldering-blobs between connector and capacitor found<br>
<img width="300" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/b28a66ef-e3dc-4fc4-bef6-713f0ea7dc99">
<img width="200" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/081157d4-3af1-4204-a3a1-b3f15b13db9c">
<img width="150" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/dc3dda70-b349-4798-874b-f11f3bed8276">
<br>
<img width="600" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/4790ffa7-fc27-4366-b0e5-59f4b61a3ca1">

***

# 5. Fix Power failure with external Handset (warming Speaker with DC on Output) or Unwanted busy channel lockout effect on external PTT.
Source: Telegram, 2024-02-15<br>
User: .. / .... .-- . / .--.---.--.-.. .
Thanks for  Comment from User EGZUMER:
"To be precise, the direct cause of heating is the shorting blob, no short - no heating, although the capacitor
will fix it too. The actual issue that capacitor fixes is unwanted busy channel lockout effect on external PTT."
<br>
1: On PCB 1.4, desolder first resistor (510 0 Ohm)<br>
2: Mount a 100µF 16V Tantal Capacitor (Size: 6032-25)<br>
<img width="300" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/f3e7e967-e66e-48ca-91d7-4f2cfba973b2">
<br>
<br>
OR
<br>
<br>
1: On PCB 1.?, Cut Trace between Capacitor (516 empty)<br>
2: Mount a 100µF 16V Tantal Capacitor (Size: 6032-25)<br>
<img width="200" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/81036d27-7d06-41d5-a846-9507c671cecd">
<img width="200" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/e18f8fa2-5729-4324-9031-51aeb6cd4521">
<img width="200" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/fdf8dd60-0e00-40ac-9571-3767aeca7eeb">

***

# 6. Implement Si4732 Daughter board to QS-Radio
Source: Telegram, 2024-02-26<br>
User: Teda (Dario IV3NFC)<br>
YT: https://www.youtube.com/shorts/vjpNC3NNJBk
<br>
[ALI](https://de.aliexpress.com/item/1005006603092025.html?srcSns=sns_Copy&spreadType=socialShare&bizType=ProductDetail&social_params=21401225848&aff_fcid=a259fa3936054e09a9f210c6ff2b1350-1708982857586-00512-_mOkeTDs&tt=MG&aff_fsk=_mOkeTDs&aff_platform=default&sk=_mOkeTDs&aff_trace_key=a259fa3936054e09a9f210c6ff2b1350-1708982857586-00512-_mOkeTDs&shareId=21401225848&businessType=ProductDetail&platform=AE&terminal_id=758e48bf62c742c2af1adeac23c43bc8&afSmartRedirect=y&gatewayAdapt=4itemAdapt)
<br>
<img width="200" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/ca39893c-5ea9-4916-953c-8fd613a91fae">
<img width="200" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/ec1d18cc-e58a-4326-b19a-33594c246a31">

# 7. Implement Si4732 Flexboard to QS-Radio
Source: Telegram DEV, 2024-04-21<br>
User: R<br>
ALI: https://de.aliexpress.com/item/1005006850820263.html
ALI:https://a.aliexpress.com/_EzYzHeF
<img width="285" alt="image" src="https://github.com/ludwich66/Quansheng_UV-K5_Wiki/assets/12202733/2c1da015-1775-4bd6-ab18-fea2bd0afb52">

# 8. 27Mhz / 11m Band Modification Manual
Source: Telegram EN DEV, 2024-09-29<br>
User: N5SIM<br>

[Complete Hardware Modification Manual for 27MHz/11m Modification](https://github.com/ludwich66/Quansheng_UV-K5_Wiki/blob/main/hardware/Quangsheng%2027Mhz%20mod%205_6_24%20V2C.pdf)

[Needed Firmware](https://www.dropbox.com/scl/fi/ot82e4blfsyyk7rttcya9/27MHz_IJV3.14.zip?rlkey=kljbtkpgicjlkvf3hwr4h0wdd&dl=0)

[Firmware Manual](https://www.dropbox.com/scl/fi/2cer713dzszrggxdhkpf9/Quansheng_UV-K5_-_Manual_Firmware_IJV_-_Eng-Vertical.pdf?rlkey=qugnkw7ygtlctr68zhg68bwsu&dl=0)

