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
| Body  | Orbit Radius	 | Orbit Speed | Rotation Speed | Scale |
| ------------- | ------------- | ------------ | ------------- | ------------- |
| Sun  | 0.0 | 0.0 | 0.5 | 5.0 |
| Earth  | 15.0 | 0.7 | 1.5 | 1.5 |
| Moon  | 3.0 | 2.0 | 0.5 | 0.4 |
| Mars  | 22.0 | 0.5 | 1.2 | 1.2 |
| Phobos  | 1.5 | 3.0 | 1.0 | 0.3 |
| Deimos  | 2.5 | 2.0 | 0.8 | 0.2 |
| Saturn  | 30.0 | 0.3 | 1.0 | 2.5 |

🛠️ Technologies Used
OpenGL 3.3 - Graphics API
GLFW - Window and input management
GLAD - OpenGL function loading
GLM - Mathematics library
stb_image - Texture loading

📄 License
This project uses textures from NASA under their open data policy. Code is available under MIT License.

👨‍💻 Author
Developed as a computer graphics course project demonstrating 3D programming concepts and OpenGL proficiency.
