# Marple-Tilt Software Documentation 
Developed by: Aidan Randtoul, Joey Sumner, Dominic Manini and Alasdair Russell.

Marple-Tilt is a revolutionary new take on the popular children's game Marble Tilt. The game features users guiding a marble through a maze by tilting the game surface to alter the direction of movement for the marble. The Marple-Tilt project digitizes this experience with new added features such as customizable maps, power-ups and enemy characters. The user will control a digital marble, known as the marple, and guide it through a maze of their creation to the finish.

The project is developed in C++ and features a desktop app for map creation and accompanying game board based around a raspberry pi device. This wiki is split into the following sections each of which is maintained by a separate member of the team:
* [Desktop software](wiki/Desktop-Software): Alasdair Russell
* [Game software](wiki/Game-Software): Aidan Randtoul
* [Game Board Hardware](wiki/Hardware-System): Joey Sumner
* [Marketing Strategy](wiki/Marketing-Strategy): Dominic Manini

## External Libraries
The project makes use of external libraries in the form of a library to control the RGB LED display with the Raspberry Pi GPIO, developed by user hzeller, which can be found here:
https://github.com/hzeller/rpi-rgb-led-matrix
and a library used to control the MPU6050 accelerometer and gyroscope module, developed by user alex-mous, which can be found here:
https://github.com/alex-mous/MPU6050-C-CPP-Library-for-Raspberry-Pi