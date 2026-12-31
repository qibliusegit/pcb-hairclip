# PCB Hairclip #
tl;dr ooh fun hairclip that show mood

---
This is a PCB hairclip that displays moods! It uses an ESP32-C3 hooked up to an OLED screen to show different moods, and also lets you cycle between them via two buttons.

This is my first time making a full PCB! It's something I've been meaning to do for a while but never really got to. Said PCB is also penguin-shaped, because I wanted to experiement with using SVGs in KiCAD and thought drawing a penguin wouldn't be too bad.

---
## Assembly ##
1. Get all the parts together (listed in the BOM further down)!
2. Solder everything where it's supposed to go! Follow the wiring guide to make sure everything is in the right place.
3. Flash the code in the firmware folder onto the ESP32, and you're all good to go!

---
Here are various photos of the project:
<img width="1160" height="842" alt="image" src="https://github.com/user-attachments/assets/0b67459e-25a7-4a8e-9828-5c7f914144f5" />

<img width="920" height="610" alt="image" src="https://github.com/user-attachments/assets/299be54f-7210-4f07-8725-16c8983d907b" />

<img width="921" height="657" alt="image" src="https://github.com/user-attachments/assets/fa9f10d8-b7b5-4daf-8fbb-3087e63cfa40" />

<img width="729" height="825" alt="image" src="https://github.com/user-attachments/assets/e2abcfbd-6074-4446-b554-6a81535ae471" />





---
3D Models not made by me that I used in the assembly:
[Screen](https://grabcad.com/library/1-3-oled-display-128x64-1)
[ESP-32](https://www.printables.com/model/562613-seeed-studio-xiao-esp32c3/files)

---
## BOM ##

| Part | Usecase | Cost | Link |
| --- | --- |  --- | --- |
| ESP-32 C3 | Microcontroller that displays text to the screen | $3.59 | https://www.aliexpress.us/item/3256808618948525.html |
| 1.3 in OLED screen | Displays whatever the ESP-32 outputs | $6.99 | https://www.amazon.com/dp/B0HFSCMGWD |
| Tactile switches | Changes what text is being displayed (only need 2 but this is cheapest on ali)| $2.10 | https://www.aliexpress.us/item/3256811553913650.html |
| JST Connector | For plugging in battery (only need one but this is cheapest on ali)| $3.81 |https://www.aliexpress.us/item/3256811707424311.html |
 500 milliamp lipo battery | For powering the device| $7.99| https://www.amazon.com/Winfox-Rechargeable-Connector-Bluetooth-Portable/dp/B0GDQLLF12 |
 PCB| Connects everything together! | $6.32 | jlcpcb.com |
 Solder | For connecting everything to the PCB (I own a soldering iron but not solder) | $5.99 | https://www.amazon.com/Twocorn-no-wash-tin-Lead-Electric-Soldering/dp/B0CP7QHFL6 |
 Total Cost | N/A | $36.79 | N/A |
 <img width="487" height="406" alt="image" src="https://github.com/user-attachments/assets/32db9e7f-704c-4966-b492-334d7dc42dd0" />
 


---
Made by Dhruv Ra(vinuthala), funded by [Forge](forge.hackclub.com).


