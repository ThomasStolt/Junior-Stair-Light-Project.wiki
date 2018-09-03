
This is based on some very cheap LED stripes from "Xinban LED Neonlights", purchasable on the internet for about 9€ for 8 stripes, each 30cm long. They look like this:

![](https://github.com/ThomasStolt/Junior-Stair-Light-Project/blob/master/images/IMG_2182.jpg)

One problem we had here was that the GND connection of the stripes were all connected to GND at the power supply, hence we had to switch/dimm the positive line and I had to come up with a very quick and dirty dual transistor switching circuit, that seems to do the job.

Here is the very basic schema:

![](https://github.com/ThomasStolt/Junior-Stair-Light-Project/blob/master/images/Bildschirmfoto%20vom%202018-04-16%2023-10-50.png)

This is basically the circuit for step number 13. At the label "Step_13a" the signal from the Arduino Pin comes in. This will then be transformed to a 12V signal by the two transistors. At the label "Step_13" there will be the Anode of the LED stripe connected.

That way we can use the Arduino pin to switch on or off the LED, as well as use some libraries to create a dimming effect.

I connected two PIR sensors to A6 and A7 of the Ardunio Nano. There is an option for a pull-down resistor in the circuit built in, but it worked fine for me without them.

