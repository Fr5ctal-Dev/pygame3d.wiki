## Pygame3D Surface3D
Surface3D is, just like a surface in PyGame, a surface in Pygame3D that supports 3D rendering. Since it's also a surface, you can pretty much do anything with it that you can with the regular surface. However, take note that functions that will produce a new surface or copy the surface (eg. pygame.trasnform.scale) will result in the regular PyGame surface instead of the Pygame3D one.

### Creating a Surface3D
Instantiating a new Surface3D is the same as that of the regular surface. Do remember to import the surface3d class from Pygame3D.
```python
import pygame3d
surface = pygame3d.Surface3D((1000, 800)) # Just the regular pygame surface arguments
```
Just like the regular surface, it works with all the pygame surface commands such as:
```python
surface.blit(...)
pygame.transfrom.scale(surface)
```
Here is the complete code for rendering a Surface3D onto the screen.
```python
# Initialization.py for basic setup of pygame3d with pygame

import pygame
import pygame3d
import sys

# Initialize the pygame library
pygame.init()

screen = pygame.display.set_mode((800, 600))
clock = pygame.time.Clock()

# Create a 3D surface
surface = pygame3d.Surface3D((600, 400))

# Main game loop
while True:
    screen.fill((100, 100, 100))

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            sys.exit()

    surface.render() # Render the surface to display the newest updates
    screen.blit(surface, (0, 0))

    pygame.display.update()
    clock.tick(60) # 60 FPS

```
> Note that ```surface.render()``` updates whatever models and lights and renders them accordingly. Remember to call that every frame.