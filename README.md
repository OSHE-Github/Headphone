# Headphone
This is the GitHub repository for the [OSHE](https://oshe.io) WMTU modular headphone project.
<img width="600" height="553" alt="image" src="https://github.com/user-attachments/assets/ad4bb05d-c47f-4cd8-a6ce-aabff7be6a59" />
<br>
This project is currently a functional prototype of the modules that is separate from the headphones, which also work by themselves. In the future of this project, everything will be put together and the design will be refined.

## Overview
This project aims to design a pair of modular headphones. It accomplishes this by having different modules, interchange=able parts, and plenty of customizable features the user can tune to their preferences.

## MP3 Module
In order to use the MP3 module (given that you have everything you need), simply open `Software/MP3Module` in ArduinoIDE and upload it to your ESP32.
#### Controls
<br> The controls are as follows:
- Twist counter-clockwise to lock the system.
- Twist clockwise to unlock the system.
- Press the rotary encoder once to pause/play.
- Press the rotary encoder twice to skip.
- Press the rotary encoder three times to go to the previously played song.
- Hold the rotary encoder then release to cycle the EQ presets. As of right now, the EQ presets can be changed by the user within EQSettings.ino.
#### Hardware
The MP3 module uses the following parts (see the BOM for more details):
- PCM5102A I2S DAC.
- Adafruit SSD1306 OLED screen, we particularly have a blue and yellow kind so that the first row displays yellow and the rest is blue.
- Generic SPI SD card reader, any will do at the current stage of the project. This is subject to change when we implement the module system more closely.
- Rotary encoder.
<br>
The following pin assignments are used to connect all the parts together:

- `I2C SDA......21`
- `I2C SCL......22`
- `SD CS........13`
- `SD SCK.......18`
- `SD MISO......19`
- `SD MOSI......23`
- `I2S BCK......27`
- `I2S WS.......25`
- `I2S DATA.....26`
- `Encoder CLK..15`
- `Encoder DT...14`
- `Encoder SW...32`

#### Software
The main driving force of the MP3 module is the [Arduino Audio Tools library by pschatzmann](https://github.com/pschatzmann/arduino-audio-tools). This library is used for its MP3 decoder, ability to interface with SD cards/filesystems, how easily it can pull metadata, and ability to easily apply DSP effects, such as equalizers. The main pipeline used for MP3 playback starts with pulling files from the SD card interface and assembling them into a "playlist," then using the File returned from that in the Arduino Audio Tools library to decode it as an MP3 and fetch its metadata.
<br> <br>
As for the controls, the MP3 module (and FM Radio) uses a rotary encoder for input as this trims down the GPIO needed and physical space needed to implement it when compared to buttons. This system is implemented by polling the rotary encoder every loop. The reason interrupts weren't used for this is so that I2S packets to the DAC or I2C packets to the screen won't be interfered with. If the rotary encoder has an input, a flag is set according to which input. Additionally, a library "ButtonEvents" is used in order to simplify the handling of gestures when clicking the rotary encoder down.
<br> <br>
Additionally, there is currently a limitation in the files that the MP3 module can play comfortably at the moment. Songs with non ascii characters in the title may mess up the screen and make a loud noise when they first start playing but will then play fine. Also, some songs will crash the system for no apparent reason. This has only happened with one song, which plays fine on any other MP3 player or music player and has no other remarkable things about it. In the case of any of such faults, removing power from and then adding power back to the module will resolve the issue.
## FM Radio Module
The radio module can be used by opening `Software/RadioModule` into ArduinoIDE and flashing it to an Arduino Nano.
#### Controls
The controls are as follows:
- Twist clockwise to tune 0.1 MHz higher.
- Twist counter-clockwise to tune 0.1 MHz lower.
- Press once on the radio tuning menu to lock the device.
- Press again to unlock.
- Hold the rotary encoder down and release to enter the preset menu. Within the preset menu, twisting clockwise and counter-clockwise now change the preset frequency.
- Press in the preset menu to go to the next preset.
- Hold in the preset menu to use that preset and go back to the radio tuning menu.
#### Hardware
The radio module uses the following parts (see the BOM for details):
- RDA5807M Breakout Board.
- Adafruit SSD1306 OLED Screen.
- Rotary Encoder.

The wiring and parts chosen for the radio module was referenced from a github repository detailing the use and code needed to use the RDA5807M and RDA5807 modules at a basic level. That github repository can be referenced here: https://github.com/pu2clr/RDA5807 .
The the decision was made to use the RDA5807M due to its compact size compared to the larger RDA5807. The M variant itself also included the 32 MHz clock crystal needed for the tuning circuit, making it truly a plug and play addition for the project. From there, the FM module gets hooked up to an antenna, the audio amplifier since it lacks an onboard one, and to the microcontroller used to control the tuning. The microcontroller used for this module is an Arduino Nano, also chosen for its compactness and ease of programming through the use of the Arduino IDE programming language. Originally the tuning and presets were controlled via physical buttons which controlled presets and tuning but the decision to use a rotary encoder for FM control which was chosen and will be covered in detail in both the Software and MP3 Player sections of this report.

<br>
These parts are connected via the following pin assignments:

- `I2C SDA......18`
- `I2C SCL......19`
- `Encoder CLK..2`
- `Encoder DT...3`
- `Encoder SW...14`

#### Software
The radio module uses a library to interface with the RDA5807 radio module and the SSD1306. Due to the limited resources available on the Arduino Nano, complete screen buffers couldn't be held so a library to use just Ascii data on it had to be used. Additionally, the same ButtonEvents library that was used in the MP3Module is used here to simplify the handling of button gestures.
<br><br>
For controls, the radio module uses a rotary encoder like the MP3 module does. This allows there to be an intuitive way of tuning the radio while still allowing for gestures like holding to go to and from the preset menu.
## CAD

### Headbands
#### Materials/Parameters
The foldable (sport) headband FDM printable in PLA at 15% infill, 3-5mm thickness, and 2 wall loops. For all other parts 100% infill is recommended for optimal acoustics. Due to some issues with creep (plastic deformation) over time PTEG-CF should be used. With this material the tentative parameters are 100% infill, 4mm thickness, and 2 wall loops (somewhat irrelevant at 100% infill). This material has not been tested yet, but in theory should offer more clamping force and long-term resilience. Two 8mm M2 screws are used on each side of the sport band to attach the yokes to the band component. The studio band is unfinished and can be disregarded for now.

#### Design Variations
Currently there are two complete headband designs. One is the fixed/solid band and the other is the same design with hinges so it can be easily folded for transportation. The sport design has a small, medium, and large size.

### Ear Cups
The current ear cup options are one with a cutout for a media monitoring/UI screen and the other is a closed cup with a cartridge-style module slot. The acoustics are the same for each as the driver housings are separate from the cups on each side. The intended configuration is the screen/UI cup of the left and module cup on the right, however this can be changed based on preference. To put the ear pads on fit one section of them onto the cup and use a thin rod (the tip of a mechanical pencil works great) to work the pad lip around the edge of the cup until it is completely on. It can be easily pulled off at any point. There will be a notch in the cup brim soon so the use of a rod to work the pad on will not be necessary.

### Modules
As of now there is just one module housing that is very generic with a place for a 3.5mm aux and Molex connection point. There will be different module housings for each specific module eventually (mp3, radio, etc...).

### Driver Housings/Acoustics
Use the driver housing labeled Final Driver Housing and the gaskets next to it for the best seal. They can be assembled with a very small amount of superglue, but will friction fit for the most part. MUST randomize or space the layer seams on the gaskets when printing or the section with the seam will not fit properly. DO NOT glue the driver housing into the ear cup since if you do this there will be no way to take them apart anymore without damaging the unit. For the rear gasket on the back of the driver some hot glue can be used to enhance the seal and hold the driver more securely. To seal the front of the driver's contact with the housing use a VERY thin strand of blue tac around the edges. For deeper frequency response and balanced highs it is recommended to put a ring of high density 1/2 inch acoustic fabric (I used 1/2 inch dishwasher insulation lining fabric which works too). In addition to the foam a thin metal grating was used to retain the foam and further balance the frequency response. The recommended 40mm drivers that the housings are tuned for are linked below (others can be used in theory if they have the same dimensions, but DO NOT cheap out on the drivers as they can make or break the whole build).

[Get the drivers that we used (Amazon)](https://a.co/d/09uMJAed)

Side Sliced View of Assembled Driver Housing
<img width="1097" height="645" alt="image" src="https://github.com/user-attachments/assets/055cab4d-0abc-4347-8846-a76b046922ce" />

### Misc
For following along to build the headphones use the parts in the folder titled "Final Builds (For Now)". There are cat ears that can clip on to the top of the headband for added flair and coolness. All renditions of the design were kept and visible for documentation purposes, but the use of most of the designs are not utilized for a reason so their use is not recommended. For a band cushion and ear pads any product compatible with the Beyerdynamic DT 770 pro line can be used. This platform was referenced since it is large and comfortable as well has having a plethora of both budget and luxury options options for both band and ear pads. The link below is a budget example with both a band and ear pad set for $15 at the time of writing this.

[Get the earpads that we used (Amazon)](https://a.co/d/0gpapOUl)

## Considerations

## BOM
| Linked Item                   | Unit Price | Quantity | Total price |
|-------------------------------|------------|----------|-------------|
| Black PLA+                    |     $14.99 |        1 |       14.99 |
| TPU 95A                       |     $20.99 |        1 |       20.99 |
| 40mm Drivers                  |     $24.50 |        1 |        24.5 |
| Ear pads + Band pad           |     $15.99 |        1 |       15.99 |
| 120 Wire mesh                 |      $7.99 |        1 |        7.99 |
| Dishwasher Insulation Blanket |     $24.99 |        1 |       24.99 |
| OLED Screen                   |      $7.49 |        1 |        7.49 |
| PCM5102 DAC                   |      $8.88 |        1 |        8.88 |
| ESP-WROOM-32 Dev Board        |     $16.99 |        1 |       16.99 |
| Radio Module                  |      $8.99 |        1 |        8.99 |
| 3.5mm connectors              |      $9.99 |        1 |        9.99 |
| PETG-CF                       |     $18.04 |        1 |       18.04 |
| Arduino Nano                  |     $13.99 |        1 |       13.99 |
| Linked Item                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Unit Price | Quantity | Total price |   |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|----------|-------------|---|
| [Black PLA+ $14.99 (Amazon)](https://www.amazon.com/SUNLU-PLA-Plus-Filament-Printer/dp/B0DPM2HL5V/ref=sr_1_6?crid=2MABJ4YRP8K1P&dib=eyJ2IjoiMSJ9.Ez6EIYQ1n4ROIqjZDFElHo2H7ObpaiXnV6x89ATAiXsZV2lyR1FemzgGdxfdcR6pk4n4xl3csw1QhKZShCfundJ2KpmghCrZ2SzGWnj0p6HolIkc6XjQWwzgDatXDoH2ltsdzVTfysJpuwRu-u4ZVoUr2JjEzPXKYYeiKx-E0Q3mP1wsDf8JDlev-QXaBy8E3wH6iMoc6JKeLrozTvzByIC5sKbcapMgJW-J46a8bTs.VOquoxFRpuKV8V6gjYzGz7NqE74JfOsj65J_IkQj8NE&dib_tag=se&keywords=Black%2BSUNLU%2BPLA&qid=1797278507&sprefix=black%2Bsunlu%2Bpla%2Caps%2C155&sr=8-6&th=1)                                                                                                                                                                                                                                                                                                                                       |     $14.99 |        1 |       14.99 |   |
| [TPU 95A $20.99 (Amazon)](https://www.amazon.com/SUNLU-Filament-Flexible-Dimensional-Accuracy/dp/B0G345LZSM/ref=sr_1_4?crid=1E2WV00CNXWBP&dib=eyJ2IjoiMSJ9.PqGToeTV7Iyrg3lAfocfgfEf7LaW7ul18syPWdodvdyqW4A15qfZg4zi5ZszftNYtFY5GWF8WZVVZu59VWYiXoGWVZWeS9IocKGegY_-OGs3jFTpm4fZ9pzg2-tJfAGL_1FxsAJTOrhcZo2MzVyOAse4hBw1GgJkjcPWC6foi8H5o-Hwz5qfaM6z24eRSJkFuuJu-AHht1ww33ojRkIcF0M64Ep-AOHwW43OTcgCfUM.Py3_tSUG5DVuuYZo5SpJ5o6aMYOwfDm00OEtXp2v91Y&dib_tag=se&keywords=Black%2BSUNLU%2Btpu%2B95A&qid=1797278472&sprefix=black%2Bsunlu%2Btpu%2B95a%2Caps%2C198&sr=8-4&th=1)                                                                                                                                                                                                                                                                                                                 |     $20.99 |        1 |       20.99 |   |
| [Drivers $24.50 (Amazon)](https://a.co/d/09uMJAed)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |     $24.50 |        1 |        24.5 |   |
| [ Ear pads + Band pad $15.99 (Amazon)](https://a.co/d/0gpapOUl)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |     $15.99 |        1 |       15.99 |   |
| [120 Wire mesh $7.99 (Amazon)](https://www.amazon.com/Stainless-Steel-Screen-Filter-Filtration/dp/B09KRS5F7T/ref=sr_1_3?crid=2UJ473M4E0O3Y&dib=eyJ2IjoiMSJ9.xdjcRPPHoc8SkMYoTxlOji-xuB9djB_KC_wxE36iP3amv3XcENporQRZY6dRtXroCZgZAWxZRwbgX_dE1rCaC0GdyE0Vzocrp137wp0246dpu2BtYn9cftrem_GIvx14o1-AyJ9AXHqY_SwHHIavz3_9fC6hiAbJPOjiPbFKTkKggcFxBpLIKZyDlV804t9Za2Zmqms1NqrMdRl4Mp3g_gsGoEGpbpGNZY9DwjbBxzI.UIRUWJlcYR2XgBColx5jaxlndGNv0KbQdTbgJzfa6Q8&dib_tag=se&keywords=304%2BStainless%2BSteel%2BWoven%2BWire%2BFine%2BScreen%2BMesh%2BSteel%2BWoven%2BMesh%2Bfor%2BFilter%2BMesh%2C%2BFiltration%2BCloth%2B(1%2C%2B120%2BMesh%2C%2B30X100CM)&nsdOptOutParam=true&qid=1797278416&sprefix=304%2Bstainless%2Bsteel%2Bwoven%2Bwire%2Bfine%2Bscreen%2Bmesh%2Bsteel%2Bwoven%2Bmesh%2Bfor%2Bfilter%2Bmesh%2C%2Bfiltration%2Bcloth%2B1%2C%2B120%2Bmesh%2C%2B30x100cm%2B%2Caps%2C171&sr=8-3&th=1) |      $7.99 |        1 |        7.99 |   |
| [Dishwasher Insulation Blanket $24.99 (Amazon)](https://www.amazon.com/Dishwasher-Insulation-Tafbrik-Thickness-Padding%EF%BC%8824%E2%80%B3/dp/B0DGG5V1ZN/ref=sr_1_14?dib=eyJ2IjoiMSJ9.E4-xS63lh8-ZxywcFU2uTFt5Y4usF5FD6gNmXmuQhzr7ijW98vozSCi4gi48GOYHk-d4iGQ96MgT_eWMld7fd_CLsLjTvzhJ_ZVRy3hk3hz4uwRk27fsF0wrhAwSerUZPLkoP1QGGq94e7-EJ__6aGKxGvEFcp5-L9lEph7IwWeM3YrBJbQkC9mWyJDdqjKsMZU9s6IFP7u8KWYKk4f4-E9gK8fZs6uDn-zN1149-MhezkxLozQu99IQylPHm0vnyH_vd_D5IzKRPtOHlOHqzKbULrGC9rO-4dMC2mtE1mk.Kuiy-Z3N_2nc6GxW-FhRdw8YCL7dDCKGsPSNioLwb2c&dib_tag=se&keywords=thick%2Bdishwasher%2Binsulation%2Bblanket&qid=1797278099&sr=8-14&th=1)                                                                                                                                                                                                                                                   |     $24.99 |        1 |       24.99 |   |
| [OLED Screen $7.49 (Amazon)](https://www.amazon.com/DIYmall-Serial-128x64-Display-Arduino/dp/B00O2LKEW2?tag=bingshoppinga-20&linkCode=df0&hvadid=80676876079872&hvnetw=o&hvqmt=e&hvbmt=be&hvdev=c&hvlocint=&hvlocphy=110887&hvtargid=pla-4584276352291930&hvocijid=4030366176574705372-B00O2LKEW2-&hvexpln=0&th=1)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |      $7.49 |        1 |        7.49 |   |
| [PCM5102 DAC $8.88 (Amazon)](https://a.co/d/0gsRElw4)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |      $8.88 |        1 |        8.88 |   |
| [ESP-WROOM-32 Dev Board $16.99 (Amazon)](https://a.co/d/0a9hE1nE)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |     $16.99 |        1 |       16.99 |   |
| [Radio Module $8.99 (Amazon)](https://www.amazon.com/Rakstore-Stereo-RDA5807M-Wireless-RRD-102/dp/B09M6QSTSF?crid=2Y21AEFTH0W7I&dib=eyJ2IjoiMSJ9.ItkvaRmZ95oKU8sULD_wHae7DfWtuBJOPHxgDqrDNAwapRaQ6gYzgpXOeU0HwGNeDrC7eNxuy20q2kmtI-k2JDAlaWyni3aAyaPgVjyYUqMjuSHPuEM3-xQ4tqfWzpFQtE8WAEXFavML5yyKHX1y2A.cUUue0LAeBcVpi6ww5SC0EuPEt2LUny4dc6HKzBJDbE&dib_tag=se&keywords=RDA5807M&qid=1791732090&s=electronics&sprefix=rda5807m%2Celectronics%2C154&sr=1-2)                                                                                                                                                                                                                                                                                                                                                                                                                                 |      $8.99 |        1 |        8.99 |   |
| [3.5mm connectors $9.99 (Amazon)](https://a.co/d/08oeTAB9)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |      $9.99 |        1 |        9.99 |   |
| [PETG-CF $18.04 (Amazon)](https://www.amazon.com/SUNLU-Carbon-Fiber-Filament-1-75mm/dp/B0FVRX858K/ref=sr_1_4?dib=eyJ2IjoiMSJ9.LoxWgykcDkvF0IsOsSER6lWHdM0JeHKLFhD6KuwdkdfpxuMdv_53pdT8e9rHjUTxiZQiVYgNXx_pgXa5llgsbELDCUtW2GxgjWpQ2LDlBB33PwxUfZ7-KYE6RCWUEkdF0-WpBM_AM9ThFT-eyXUFxSJDpSEK3-_Dt45dGmCp381U9wNbKCTCp71oUHZAt9fx-tOaUNn2q46j-lJ3_YSkIZZ84OsTr1KZAODSpmjfuBw.rNG4sGPPEQ6KnhOZmIWhrDC3VJIIxafhp46-4gAWH2k&dib_tag=se&keywords=sunlu%2Bpetg%2Bcf&qid=1794773347&sr=8-4&th=1)                                                                                                                                                                                                                                                                                                                                                                                                    |     $18.04 |        1 |       18.04 |   |
| Arduino Nano                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |     $13.99 |        1 |       13.99 |   |
