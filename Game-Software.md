# Marple-Tilt Game Software

At the heart of the Marple-Tilt game, is the Raspberry Pi device which handles the running of the game. The Pi is responsible for interfacing with the gyroscope, led matrix and desktop app.

## Design
The design of the game-runner system is illustrated in the following flowchart.

## Implementation
The software is written in C++ and compiled using the CMake build system.

Multiple external libraries are used in the implementation:
* API for the RGB Matrix: https://github.com/hzeller/rpi-rgb-led-matrix
* API for the MPU6050 Gyroscope: https://github.com/alex-mous/MPU6050-C-CPP-Library-for-Raspberry-Pi
* GraphicsMagick++: Library for displaying images on the RGB Matrix.

The final software was implemented using a polymorphic finite state machine. 