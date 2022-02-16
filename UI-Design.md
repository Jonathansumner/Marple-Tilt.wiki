## UI Design

This page outlines the design of the application's UI before it was implemented in QT.

The desktop app will be used to design maps for the Marple tilt game. 

The app must allow someone to add walls, a start location, an end location, and holes as a minimum - with scope to add other features onto each map if time permits. The initial plan was to have some colour pallet that a user could use to select between these map elements, and use QT buttons for each pixel on the game board. The user would then click on each button with a colour selected, saving the selected colour's state for that particular button element when actuated. However, this design is problematic since the game board is a matrix of 64x64 pixels. If a button was represented for each, then it would be impossible to fit every button onto the application and still be usable as each button would be incredibly small.

Instead, it might be better to have a 64x64 grid as a separate layer that can be viewed on a window in the application. The user should then be able to zoom in and out and move around on this layer to get a better view of a segment of the map, with the option to zoom out to view the whole thing. A user will still use a palette to select map elements, but now they draw onto the map as a bitmap image. 

The wireframe for this design can be viewed below:
 
![frame drawio](https://user-images.githubusercontent.com/46823513/154307257-dd473bda-3043-44f8-8bfe-fd9773bb7d14.png)

The window for the map matrix can be seen on the left, with zoom and location adjustments below. The palette can be seen to the right of it, which has scope to be expanded on in the future if other game elements such as enemy objects or moving walls are added into the game later on. To the right of the palette will be buttons that will be used for other features such as randomising a map, or adding walls to the map boundaries. Underneath them are options to change brush size (so 1 pixel, 2x2, 4x4 etc), and the option to change from a square or round brush (note, this feature is not critical and should be considered more of a stretch goal for now). At the top there is a file menu that should give the user the option to save and export the map as a .dsv file. 