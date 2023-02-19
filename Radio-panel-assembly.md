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

First peel off possible protective plastic from the segments, and place them in the marked places on the circuit board, paying attention to the orientation of the decimal points. Here again it is very good practice to solder just a few pins first, to check that everything aligns together, as the pin holes are a bit loose, and it is possible to solder the segments offset from each other. So solder diagonally one pin from the left side toop row, and the opposite end pin from the bottom row, for each segment module. 

![image](https://user-images.githubusercontent.com/2587818/219943760-cea186cc-01fa-44f8-949b-ed75c1fa667c.png)

Once you are done, flip the board over, check that the numbers line up with each other, and adjust if needed, by melting the solder joints while gently pushing the modules where they should be. It helps if you hold your non-solder hands fingers over the "gap" between the two. 

When you are satisfied with alignment, carefully solder the rest of the pins, and locate the encoder on your desk.

![image](https://user-images.githubusercontent.com/2587818/219946377-f5e5e036-562a-4972-9224-79ef2d7f852a.png)

## The Encoder

Carefully inspect the legs of the dual encoder so that they are not bent, and by gently squeezing the thicker solder lugs on the sides, align the legs to the circuit board holes, and push the component in place. All legs should go through their assigned holes, and the component should sit flat against the board. Again, flip the board over, and solder first one of the two thicker legs, see that the encoder sits straight up on the board, and solder the other structural leg and the signal pins. 

![image](https://user-images.githubusercontent.com/2587818/219948951-06ed6ace-aebc-4ca4-8d37-e81403667faa.png)

## Assembly

We are now done soldering, so you can turn off the iron, and once more inspect that we did not miss any of the joints.

![image](https://user-images.githubusercontent.com/2587818/219949067-b71d3f4b-1a45-446d-bdef-4e01d9b48562.png)

At this point it makes sense to push the ziptie through the two slots on the top edge of the circuit board. IT's going to serve as a strain relief for the often fragile USB port on the arduino. We will just insert it to the slots now, because it is easier before we mount the panel in place, but we will be tightening the tie in the end.

![image](https://user-images.githubusercontent.com/2587818/219950200-86efb224-7d5c-4f94-8f33-c35999d090cc.png)

Find the two smaller black frames and insert them over the 7-segment displays, with the wide border facing up. away from the circuit board. Place the circuit board the digits facing up, and the black frames inserted over numbers, and flip the panel upside down in your hand. Insert the two dark acrylic rectangles over the holes on the panel, and place the two button caps over their holes. 

Locate the two button caps - the frequency swap button and the round "test" button, and feel the round pad on their bottom side. The bottom should be smooth and flat, but sometimes due to the support structure added by the 3D printing process, there might be little bumps. Those might interfere with the rubber actuator of the switch on the circuit board, so if there are uneven little bumps, you can use fine sandpaper to smooth them out.

![image](https://user-images.githubusercontent.com/2587818/219955266-3a5ce493-b345-45da-9898-06088de6ae96.png)

Place the buttons on their slots on the panel and take a short break and congratulate yourself. We are almost done!

![image](https://user-images.githubusercontent.com/2587818/219955316-a3726631-c4cf-474a-9a58-2b2c77e2f847.png)

Now, from the M3 screws, locate one that is shorter than the others and set it aside. 

The next step can be a bit tricky, as the black frames might fall out from the segments when you tilt the pcb upright, and on the panel, the buttons and acrylic windows fall out if you tilt the too much. So you want to carefully place the encoder shaft through the hole in the panel, and try to align the panel's nylon standoffs with the pcb holes, without dropping the parts. Or you can try holdin the black display frames from the sides with your fingers to prevent them from falling, and just place the pcb lopsided over the panel.

![image](https://user-images.githubusercontent.com/2587818/219956521-67fd09b3-f613-4504-8fca-e24a56bce193.png)

Once you have the panel and pcb against each other, and all acrylic windows and buttons in their correct places, use the shortest screw to fasten the PCB to the panel via the center hole. This secures everything and you can breathe again. Turn the panel around and test that both buttons work well, and you get good tactile feel. If the buttons don't have a good "click" or if they get stuck, open the  panel again and see if you still had some residue from the print supports on the button caps.

The last things in the assembly are attaching the large black frame around the circuit board, and attaching the usb cabl4e. Attach the frame with the remaining screws on the corners.

![image](https://user-images.githubusercontent.com/2587818/219956984-d1a1311d-187c-48f3-8ffc-5b488abeb60c.png)

Insert the USB cable to the arduino, and route it along the black line, making sure you don't cause any stress by pulling the cord. Lock the wire in place with the ziptie,

![image](https://user-images.githubusercontent.com/2587818/219957148-f9dc293b-9498-478e-9765-228dd8973f5f.png)

![image](https://user-images.githubusercontent.com/2587818/219957675-e1304941-2e33-44ec-a598-82f24eee1371.png)

Your Arduino should be already flashed with the MobiFlight firmware and it should show two seven segment displays, two encoders, three buttons and backlight pin. These can next be assigned to simulator functions, depending on your aircraft of choice.

