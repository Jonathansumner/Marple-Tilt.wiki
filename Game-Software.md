# Marple-Tilt Game Software

At the heart of the Marple-Tilt game, is the Raspberry Pi device which handles the running of the game. The Pi is responsible for interfacing with the gyroscope, led matrix and desktop app. The software is written in C++ and compiled using the CMake build system. 

## Design
The design of the game-runner system is illustrated in the following flowchart. It will have a series of states in which it moved through depending on the user input. This design will allow for straightforward extension of the system with new states and modes in future.

<p align="center">
<img src="https://github.com/Jonathansumner/Marple-Tilt/blob/main/Icons/flowchart.png" alt="Flowchart">
</p>

## The Marple Tilt Machine

The main runner of the system is a polymorphic finite state machine which switches between the states described above. The current state of the FSM is stored as a pointer to an object of the relevant state class and will run the entry and exit commands to build and clear stages. The states are implemented using an abstract class called BaseState which implements the core functions of a state while the derived menu and game states define the specific functions they will have.

## The Object Class

The Object class is the base class used for a majority of the pieces in the game and implements the main functions required for movement and tracking of collisions.

## Game Pieces

There are 4 main game pieces in the game: the Marple, a Hole, a Home and an End. Each play a role in the gameplay and all but a Hole is required for a valid map. All of the game pieces are derived classes of the Object class each with unique behaviour based on the task they complete. The Marple is the key object in the game and is the object which is controlled by the user and the gyroscope. The Hole object is an obstacle for the Marple to avoid as colliding with it will teleport the Marple back to the start. The Home object serves as the location in which the Marple spawns at the start of every level and also when the Marple falls into a Hole. Finally, The end object is the goal that the user is trying to reach and upon collision with the marple, will end the level and bring up the game over screen which contains the completion time for the level.

## Menu Pieces

The menu pieces implemented in the system are buttons, collision boxes and textboxes. The textbox is a simple objeect which displays given text on the screen for the user. The Collision box is a key element which will handle checking whether the Marple has collided with an object. A collision box will have a specified function which it will call when a collision occurs. Finally the buttons are a wrapper for collision boxes which allows them to be presented as an image which the Marple must stay within to trigger.

## Map Loading

Map loading is handled by the MapLoader class which will load in a list of the current files in the /maps directory and store them for later use. The class is then simply given an index to a file in said list which it will then proceed to load into the game. The loading function is designed to minimize the number of game pieces that are required as without this there could be up to 4096 individual objects on screen which would severely impact performance. The file formats for maps is a .csv and this file is read in by the loaded into a vector of vectors. The loader then goes through this structure and looks for either a Wall, Home, Hole or End piece. The Home, Hole and End pieces have a size appended onto the end of the csv data which is used to create them. The walls do not and so the function checks nearby locations to determine how large a wall piece can be created (to a maximum of 3x3). This strategy reduces the number of walls on the screen by up to a factor of 9.

## Rendering

The rendering of the board uses a hierarchy of the different elements to ensure that specific pieces are always shown on top of others e.g. the Marple must always be on top of text displayed on the screen.

## The Physics Engine

The physics engine is housed in the dynamics files and it implements a velocity calculation system which takes the incoming gyroscope data and converts it into a perceived acceleration to apply to the Marple. With dynamics there also lies the collision check function which detects when the Marple is colliding within another object and depending on the object, triggers the desired behaviour.

## External Libraries

Multiple external libraries are used in the implementation:
* API for the RGB Matrix: https://github.com/hzeller/rpi-rgb-led-matrix
* API for the MPU6050 Gyroscope: https://github.com/AidanRandtoul/MPU6050-C-CPP-Library-for-Raspberry-Pi (Forked and modified for use)
* GraphicsMagick++: Library for displaying images on the RGB Matrix.