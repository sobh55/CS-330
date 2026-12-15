# CS 330 Computational Graphics and Visualization

## Interactive 3D Workspace Visualization

An interactive 3D graphics application developed using C++ and OpenGL to recreate a desktop workspace through geometric modeling, texture mapping, lighting, and camera navigation.

## Technologies Used

- C++
- OpenGL
- GLSL
- GLFW
- GLEW
- GLM
- Visual Studio 2022
- Git and GitHub

## Key Features

- Three-dimensional modeling using geometric primitives.
- Interactive workspace containing a coffee mug, books, pencil holder, lamp, and marble tabletop.
- Wood and marble texture mapping.
- Phong lighting with two point light sources.
- Interactive keyboard and mouse camera navigation.
- Adjustable camera movement speed.
- Perspective and orthographic projection modes.
- Modular scene management and camera input handling.

## Camera Controls

| Control | Action |
|---|---|
| W | Move forward |
| S | Move backward |
| A | Move left |
| D | Move right |
| Q / E | Vertical movement |
| Mouse | Change viewing direction |
| Mouse Scroll | Adjust movement speed |
| P | Perspective projection |
| O | Orthographic projection |

## Technical Skills Demonstrated

- Object-oriented programming
- Computational graphics
- Coordinate systems and transformations
- Texture mapping and lighting
- Event-driven programming
- Modular software architecture
- Iterative development and debugging

## Project Structure

- SceneManager.cpp: Scene preparation and object rendering.
- ViewManager.cpp: Camera navigation and input handling.
- MainCode.cpp: Application initialization and execution.
- Shaders: Vertex and fragment shader files.
- Textures: Surface image assets.

## Build Requirements

The project was developed in Visual Studio 2022 using the SNHU course framework. Building from source requires the corresponding course utilities, mesh framework, and OpenGL dependencies.

## Future Improvements

- Improve resource management.
- Expand interactive scene functionality.
- Optimize rendering performance.
- Improve portability and dependency configuration.

## Author

Helal Sobh
Bachelor of Science in Computer Science
Southern New Hampshire University
Expected Graduation: April 2027

---

## Portfolio Reflection

### How do I approach designing software?

When designing software, I start by reviewing the project requirements and planning how to break the work into smaller, manageable steps. During my CS 330 project, I learned how to take a two-dimensional reference image and recreate it as a three-dimensional scene using C++ and OpenGL. I developed skills in working with geometric shapes, textures, lighting, and object positioning. My design process involved identifying the basic shapes needed to represent each object, arranging them in the scene, and making adjustments until the objects looked realistic. For example, I created a mug using a cylinder and a torus for the handle. I also worked on positioning the books and pencil holder to match my original design. This experience taught me the importance of planning before coding and testing each design change. I can apply these techniques to future projects by breaking complex problems into smaller components.

### How do I approach developing programs?

My approach to developing programs involves writing code in smaller sections, testing frequently, and making improvements based on the results. Throughout this project, I used an iterative development process. I started by creating simple 3D objects and gradually added textures, lighting, and camera movement. One challenge I experienced was getting the textures to display correctly. I also had to make several adjustments to the mug's handle and rim to position them properly. Instead of making several changes at once, I learned to focus on one issue, rebuild the project, and check whether the adjustment worked. As I progressed through the milestones, I became more comfortable troubleshooting errors and understanding how changes to the code affected the scene. This project strengthened my problem-solving skills and showed me how important patience and testing are during software development.

### How can computer science help me in reaching my goals?

Computer science is helping me build the technical knowledge and problem-solving skills I need to pursue a career in software engineering. My work in computational graphics and visualization introduced me to new concepts involving C++, OpenGL, coordinate systems, transformations, lighting, and interactive applications. These skills will benefit me in future computer science courses because they have improved my understanding of how software processes information and produces visual results. Professionally, I hope to transition into a software engineering role in the automotive industry. Working on this project helped me understand how computer graphics can be applied to simulations, vehicle displays, and other interactive technologies. It also strengthened my ability to debug code, follow technical requirements, and improve software through testing. I believe the experience I gained throughout this course will help prepare me for future software development opportunities.
