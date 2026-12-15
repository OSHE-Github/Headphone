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
| Linked Item                   | Unit Price | Quantity | Total price |   |
|-------------------------------|------------|----------|-------------|---|
| Black PLA+                    |     $14.99 |        1 |       14.99 |   |
| TPU 95A                       |     $20.99 |        1 |       20.99 |   |
| 40mm Drivers                  |     $24.50 |        1 |        24.5 |   |
| Ear pads + Band pad           |     $15.99 |        1 |       15.99 |   |
| 120 Wire mesh                 |      $7.99 |        1 |        7.99 |   |
| Dishwasher Insulation Blanket |     $24.99 |        1 |       24.99 |   |
| OLED Screen                   |      $7.49 |        1 |        7.49 |   |
| PCM5102 DAC                   |      $8.88 |        1 |        8.88 |   |
| ESP-WROOM-32 Dev Board        |     $16.99 |        1 |       16.99 |   |
| Radio Module                  |      $8.99 |        1 |        8.99 |   |
| 3.5mm connectors              |      $9.99 |        1 |        9.99 |   |
| PETG-CF                       |     $18.04 |        1 |       18.04 |   |
| Arduino Nano                  |     $13.99 |        1 |       13.99 |   |
