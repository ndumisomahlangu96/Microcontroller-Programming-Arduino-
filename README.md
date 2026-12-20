# Microcontroller-Programming-Arduino-
Arduino microcontroller programming is the process of writing C/C++-based code (called a sketch) to control a microcontroller chip on an Arduino board so it can read inputs from sensors or buttons and drive outputs like LEDs, motors, or radios.
Under the hood, the Arduino ecosystem wraps lower-level embedded C/C++ toolchains in a friendlier API, libraries, and a bootloader so you can compile and flash code over USB without needing a separate hardware programmer.

How a Sketch Works

Every .ino sketch relies on two required functions:
• setup(): Runs once on boot or reset—typically used to set pin directions (pinMode()), start serial comms, or initialize peripherals.
• loop(): Repeats continuously while powered—usually reading inputs, making decisions, and updating outputs.
Common built-in I/O calls include digitalRead() / digitalWrite() for HIGH/LOW logic, analogRead() for analog voltages, and analogWrite() for PWM signals. Libraries and buses (UART, SPI, I²C) handle heavier devices like displays, motor drivers, and communication shields.
