# Platforms

*The documentation, drawings, and circuit diagrams are available under the [CC BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/) license.*

The fan speed control project can be implemented on several platforms, and I will implement it over time. The idea for this was given by [RealWorld](https://realworld-docs.netlify.app/), where the challenge is to implement the same web application using multiple technologies based on single specification.

We will not delve into the individual platforms deeply, I would outline things from the point of view of the project. However, I will try to fill up the text with links so that those who are still thirsty for knowledge can drink it.

## Arduino

Arduino is an open source microcontroller platform. The hardware products and descriptions are licensed under [CC BY-SA 2.5](https://choosealicense.com/licenses/cc-by-sa-4.0/), while the software and source codes are [LGPL](https://choosealicense.com/licenses/lgpl-3.0/) or [GPL](https://choosealicense.com/licenses/gpl-3.0/). Very well [documented](https://www.arduino.cc/en/Guide/Introduction). It is a true [open source hardware](https://en.wikipedia.org/wiki/Open-source_hardware) that we can be built even by ourselves at home and it will be compatible with all the code written for it. [Open source code is important.](https://www.arduino.cc/education/what-open-source-means-why-it-is-important) Since 2005, despite minor internal legal disputes, its popularity has remained unbroken. My personal opinion is that anyone who wants to start a microcontroller project or just learn about electronics should start their adventures with an Arduino [UNO](https://docs.arduino.cc/hardware/uno-rev3) or [NANO](https:// docs.arduino.cc/hardware/nano).

The programs must be written in the C-like language, either in the old [Arduino IDE 1](https://docs.arduino.cc/software/ide-v1) or in the new [Arduino IDE 2](https://docs.arduino.cc/software/ide-v2) environment. Long gone are the days when you have to set up the microcontroller in assembly language and then write the most efficient program. Fortunately for us, the Arduino environment and thr bootloader removes some of these chores for us. Nowadays, it is more important that the development happens quickly than that we use the very last clock cycle efficiently. This is still an option, we are not limited.

The first step to try is microcontrollers' Hello World! program, the [Blinky!](https://www.arduino.cc/en/Tutorial/BuiltInExamples/Blink). In Arduino lingo a program is referred to as sketch. You can find the Blink sketch already prepared in **File > Examples**. If it was successfully translated and uploaded, one of the LEDs on our selected Arduino board will flash with a 50% duty cycle in a 2-second time window.

![img](img/arduino-ide1-en.png)

Or choose another one from the many [built-in examples](https://docs.arduino.cc/built-in-examples/). The page I visit the most is the [language reference](https://www.arduino.cc/reference/en/) page, where all functions, variable types, and other language structures are documented. If I write a program, I would define 5 parts:

* Header - the location of the used license and short documentation, even concerning the hardware. Of course [`/* */`](https://www.arduino.cc/reference/en/language/structure/further-syntax/blockcomment/) between block comments.
* Calling libraries and location of global variables - if you want to use external libraries by others, you can [`#include`](https://www.arduino.cc/reference/en/language/structure/further-syntax/include/) them. We can also name our global variables and Nano's pins here. A variable can typically be:
  * [bool](https://www.arduino.cc/reference/en/language/variables/data-types/bool/) for true-false data types
  * [byte](https://www.arduino.cc/reference/en/language/variables/data-types/byte/) for integers stored in 8 bits in the range 0 - 255.
  * [float](https://www.arduino.cc/reference/en/language/variables/data-types/float/) or [double](https://www.arduino.cc/reference/en/language/variables/data-types/double/) for floating-point numbers stored on 32 bits, there is no difference between the two types on an ATmega microcontroller.
  * [short](https://www.arduino.cc/reference/en/language/variables/data-types/short/), [int](https://www.arduino.cc/reference/en/language/variables/data-types/int/), [long](https://www.arduino.cc/reference/en/language/variables/data-types/long/) - the first two are 16 bits, while the last stores integers on 32 bits. Please note that our 8-bit microcontroller can only perform operations with these numbers during several clock cycles.
  * [char](https://www.arduino.cc/reference/en/language/variables/data-types/char/) for ASCII characters, which can also be used as integers.
  * [Serial](https://www.arduino.cc/reference/en/language/variables/data-types/stringobject/) - a class for storing character strings, with many functions that make our life easier. In return, it eats resources.
* [setup()](https://www.arduino.cc/reference/en/language/structure/sketch/setup/) - this function is required and is executed once on every startup. Here we adjust the settings of the inputs and outputs, for example, or start the communication over Serial port.
* Our own functions - I put my functions here, or separate them from the [loop()](https://www.arduino.cc/reference/en/language/structure/sketch/loop/) section. I can even reuse these in other projects, so I try to comment them well.
* [loop()](https://www.arduino.cc/reference/en/language/structure/sketch/loop/) - this is a `while(1) {}` function that always runs while the microcontroller is under voltage. Here we write the main part of our program, and sometimes things go messy.

*It is not necessary to follow this advice, there can be many good but different solutions. This worked for me.*

My other projects with Arduino:

* [Interfacing with a Thorlabs Laser Driver](https://github.com/gajdipajti/thorlabs-ldc-arduino/tree/master)
* [Stepper Motor Shield](https://github.com/gajdipajti/arduino_stepper_control)

### Arduino Nano

I choose the Arduino [Nano](https://docs.arduino.cc/hardware/nano) board for this project because of its small size and convenient pin layout. All of these make it easier to integrate into products. The dimensions are compared to a regular pencil. *Love the [Turris](https://www.turris.com/en/) team, they [make schematics and source code](https://github.com/turris-cz) available.*

![nano-scale](./img/nano-scale.jpg)

The soul of the classic Arduino boards is an [ATmega328P](https://www.microchip.com/en-us/product/atmega328p) 8-bit microcontroller that runs with a 16 MHz clock signal. [I<sup>2</sup>C](https://www.arduino.cc/reference/en/language/functions/communication/wire/), [SPI](https://www.arduino.cc/reference/en/language/functions/communication/spi/) and hardware [Serial port](https://www.arduino.cc/reference/en/language/functions/communication/serial/) ( I mean it has an unbranched port).

We can establish a connection with the outside world using 14 digital pins, of which 6 are **PWM** capable (they are connected in pairs to one of the three Timers) and 2 are sensitive to external interruptions [datasheet](https://docs.arduino.cc/resources/datasheets/A000005-datasheet.pdf). With an additional 8 pins we can perform analog voltage measurements, with the built-in 10-bit resolution **A/D** converter. Both the digital and analog pins operate in the 0 - +5 V range and can be loaded to a maximum of 40 mA, but it is better to keep the current sourcing or sinking at or below 20 mA.

![pinout-nano](./img/arduino-nano-pinout.png)

The Arduino Nano can be supplied from a micro USB, but we can also connect an external +12 V power supply to the V<sub>IN</sub> and GND pins, with the correct polarity, of course. The Arduino Nano can even be powered from both sources at the same time. To operate at +12 V, the constant voltage regulator [LM1117MPX-5.0](https://www.ti.com/product/LM1117/part-details/LM1117MPX-5.0/NOPB) provides the +5 V voltage.

### Differences from Arduino Nano Every

I plan to try [Nano Every](https://docs.arduino.cc/hardware/nano-every) in the future. It is built on a newer microcontroller, the [ATmega4809](https://www.microchip.com/en-us/product/atmega4809). In terms of hardware, it is largely the same as the Nano, while software support at the external library support level may not be on top in all cases. I would like to mention one important difference, that instead of 6, only 5 **PWM** capable outputs are available.

### Differences from Arduino UNO

[UNO](https://docs.arduino.cc/hardware/uno-rev3) was not chosen because it is much more difficult to build it into a product. Learning and playing is fine, maybe even easier than using a Nano. I would like to point out a few differences which are caused by the different packaging of the ATmega328P microcontroller:

* It can be easily replaced, so it can even be repaired with little effort.
* There are only 6 analog inputs, not the 8 that we have on the Nano

### Differences from Arduino Leonardo

Previously, [Leonardo](https://docs.arduino.cc/hardware/leonardo) was my favourite because of the more powerful [ATmega32u4](https://www.microchip.com/en-us/product/atmega32u4) microcontroller. 7 PWM channels, 12 ADC inputs, [5 external interrupts](https://www.arduino.cc/reference/en/language/functions/external-interrupts/attachinterrupt/) but on the wrong pins. I would like to point out two more things:

* There is Timer4, it is also externally accessible and can be driven up to 96 MHz. [ref](http://r6500.blogspot.com/2014/12/fast-pwm-on-arduino-leonardo.html)
* There is no hardware serial port, so we have to take care of calling the [`SerialEvent()`](https://www.arduino.cc/reference/en/language/functions/communication/serial/serialevent/) function ourselves.

### Additional materials

For those who want to learn in video form:

* [GreatScott! - Arduino Basics 101: Hardware Overview, Fundamental Code Commands](https://odysee.com/@GreatScott:a/arduino-basics-101-hardware-overview:5)
* [GreatScott! - Arduino Basics 102: Control Structures, Variables, Interrupts](https://odysee.com/@GreatScott:a/arduino-basics-102-control-structures:8)
* [GreatScott! - Arduino Basics 103: Library, Port Manipulation, Bit Math, Faster PWM/ADC](https://odysee.com/@GreatScott:a/arduino-basics-103-library-port:5)
* [EEVblog #45 - Arduino, PICAXE, and idiot assembler programmers](https://odysee.com/@eevblog:7/eevblog-45-arduino,-picaxe,-and-idiot:3)

## Raspberry Pi
