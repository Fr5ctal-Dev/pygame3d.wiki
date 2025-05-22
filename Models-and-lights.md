## Models and lights
To render something in Pygame3D, you first have to load a 3D model. Pygame3D supports file formats like glTF, dae, obj etc. To learn more about model loading, visit the [Panda3D docs](https://docs.panda3d.org/) on model loading to find out more.
To load a model, type:
```python
model = surface.load_mesh('example_model.glb')
```
Once Surface3D loads a mesh, it will return a Mesh class. The mesh class contains the model's transform (position, rotation, scale) and you can adjust them to adjust the position of the models. 
```python
model.position
model.rotation
model.scale
```
For example, this is a script that loads a model and rotates the model slowly.
```python
# Basic model loading and rendering

import pygame
import pygame3d
import sys

# Initialize the pygame library
pygame.init()

screen = pygame.display.set_mode((800, 600))
clock = pygame.time.Clock()

# Create a 3D surface
surface = pygame3d.Surface3D((800, 600))

# Configure background color
surface.background_color = (145, 216, 255) # Sky blue

# Loading a model
model = surface.load_mesh('assets/model.glb')
model.position = (0, 20, -2)

# Add a light
light = surface.add_light('point')
light.position = (20, 20, 20)

light2 = surface.add_light('ambient')
light2.color = (50, 50, 50)

# Main game loop
while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            sys.exit()

    model.rotation += (1, 0, 0) # Rotate the model
    surface.render() # Render the surface to display the newest updates
    screen.blit(surface, (0, 0))

    pygame.display.update()
    clock.tick(60) # 60 FPS

```
You might have also noticed that there was the action of adding lights to the scene. Lights can be added to illuminate the scene and provide lighting to the models. Here is how you can add lights.
```python
light = surface.add_light(type)
```
Lights come in different types, like point lights and ambient lights. In Pygame3D, we have 3 different light type: point, directional, and ambient.

- Point lights are lights that originate from a single point an spread out in space. These lights are useful for glowing items or light sources.

- Directional lights are lights that come from one direction, particularly useful for making the sun.

- Ambient lights are lights that make the surroundings lighter, for example, creating a global illumination effect or making the shadowed areas lighter.

A combination of these lights can make the scene more realistic.

Here is a list of attributes for the light object
```python
light.position: list
light.rotation: list
light.scale: list
light.color: list
```