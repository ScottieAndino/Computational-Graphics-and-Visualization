# CS 330 Computational Graphics and Visualization: Final Project

This repository holds my final project for CS 330 at Southern New Hampshire University: a 3D scene built in C++ with OpenGL that recreates a photo of my desk.

## What's in this repository

| File | What it is |
|---|---|
| `7-1_FinalProjectMilestones.zip` | The full Visual Studio 2022 project: source code, shaders, textures, project files, and the built EXE |
| `CS330_Design_Decisions.docx` | My design decisions document explaining how the scene was built and why |
| `README.md` | This reflection |

## The scene

On a varnished wooden table sit four objects built entirely from basic shapes (boxes, planes, cylinders, spheres, and half tori):

* **Black JBL style headphones:** a half torus headband, cylinder ear cups, sphere cushions, and small hinges
* **A midnight blue laptop:** box keys drawn with loops, a trackpad, and a mountain lake wallpaper on the screen
* **A phone:** a metal frame with a black glass screen
* **An orange soda can:** two cylinders with a label and a brushed metal lid

The scene is lit by three different light types: a warm ceiling spotlight, a blue point light glowing from the laptop screen, and a soft directional fill light so nothing goes fully dark.

**Controls:** WASD to move, Q and E to go up and down, the mouse to look around, the scroll wheel to change speed, and P and O to switch between perspective and orthographic views.

## Reflection

### How do I approach designing software?

This project taught me to design from a real reference before writing any code. I started with a photo of my desk, picked the objects that would read clearly, and broke each one down into the basic shapes I had to work with. The headphones became a half torus, cylinders, and spheres; the laptop became boxes and planes. Planning on paper first made it much easier to decide sizes, positions, and which textures and materials each part needed. I also learned to design around limits. The course textures did not include a dark laptop finish, so I tinted a stainless steel texture with a dark blue material instead of looking for a new image. The process I followed was simple: gather a reference, break it into parts, plan the layout, then build and refine one object at a time. That same approach of starting with a clear reference, splitting a big problem into smaller pieces, and working within the tools I have will carry into any future project, whether it is a user interface, a game level, or a data dashboard.

### How do I approach developing programs?

My biggest development strategy was building in small steps and testing each one before moving on. Each milestone added one layer: the shapes, then camera navigation, then textures, then lighting, and finally the full scene. Iteration was a huge part of the process. I adjusted light positions and colors many times until the scene looked right, and I reworked parts that felt too complicated, like simplifying how the headphone parts were placed so the code matched the techniques from the course and was easier to read. I also learned that running the program after every change catches problems early. More than once a build used old files because they were not in the right folder, and checking the output right away saved me a lot of time. Over the milestones, my code went from one long block to small, well named functions with clear comments, like separate functions for each object, the keyboard, the textures, the materials, and the lights. That organization made the final project much easier to finish and to explain.

### How can computer science help me in reaching my goals?

Computational graphics gave me a much deeper understanding of how the visuals in games, apps, and websites actually work. Concepts like transformations, cameras, projection, textures, and the Phong lighting model show up in game engines like Unity and Unreal, so this course gives me a strong base for future classes in game development, user interfaces, and data visualization. Professionally, these skills apply to building interactive applications, simulations, and visual tools that help people understand information. Even outside of graphics, the habits I built here, like breaking problems into parts, testing often, writing clean and commented code, and documenting my design decisions, are skills that every software job asks for. I would like to keep building on this by adding animation and shadows to my scene and by exploring a game engine next.

## Credits

* Course starter code and textures: Southern New Hampshire University, CS 330 course materials
* Camera and lighting concepts: de Vries, J. (2020). *Learn OpenGL: Graphics programming*. Kendall & Welling. https://learnopengl.com
* Laptop wallpaper: photo by fynn on Unsplash (2016), https://unsplash.com/photos/DEnuB_zok9M
