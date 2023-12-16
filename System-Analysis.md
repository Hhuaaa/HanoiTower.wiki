In order to realize the functionality of this game, it is necessary to carry out some analyses that have identified the logic control and interface display that needs to be used, so as to determine the hardware structure that matches it.

# Interface

First of all, it is necessary to create a map for this game, to determine the position of the base, the tower, the disk and the confirmation dots, this map is a coordinate system, I used a fixed (640*480) map. After analyzing and calculating, the coordinates of the pixel points are used to confirm the position of each element and all possible scenarios. For example, a designated area originally shows a disk, however, when we control it to move up, down, left or right, it is going to be converted into an open space. So I need to record the transfer relationship between each state and its coordinates.

# Module Control

Secondly, the current coordinates of each disk and the information of the FPGA keys need to be recorded, because the change of each area on the map is caused by the movement of the disk controlled by the FPGA keys, so its position needs to be recorded. In addition to this, a control dot is needed to specify the current position of the tower where the disk needs to be moved.

# VGA Display Control

Finally, I considered how the entire interface would be displayed. I want the display module to read out the specified coordinate data, assign different colors to the specified areas, convert them to VGA signals, and just display them in the corresponding positions of the monitor. After the above analysis, the logical structure of the whole game has been basically clear, and we will design the system according to this.