# Noughts and Crosses (3D Tic-Tac-Toe) using OpenGL

A 3D Tic-Tac-Toe game built with C++ and OpenGL (GLUT) as a Computer Graphics
mini project at Sir M. Visvesvaraya Institute of Technology, Bengaluru (2023-24).
The player plays X against the computer, with lit and rotating 3D pieces.

## Features
- 3D X and O pieces drawn with GLUT/GLU primitives (torus and cylinders)
- Lighting and smooth shading
- Play against the computer
- Win, lose and draw detection, and invalid moves are blocked
- Right-click menu: Start Game, Perspective View, Help, Quit
- Instructions screen before the game starts

## Tech Stack
- C++
- OpenGL (GL, GLU, GLUT)
- CodeBlocks (MinGW / GCC compiler), Windows

## How to Run
1. Install CodeBlocks with the MinGW compiler.
2. Set up the GLUT library (glut32.dll, glut.h, libglut32.a).
3. Open `main.cpp` in CodeBlocks and link: `opengl32`, `glu32`, `glut32`.
4. Build and run.

## Controls
- Right-click: open the menu and start the game
- Left-click on a square: place your X

## Screenshots
![Start screen](screenshots/start-screen.png)
![Gameplay](screenshots/gameplay.png)

## Documentation
Full project report: [docs/Noughts-and-Crosses-Report.pdf](docs/Noughts-and-Crosses-Report.pdf)

## Team
- Keerthanaa Bollipalli
- N Shreyashree
