**Cornell University**

**CS 5424: Interactive Device**

**Lab4: Digital Timer**

**Jieneng Yang**

**Wanlin Li**

**04/04/2018**

# PART A
## # PART A
1.Blinking LEDs with Arduino

a. What line(s) of code do you need to change to make the LED blink (like, at all)?

`33.  digitalWrite(LED_BUILTIN, HIGH); `

`35.   digitalWrite(LED_BUILTIN, LOW); `

b. What line(s) of code do you need to change to change the rate of blinking?

`34. delay(1000);   `

c. What circuit element would you want to add to protect the board and external LED?

The resistor is needed to protect the circuit.

2.Digitally toggle LEDs on and off using the Arduino

a. Which lines do you need to modify to correspond with your button and LED pins?

` buttonState = digitalRead(buttonPin);`

  `if (buttonState == HIGH) `

b. Modify the code or the circuit so that the LED lights only while the button is depressed. Include your code in your lab write-up.

change the pin set up: 

`line 27 const int ledPin =  9;  `

3. Fading LEDs on and off using Arduino

a) Which line(s) of code do you need to modify to correspond with your LED pin?

Change line 19 or change pin 

`int ledPin = 9;`

b) How would you change the rate of fading?

line 31 sets the value (range from 0 to 255):   

` delay(30);`

c) (Extra) Since the human eye doesn't see increases in brightness linearly and the diode brightness is also nonlinear with voltage, how could you change the code to make the light appear to fade linearly?

Segment the loop of fading into several parts, so for example, the brightness change in 5 phase:
bright - medium bright - medium - medium dim - dim

# PART B
## Potentiometer
change `line 31 int ledPin = 9;  ` 

## Force Sensitive Sensor
a. What resistance values do you see from your force sensor?

Measure using multimeter it is very large, almost like open circuit without pressure.

b. What kind of relationship does the resistance have as a function of the force applied? (e.g., linear?)

It is almost linear and I found this theoretical value of the pressure - resistance

![](https://drive.google.com/file/d/1Z6gTqA6_CVIxvAzrg1viqGLVl44q1eQz/view?usp=sharing)
 
c. Can you change the LED fading code values so that you get the full range of output voltages from the LED when using your FSR?

To reflect to the monitor 

`void setup() {`
  `Serial.begin(9600);`
  `// declare the ledPin as an OUTPUT:`
  `pinMode(ledPin, OUTPUT);`
`}`
`void loop() {`
  `Serial.println(sensorValue);`
`}`
# Part C

a. What voltage level do you need to power your display?

3.3 - 5 V is required for my OLED display 

 b. What voltage level do you need to power the display backlight?

I don’t think OLED needs a backlight, LCD needs the backlight

b. What was one mistake you made when wiring up the display? How did you fix it?

I did not correctly wire the OLED for A4 ad A5, I first wired to A1 and A0.

c. What line of code do you need to change to make it flash your name instead of "Hello World"?

change line: `display.println("Lisa");`

and I since I used OLDE instead I used scroll function from package examples

d. Include a copy of your Lowly Multimeter code in your lab write-up.

 ` // text display tests`
  `display.setTextSize(1);`
  `display.setTextColor(WHITE);`
  `display.setCursor(0,0);`
  `display.println("Lisa");`
  `display.display();`
  `delay(2000);`
  `display.clearDisplay();`

e. Include a copy of your FSR thumb wrestling code in your lab write-up.

`#include <SPI.h>`
`#include <Wire.h>`
`#include <Adafruit_GFX.h>`
`#include <Adafruit_SSD1306.h>`

`//input of Analog sensor reading`
`int sensorPin1 = A0; `
`int sensorPin2 = A1;`
 `// initialization`
`int s1 = 0;`
`int s2 = 0;`
  `display.setTextSize(1);`
  `display.setTextColor(WHITE);`
  `display.println("Hello, world!");`
  `display.display();`
  `delay(2000);`
  `display.clearDisplay();`
`void setup() {`
`// `
`display.setCursor(0,0);`
`}`
`void loop() {`
`// input`
`s1 = analogRead(sensorPin1);`
`s2 = analogRead(sensorPin2);`
`if (s1 > s2) {`
`display.println(“Player 1 wins!”);`
`} else {`
`display.println(“ Player 2 wins!”);`
`display.display();`
`delay(2000);`
`display.clearDisplay();`
`}`
`}`
# Part D. Timer

a. Make a short video showing how your timer works, and what happens when time is up!

https://youtu.be/eo5JNayQFZg

`#include <SPI.h>`
`#include <Wire.h>`
`#include <Adafruit_GFX.h>`
`#include <Adafruit_SSD1306.h>`
 
`#define OLED_RESET 4`
`Adafruit_SSD1306 display(OLED_RESET);`
`//push button`
`int buttonPin = 2; `
`//count down`
`int i = 6;`
`// project count down for reminding people to sit up `
`// after 30 minutes of sitting in front of a desk`
`//`
 
`void setup() {`
  `display.begin(SSD1306_SWITCHCAPVCC, 0x3C); `
  `display.display();`
  `display.clearDisplay();`
  `display.setTextSize(2);`
  `display.setTextColor(WHITE);`
  `//display.setCursor(0,0);`
  `display.println("+1s?");`
    `display.display();`
 
  `delay(1000);`
    `display.clearDisplay();`
    `attachInterrupt(0, pin_ISR, CHANGE);`
  `//interupt pin`
  `pinMode(buttonPin, INPUT);`
`}`
 
`void loop() {`
  `// put your main code here, to run repeatedly:`
 
  `unsigned long timeStart = 10000;`
  `unsigned long timeNow = millis();`
  `long countDown = timeStart - timeNow;`
 
 `while(i < 0) {`
  `display.display();`
  `display.setCursor(0,0);`
  `display.setTextSize(1.5);`
  `display.println("Thank you for your Moha Today!");`
 `}`
 `//}`
 
  `// display.print...`
  `display.setCursor(0,0);`
  `display.setTextSize(2);`
  `display.print(i);`
  `display.print("s");`
  
    `display.display();`
    `i = i-1;`
  `delay(1000);`
  `display.clearDisplay();`
 
`}`
`void pin_ISR() {`
`i = 6;`
`}`
It pops a message!

b. Post a link to the completed lab report to the class Slack.

# Bonus

a. How would you change the code to make the song play twice as fast?

`int pauseBetweenNotes = noteDuration * 1.50;`

b. What song is playing?

Star Wars