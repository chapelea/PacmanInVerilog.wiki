# High-level description
## VGA Controller:
Implement a VGA controller module that generates the necessary timing signals for VGA output. This includes horizontal and vertical synchronization signals, as well as pixel clock generation.
## Display Buffer:
Create a display buffer to store the pixel data for the entire screen. This buffer will be updated based on the game state and then sent to the VGA controller for display.
## Game Logic:
Develop the core game logic module to handle Pac-Man movement, ghost movement, collisions, and scoring. Implement state machines to manage the game's different states (e.g., start, playing, game over).
## Input Module:
Design an input module to handle user input, such as arrow keys for Pac-Man movement. This module will interface with the DE2 board's input devices.
## Sprite Generation:
Create modules for generating Pac-Man, ghosts, and other sprites. These modules should include logic for sprite animation and collision detection.
## Maze Design:
Implement a module to define the Pac-Man maze. This module should handle collision detection with walls, dots, and power pellets.
## Top-Level Module:
Create a top-level module that integrates all the above components. This module will connect the VGA controller, display buffer, game logic, input module, and other components.
## Programming the FPGA:
Once the design is complete and tested, use the Quartus Prime software to synthesize the Verilog code and program the DE2 board.

# Background
We decided to recreate Pac-Man using Verilog on an Altera DE2 board with VGA output, the aim is to use the FPGA's capabilities for game logic, input handling, and graphics generation. This involves designing finite state machines for character movement, interaction with ghosts, and pellet consumption. The Altera DE2's Cyclone IV FPGA and VGA output will be utilized to create a responsive and visually appealing Pac-Man experience on a connected monitor.

# Conclusion
Some unexpected errors occurred that we were unable to correct before demoing our project. We were still very happy with what we were able to come up with the limited experience we had.

# YouTube video of demo
https://youtu.be/Lkq6GFwYtgM

# Citations
## VGA adapter and some code inspiration
* https://github.com/ajitpawar/helicopter-game/tree/c2f4bb9de50fc5924620f61fb918dcb710f33665
* https://www.instructables.com/Snake-on-an-FPGA-Verilog/
## ChatGPT used to help with some code creation, comments, and creation of this wiki
