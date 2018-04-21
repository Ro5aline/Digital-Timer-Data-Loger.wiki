**Cornell University**

**CS 5424: Interactive Device**

**Lab5: Data logging with Rpi and Arduino**

**Jieneng Yang**

**Wanlin Li**

**04/04/2018**
## Part A. Writing to the Serial Monitor

a. Based on the readings from the serial monitor, what is the range of the analog values being read?

The range is 0 -1023

b. How many bits of resolution does the analog to digital converter (ADC) on the Arduino have?

The resolution is 10 for ADC.

## Part B. Voltage Varying Sensors

1. IR Distance Sensor

a. Describe the voltage change over the sensing range of the sensor. A sketch of voltage vs. distance would work also. Does it match up with what you expect from the datasheet?

From my practice, the voltage first increases then decrease over a distance.From the Data Sheet, we have this diagram illustrates the relationship between voltage and distance.


2. Accelerometer

a. Include your accelerometer read-out code in your write-up.

## Part C. Count/Time-Based Sensors

Rotary Encoder

## Part D. Design your logger

a. How many byte-sized data samples can you store on the Atmega328? 
It stores 1024 byte-sized data samples.

b. How would you get your analog data from the ADC to be bite-sized?
Since a byte is 8 bits, can read every 8 bits and then do the conversion. Or to use struck in C which is what we have implemented in the lab.

After we have implemented basic designs with the OLED display, we are moving on to build a wifi connected IOT device with a server running under Cornell network. This design is built to simulate the 80s arcade game, users can play this pong game and interact with other players under wifi network, the project is built in groups of 2 with 2 devices, so can be tested out for playing with both AI and real person.
![](https://github.com/Ro5aline/Etch-Sketch/blob/master/IMG_1813.JPG)

a.Use the lab camera or your own camera/cell phone to record and upload a short demo video of your logger in action.

Video Demo of the project:

Explained demo
https://youtu.be/kmN7mVrI-zQ

2 Players version demo
https://youtu.be/CV4msKm59q0