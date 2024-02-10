# A tutorial to Arduino Uno R3 Microcontroller

# Introduction
Every aspect of our lives is permeated with the presence of the Internet of Things (IoT), from something as small as monitoring doorbells, to something as large as environmental monitoring and agricultural automation.  Essentially, they are just machines capable of collecting and exchanging data. Based on the data they receive, they can make appropriate responses. Arduino Uno R3 is a microcontroller that enables you to achieve a qualitative leap in the field of IoT, from zero to one. In other words, by learning to use Arduino Uno, you can start from a board and create a project capable of collecting environmental data and providing feedback in the physical world.

## Background of Arduino
<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/NZArduinoLogo.png" width="500">
When people mention Arduino, it always contains two parts: a programmable integrated circuit board and a software used for programming it, which is the Arduino IDE. The hardware part of Arduino is open-source, allowing anyone to view its circuit diagrams and BOM(Bill of Materials). Users can even modify or create their own board based on the public information. The software part of Arduino is also open-source, with many existing libraries and finished projects available for use. The open-source nature of the software means that users do not necessarily need to use Arduino's own microcontroller to utilize their IDE. The dual open-source nature of both hardware and software makes Arduino a system with diversity and flexibility, and it is also the reason why this community has millions of users.

## Why choose Arduino Uno
In the Arduino ecosystem, there are many development boards, modules and shields, and this article mostly focuses on Arduino UNO R3, which is the most suitable for beginners, with complete functions and the most used development board. 

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/NZArduinoPIN.jpg" width="500">
The Arduino Uno R3 is a microcontroller board based on the ATmega328P chip and is one of the core products of the Arduino family. This board has 14 digital input/output pins, of which 3,5,6,9,10,11 can be used as PWM outputs，6 analog inputs, a 16 MHz ceramic resonator used to provide a stable clock signal to the microcontroller, a USB connection, a power jack, an ICSP header and a reset button. 

Here's why people choose the Arduino Uno R3:

1. Flexible power supply: Users can power the board by connecting it to a computer with a USB cable or using a 12V AC-to-DC adapter or simply just use battery and connect to Vin pin to power it.
2. Easy connection: The Arduino Uno is easily connected to the computer system via a USB port. This can be used both to power the board and to connect as a serial device.
3. Microcontroller Flexibility: The ATmega328 chip can be replaced or removed in case of damage or malfunction, and it costs only a few dollars to do sp. This is a flexibility that is not offered by all Arduino boards.
4. Stable power output: Pins on the board provide a stable 5V power supply, and digital and analog pins are used to regulate the voltage supply on the board.
5. Community Support: Because of its simple design, the Arduino Uno has extensive user and community support.
6. Hardware compatibility: The Arduino Uno is capable of interacting with many hardware components, including extension bluetooth, sensors, displays and more.
7. Price factor:  Compared with other boards, Arduino uno R3 is cheap, and even if it is broken, it can be repaired by replacing the chip, so it has become the first development board for many new users.

