# Headphone
This is the GitHub repository for the OSHE WMTU modular headphone project.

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

#### Software
The radio module uses a library to interface with the RDA5807 radio module and the SSD1306. Due to the limited resources available on the Arduino Nano, complete screen buffers couldn't be held so a library to use just Ascii data on it had to be used. Additionally, the same ButtonEvents library that was used in the MP3Module is used here to simplify the handling of button gestures.
<br><br>
For controls, the radio module uses a rotary encoder like the MP3 module does. This allows there to be an intuitive way of tuning the radio while still allowing for gestures like holding to go to and from the preset menu.
## CAD

### Headbands
#### Materials/Parameters
First try, solid headband to learn elasticities of various infills, thicknesses, wall loops, and materials. Settled around 15% infill, 3-5mm thickness, and 2 wall loops for PLA. Due to some issues with creep (plastic deformation) over time the transition to PTEG-CF was made. With this material the tentative parameters are 100% infill, 4mm thickness, and 2 wall loops (somewhat irrelevant at 100% infill).

#### Design Variations

### Ear Cups

### Modules

### Driver Housings/Acoustics

### Misc

## Other Features

## Considerations
