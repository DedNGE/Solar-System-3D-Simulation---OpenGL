# Solar-System-3D-Simulation---OpenGL
A real-time 3D simulation of our solar system built with modern OpenGL, featuring realistic planetary motion, dynamic lighting, and interactive camera control.

🌟 Features
Realistic Celestial Bodies: Sun, Earth, Mars, Saturn with accurate relative sizes and textures
Orbital Mechanics: Planets orbit the Sun while rotating on their axes
Moon Systems: Earth with Moon, Mars with Phobos and Deimos
Dynamic Lighting: Phong lighting model with the Sun as primary light source
Interactive Camera: Free 3D movement with mouse and keyboard controls
Orbit Visualization: Toggleable orbital paths with starfield textures
High-Quality Textures: NASA-sourced planetary textures

🛠️ Technical Implementatio
OpenGL 3.3 core profile with GLFW window management
GLSL shaders implementing Phong lighting (ambient, diffuse, specular)
Procedural sphere generation with 64×64 segments for high detail
Texture mapping with mipmapping and linear filtering

Physics & Animation
Hierarchical coordinate systems for planet-moon relationships
Time-based animation independent of frame rate
Circular orbital mechanics with individual speeds
Axis rotation for all celestial bodies

Camera System
Free 3D movement (WASD keys)
Mouse look with pitch and yaw control
Zoom functionality via mouse wheel
Smooth movement with delta time calculation

🚀 Getting Started
C++ compiler with C++11 support
CMake 3.10+
OpenGL 3.3 compatible graphics card

Controls
WASD: Move camera forward/left/backward/right
Mouse: Look around
Mouse Wheel: Zoom in/out
O Key: Toggle orbit visibility
ESC: Exit application

🪐 Celestial Bodies
| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |
