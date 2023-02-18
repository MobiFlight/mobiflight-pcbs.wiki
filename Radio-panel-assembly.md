# MobiFlight 737-style COM-radio assembly

This tutorial gets you through the assembly of the [radio panel](https://shop.mobiflight.com/product/b737-radio-module) available at the MobiFlight shop. The radio design will be released as open hardware here on github, but I want to release the files as a [KiCad](https://www.kicad.org/) project, that is the leading open source circuit design program, with the hope of encouraging collaboration for improvements and also more community designs.

### Before you start

To assemble the radio, you need basic soldering skills, some patience, and a soldering iron and solder, possibly flux, a 3mm and 1,5mm allen key (hex) tools, and side cutters (or scissors, to cut the ziptie).

![image](https://user-images.githubusercontent.com/2587818/219873702-aae9e5fa-9090-4cb8-a54c-bb7a222b3f08.png)

### Contents of the kit

The kit comes with a front panel for the radio in dark gray finish (RAL7024), which does match the real 737 RAL7011 well in practice. The panel itself is made of acrylic sheet, and It has a matte clearcoat to protect against scratches, but naturally sharp and hard objects can scratch it. The knobs and buttons are 3D printed with resin, which is painted and treated with similar clearcoat.

To inspect your kit, you should have the following items:

 1. The panel and two dark acrylic rectangles intended for the "display windows" of the panel
 2. A white circuit board with leds and other components preinstalled
 3. Four 7-segment display modules of 3 digits each
 4. One large and two smaller 3D-printed black frames that work as light blockers for the backlighting leds
 5. One Arduino Pro Micro microcontroller module
 6. One dual rotary encoder and two matching knobs in gray
 7. Two button caps: One for the frequency swap button, and another for the "test" button
 8. Usb cable, 5 M3 hex screws, and a zip tie to use as a strain relief for the usb cable

## Soldering the Arduino

The very first thing that we need to do is to solder the Arduino with two rows of pin headers onto the backside of the circuit board. This is clearly marked with a picture of the Arduino, the picture also shows the orientation. We start by inserting one of the pin headers on one of row of holes on the same side where we have the picture of the Arduino.

![image](https://user-images.githubusercontent.com/2587818/219903036-ad88eae3-e013-4e18-ac15-1001889d7235.png)

Flip the board around and try to place it on a table so that the pin header pins are still in the holes. You might also want to try to make the pins sit as straight in the holes as possible, but this can be tricky, as the pins wobble quite a bit easily. This is why we first solder just one pin.

Once you have soldered one pin on the end, turn the board around and see if the row of pins is straight, at around 90 degree angle to the circuit board surface. If it is crooked, it is easy to hold the pin header from the OTHER pins from the back, heat up the soldered pin, and straighten the pin header and wait for it to cool down.

Then do the same for the other pin row. First solder ONE pin, flip it around, and test that the Arduino fits on the pins. If the pins are crooked and you cannot insert the arduino, again heat up the one soldered pin, and insert the Arduino while the pins.

Now, repeat the same for the Arduno itself - it is good to again solder one pin first, and see that the Arduino sits more on the tips of the pins rather than on the bottom, as very long pins make it harder to solder.

![image](https://user-images.githubusercontent.com/2587818/219903300-885b6e3a-4a2e-40f6-8948-5f1aac115f93.png)

## Seven segment displays

First peel off possible protective plastic from the segments, and place them in the marked places on the circuit board, paying attention to the orientation of the decimal points. Here again it is very good practice to solder just a few pins first, to check that everything aligns together, as the pin holes are a bit loose, and it is possible to solder the segments offset from each other. So solder diagonally one pin from the left side toop row, for example, and the opposite end pin from the bottom row, for exaple. 
