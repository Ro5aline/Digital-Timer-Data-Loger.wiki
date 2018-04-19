# Data logging with Rpi and Arduino
Group Member:
Lisa Li wl598

Mana Yang jy762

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

Video Demo of the project:

https://youtu.be/kmN7mVrI-zQ