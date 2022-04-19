# Marple-Tilt Map Creation Software

This Wiki outlines the documentation for the desktop application for Marple Tilt.

A key feature of Marple-Tilt is the use of a dedicated application for users to design their own game maps. Using the intuitive GUI, users will be able to place walls, obstacles, starting and finishing locations to design the maze.

The application will be designed in C++. The QT graphical widget designer will be used to design the user-interface.

The application will display 64x64 grid of buttons to represent each pixel of the Marple Tilt game-board. The user will have access to a colour pallet that represents the different game elements, which at first will be simply walls, holes, start location and finishing location. Time-depending, there is scope to add more complicated game elements such as moving walls, locked doors with adjoined key elements, or moving obstacles. 

When a user has finished designing their map, they can export it as a .csv file that can be stored onto the Marple Tilt board's SD card.

The development of this application can be traced through the following wiki pages:

[UI Design](https://github.com/Jonathansumner/Marple-Tilt/wiki/UI-Design)

[UI Implementation](https://github.com/Jonathansumner/Marple-Tilt/wiki/UI-Implementation)

[Application Functionality](https://github.com/Jonathansumner/Marple-Tilt/wiki/Application-Functionality)

[Saving Map Files](https://github.com/Jonathansumner/Marple-Tilt/wiki/Saving-Map-Files)

## Operational Changes
Over the development of the desktop application, a more elegant solution was tested that proved possible to implement. Instead of the main map represented as a grid of widget buttons, a painting widget was developed that could allow users to paint map elements directly onto the map they were designing. This is the better implementation for a number of reasons, it is a smoother user experience than clicking on individual buttons, and it is significantly easier to view overall mapp progress. The end result also gives users a more accurate view of what the map itself would look like when generated on the Marple Tilt board.
