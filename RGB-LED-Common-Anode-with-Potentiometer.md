Code: https://github.com/JohnNemec/arduino/tree/master/rgbledpot

This project used a potentiometer ripped from an old CD Walkman, which includes 5 pins rather than the standard 3 (in the kits that I've seen). I began by soldering wires to the pot as shown in the pictures below. You can also view my [Hobby Electronics: Audio Potentiometer connected to Arduino](https://youtu.be/PKunm7zg34s) video. Using those wires, connect the GND and PWR to the breadboard ground and power rails. Finally, the center serial connector connects to the Arduino A0 pin. Don't forget to connect the breadboard power rails to the GND and 5v Arduino pins.

Next, the LED. I have the Common Anode type and everything assumes you do as well.

* Connect the long lead to the power rail.
* Connect the R, G, and B leads to a 330 resistor and then to PWM pins on the Arduino. I chose pins 11, 10, and 6 respectively

That's it!! Take a look at the finished product https://youtu.be/LJK9u_PMehs 

When run, the code will light up the RGB LED based upon the setting of the potentiometer. Turning 'more voltage' will change the color from red through white. Opening the Serial Monitor, and setting the baud to 9600, you should see the voltage amount as well as the selected color. The audio potentiometer seems pretty accurate, but distance between each color should allow for many other potentiometers. 

![Full View of Arduino and Breadboard](images/rgbledpot1.JPG)

![Audio Potentiometer with Soldered Wires](images/rgbledpot2.JPG)

![Closer look at the breadboard wire setup](images/rgbledpot3.JPG)

![Closer look at the Arduino wire setup](images/rgbledpot4.JPG)
