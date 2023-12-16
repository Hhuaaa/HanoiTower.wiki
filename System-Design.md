# Overall Design

## Game Flow Diagram

![](https://github.com/Hhuaaa/HanoiTower/blob/master/wikiImages/image1.jpg)

## Game Structure Diagram

![](https://github.com/Hhuaaa/HanoiTower/blob/master/wikiImages/image4.jpg)

# Detailed design

## FPGA Key Input

![](https://github.com/Hhuaaa/HanoiTower/blob/master/wikiImages/image7.jpg)

There are 4 keys in total, representing up, down, left and right, and they operate with similar logic that is designed to handle the game's constraints and rules, ensuring valid moves and interactions. Below is a detailed high-level description of the specific logic for "key3" moving upwards:

### 1. Upward Movement Trigger: 

Pressing “key3” initiates the upward movement or lifting of a tower.

### 2. Cursor Position Check: 

The position of the cursor (“inop”) is checked to determine the currently selected pillar.

### 3. Tower Movement Logic:

The logic assesses which tower is on the selected pillar and whether it is already lifted.

It uses “inaz”, “inbz”, “incz” to identify the pillar on which each tower (a, b, c) is located, and “inap”, “inbp”, “incp” to check if they are in the air.

If a tower is on the selected pillar and not in the air, it gets moved into the air (indicated by setting the respective “inap”, “inbp”, or “incp” to “00”).

Only one tower can be lifted at a time, preventing simultaneous movement of multiple towers.

### 4. Output Assignment: 

The game's state is updated based on the movement. Outputs (“az”, “bz”, “cz”, “ap”, “bp”, “cp”, “op”) reflect the new positions and states of the towers and cursor.

### 5. Error Handling: 

The logic includes error handling to maintain the current state if the input conditions do not match any valid tower movement scenario, preventing illegal moves in the game.

## Core Control Module

![](https://github.com/Hhuaaa/HanoiTower/blob/master/wikiImages/image9.jpg)

The controller module functions as the central game logic controller for a Tower of Hanoi game. It interprets player inputs, updates the game state, and provides outputs that reflect the current status of the game, including the positions of towers and the dot, as well as the win condition. Below is a detailed high-level description of the controller module:

### 1. Inputs:
“clk”: The clock signal, which synchronizes the game's logic operations.

“key3”, “key2”, “key1”, “key0”: These are keyboard inputs, each likely assigned a specific function for controlling the game (e.g., moving the dot and lifting or placing the towers).

“[13:0] total”: A 14-bit input representing the current state or value of the game, likely encoding the positions and statuses of the towers and the dot.

“reset”: A game reset flag. When set to 1, it indicates the game should reset; when 0, no reset occurs.

### 2. Outputs:
“[1:0] op”: A 2-bit output indicating which pillar (first, second, third) the dot (or cursor) is currently on.

“[1:0] a”, “[1:0] bp”, “[1:0] cp”: These 2-bit outputs represent the positions of towers A, B, and C. The positions could indicate whether a tower is in the air or on which pillar it is.

“[1:0] az”, “[1:0] bz”, “[1:0] cz”: These outputs indicate which pillar (first, second, third) each tower (A, B, C) is on.

“win”: A flag that indicates whether the game has been successfully completed.

### 3. Game Logic:
The module contains logic to interpret FPGA keys to control the game. For example, different keys may be used to select a tower, move it up or down, and switch between pillars.

The game's state is continuously updated based on these inputs and the rules of the Tower of Hanoi game (e.g., only moving one disk at a time, placing a smaller disk on top of a larger disk).

The “total” input is used to determine the initial state of the towers and the dot, and this state is updated as the game progresses.
When the game reaches a successful end state (all towers moved to the target pillar in the correct order), the “win” output is set.

### 4. Reset Functionality:

The “reset” input allows the game state to be reset to its initial configuration, starting the game over.

## VGA Display Module

![](https://github.com/Hhuaaa/HanoiTower/blob/master/wikiImages/image8.jpg)

The “HanoiTower” module includes interfacing with a VGA display for visual output, making the game interactive and visually appealing. It incorporates basic game logic, controls via key inputs, and real-time visual feedback on the game's progress and state. The implementation provides both the game mechanics (movement rules, win condition) and the necessary hardware interfacing for visual display and control. Below is a detailed high-level description of HanoiTower module:

### 1. Inputs:

“clk”: Clock signal for synchronizing the operations of the module.

“rst”: Reset signal for initializing or restarting the module.

“reset”: Specific game reset signal, likely used to restart the game.

“[3:0]key”: Four input key buttons for controlling the game.

### 2. Outputs:

“[7:0]r”, “[7:0]g”, “[7:0]b”: Red, green, and blue VGA outputs for displaying the game on a screen.

“clk_vga”: VGA clock signal.

“hsync”, “vsync”: Horizontal and vertical synchronization signals for the VGA display.

“VGA_BLANK_N`”, “VGA_SYNC_N”: Additional signals for VGA synchronization and display control.

### 3. Game Mechanics:

The game involves three towers (a, b, c) and a mechanism to track which pillar (first, second, third) the dot (cursor) and each tower is on.

This is represented by “op” (dot position), “ap”, “bp”, “cp” (tower positions), and “az”, “bz”, “cz” (pillar each tower is on).

The “win” wire signal indicates if the game has been successfully completed.

### 4. VGA Display:

The VGA display shows the game's current state, including the positions of the towers and the cursor.

The color of each element (towers, cursor, etc.) is controlled by the “r”, “g”, “b” registers.

### 5. Game State:

The “total” register (13:0) holds the current game state, including the positions of the towers and the cursor.

## Output Signal to Display

![](https://github.com/Hhuaaa/HanoiTower/blob/master/wikiImages/image10.jpg)

For each pixel point, it determines what should be displayed based on the current state of the game and the position of the pixel point. As a result, the game dynamically renders the tower and point movement in real time based on player interaction and game logic. Below is a detailed high-level description of the game showcase:

### 1. Displaying the Dot:

The condition checks if the current pixel (“x_pos”, “y_pos”) falls within the coordinates of the dot (“point_x1”, “point_x2”, “point_y1”, “point_y2”).

If it does, the pixel is colored with the dot's color (“point_r”, “point_g”, “point_b”).

### 2. Displaying Towers (a, b, c):
Similar checks are performed for each tower (a, b, c). The code checks if the current pixel is within the bounds of each tower's coordinates.

If the pixel is within a tower's coordinates, it is colored with that tower's specific color (e.g., “towera_r”, “towera_g”, “towera_b” for tower a).

### 3. Displaying the Base and Pillars (l, m, r):

The base and each of the three pillars (left, middle, right) are drawn using predefined coordinates.

The color of the base and pillars is set using “fund_r”, “fund_g”, “fund_b”.
 
This creates a static background structure for the game, upon which the towers and dot will appear.

### 4. Background Coloring:

Any pixel that doesn't fall within the defined areas of the dot, towers, base, or pillars is colored black, forming the background of the display.