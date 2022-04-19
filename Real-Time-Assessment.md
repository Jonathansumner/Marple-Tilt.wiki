# Assessment of Real Time System Performance
A page describing steps taken to assess the performance of the system in response to interactions from the user.

## Methodology
### Setup
The testing was performed by measuring the time delays between certain events during runtime. These events were flagged through the manipulation of GPIO pins, using the PiGPIO library.
When the `rt_test` boolean flag is set to true within the main.cpp file of `GameSystem` the output from GPIO pins `pin 13` and `pin 26` can be observed with an oscilloscope. 


### Measurements
When a motion interrupt is triggered by the movement of the X or Y axis during runtime, `pin 13` is pulled high by the MPU6050 as a motion-detect interrupt. The motion-detect interrupt handler associated with `pin 13` is called, including a second flag check which then pulls `pin 26` high. At the end of the game loop, this pin is then pulled low, and the process may be triggered again on the next interrupt and loop.
The first metric recorded was the timeframe in which `pin 26` is high within the loop. This can be considered the total time for the system to process a motion-detect interrupt - referred to as a 'loop' measurement within the data analysis. The second metric was the duration between the motion-detect interrupt rising edge and the `pin 26` rising edge - referred to as the 'first reaction' by the system, or how long it takes the system to observe the interrupt and set `pin 26` high.

[![Picture of sample oscilloscope measurement of main menu loop](https://raw.githubusercontent.com/Jonathansumner/Marple-Tilt/main/resources/realtime-pictures/realtime-loop-menu-1.png)](https://raw.githubusercontent.com/Jonathansumner/Marple-Tilt/main/resources/realtime-pictures/realtime-loop-menu-1.png)

***

## Results


| Sample Number | First Reaction (ms) | Loop - Clear (ms) | Loop - Menu (ms) | Loop - Play (ms) | Loop - TestMap (ms) |
|---------------|---------------------|-------------------|------------------|------------------|---------------------|
| 1             | 0.579               | 6.119             | 13.163           | 7.157            | 8.742               |
| 2             | 1.083               | 5.507             | 13.069           | 6.825            | 8.775               |
| 3             | 1083                | 4.962             | 11.572           | 7.649            | 9.387               |
| 4             | 0.758               | 3.402             | 11.365           | 6.771            | 9.512               |
| 5             | 0.574               | 4.377             | 11.04            | 6.002            | 9.209               |
| 6             | 1.062               |                   |                  |                  |                     |
| 7             | 1.127               |                   |                  |                  |                     |
| 8             | 0.238               |                   |                  |                  |                     |
| 9             | 1.04                |                   |                  |                  |                     |
| 10            | 1.093               |                   |                  |                  |                     |