## How to start using Arduino Uno R3
<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/NZArduinoIDE.png" width="500">
Assume that you already have an Arduino Uno R3, if this is your first experience with the Arduino, at this moment you should go to download a Arduino IDE (here is the link https://www.arduino.cc/en/software), select the appropriate installation package based on your system (Windows, macOS, or Linux), follow the installation instructions provided on the website. 
Use the USB cable to connect your Arduino Uno R3 to your computer. Your computer should recognize the connected Arduino Uno R3 board and install any necessary drivers automatically. 

When the installation is complete, open your Arduino IDE and go to *Tools > Board* and select *"Arduino Uno"* from the list of available boards. Then, go to *Tools > Port* and choose the port that corresponds to your Arduino Uno. The port will vary based on your operating system and the specific USB port you're using on your computer. 


## Arduino Uno "Hello World"
There are many existing test example codes in the IDE. To test if everything is working correctly, you can upload a simple example sketch, such as *"Blink"*, this code blinks the onboard LED of the Arduino. Go to *File > Examples > 01.Basics > Blink* to open the Blink example code. 

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/NZBlink.png" width="500">

Now you can see a piece of prewritten code like this on the screen, click the *"Upload"* button (the right arrow icon on the upper left of your screen) in the Arduino IDE. This compiles the *"Blink"* sketch and upload it to your Arduino Uno R3. Once the upload is successful, you should see the onboard LED (marked as L) on the Arduino Uno R3 start to blink. This example is often used to check whether the board has successfully connected to your computer and to check your IDE setup.

## Arduino Uno R3 tutorial
As you can see from the *Blink* example, in Arduino programming, the setup() and loop() functions are two basic and necessary parts that form the core framework of Arduino programs.


### setup() function
The setup() function is called once only when the Arduino board is reset or powered on for the first time.
It is mainly used for initialization settings, such as configuring pin patterns (input, output), starting communication libraries (such as serial communication), and initializing displays.
After the setup() function executes, control is handed over to the loop() function which will take care of the rest of the time.

### loop() function
The loop() function executes immediately after the setup() function, and when setup() completes its task, the loop() function begins to loop until the Arduino board is powered off or reset.
It is the heart of the Arduino program and is used to continuously monitor inputs, control outputs, perform feedback,etc.
The code inside the loop() function loops is necessary for most Arduino projects because they need to constantly respond to external events or changes, such as button presses, temperature changes, sensor detections, etc. It allows your project to continuously respond and perform tasks.


No matter how complex your project, these two functions are your foundamental building blocks.

### digitalWrite()
The digitalWrite() function is used to write a HIGH (5V or 3.3V) or LOW (0V) level state to a digital pin, and is usually used to control the switching state of components such as leds, relays, etc.
The syntax is:

`digitalWrite(pin, value);`

where 
*pin* is the numeric pin number on the Arduino board,
*value* can be HIGH or LOW.


### digitalRead()
The digitalRead() function is used to read the state (HIGH or LOW) of a specified digital pin. It is commonly used to detect the state of binary devices such as buttons, switches, etc.
The syntax is:

`digitalRead(pin);`

where
*pin* is the numeric pin number on the Arduino board.
The function returns HIGH if the voltage at the pin is high (usually 5V or 3.3V), and LOW if the voltage is low (0V).

### digitalRead()
The digitalRead() function is used to read the state (HIGH or LOW) of a specified digital pin. It is commonly used to detect the state of binary devices such as buttons or switches.
The syntax is:

`digitalRead(pin);`

where
*pin* is the numeric pin number on the Arduino board.
The function returns HIGH if the voltage at the pin is high (usually 5V or 3.3V), and LOW if the voltage is low (0V).

### pinMode()
The pinMode() function is used to configure a specific pin on the Arduino board to behave either as an input or an output. It's essential to call this function before using digitalRead() or digitalWrite() with the pin.
The syntax is:

`pinMode(pin, mode);`

where
*pin* is the numeric pin number on the Arduino board,
*mode* can be INPUT, OUTPUT, or INPUT_PULLUP. The INPUT_PULLUP mode enables the internal pull-up resistor.

### analogRead()
The analogRead() function is used to read the value from an analog pin. It's useful for reading continuous or analog sensors like temperature, humidity, or light sensors.
The syntax is:

`analogRead(pin);`

where
*pin* is the numeric pin number of the analog input channel on the Arduino board.
This function returns a value between 0 and 1023 that corresponds to the voltage read on the pin (0V-5V).

### analogWrite()
The analogWrite() function is used to output a variable voltage level (via PWM - Pulse Width Modulation) on a digital pin. It's commonly used to control the brightness of an LED or the speed of a motor.
The syntax is:

`analogWrite(pin, value);`

where
*pin* is the numeric pin number on the Arduino board capable of PWM output,
*value* can be from 0 (always off) to 255 (always on).

## Write Code for external LED



With the above knowledge, you are able to write your own small projects. Let's start with write your own LED blink code. This time, we are not using the onboard LED, instead, we use an external LED which connected on the breadboard like this:

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/NZArduinoBlinkLED.png" width="500">

```cpp
// Define the pin where the LED is connected
// For example
int ledPin = 8;

void setup() {
  // Set the LED pin to output mode
  pinMode(ledPin, OUTPUT);
}

// The loop function runs over and over again forever
void loop() {
  digitalWrite(ledPin, HIGH); // Turn on the LED by sending a high signal to the LED pin
  delay(1000);                // Wait for 1000 milliseconds (1 second)
  digitalWrite(ledPin, LOW);  // Turn off the LED by sending a low signal to the LED pin
  delay(1000);                // Wait for another 1000 milliseconds
}
```


Congratulations, you have completed your first Arduino project! There are more interesting things to do with Arduino Uno R3. I hope you find this tutorial helpful.


## References
Gupta, Pooja. “What Is Arduino Uno?: Amazing 11 Features of Arduino Uno.” EDUCBA, 4 Mar. 2021, https://educba.com/what-is-arduino-uno/. Accessed 09 Feb. 2024. 

“Uno R3.” Docs.Arduino.Cc, https://docs.arduino.cc/hardware/uno-rev3/. Accessed 09 Feb. 2024. 

“What Is an Arduino?” What Is an Arduino? - https://learn.sparkfun.com/tutorials/what-is-an-arduino/all. Accessed 09 Feb. 2024. 

Macfos. “Arduino Pin Configuration: A Detailed Guide (2021).” Robu.in | Indian Online Store | RC Hobby | Robotics, 9 Feb. 2021, https://robu.in/arduino-pin-configuration/. Accessed 09 Feb. 2024. 

“Blink.” Docs.Arduino.Cc, https://docs.arduino.cc/built-in-examples/basics/Blink/. Accessed 09 Feb. 2024. 