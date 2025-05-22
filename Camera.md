## Camera
All 3D scenes needs to have a camera. A camera captures the surroundings and renders it onto the screen. For example, in a first-person-shooter, the camera needs to follow around the player's head for a first person experience. In each Surface3D, there is one camera. You can access it through:
```python
camera = surface.camera
```

The camera object has similar properties to that of a mesh, but with some additional properties
```python
camera.position: list
camera.rotation: list
camera.scale: list
camera.fov: int
camera.aspect_ratio: float
```

- The FOV (Field of view) of the camera determines the wideness of the capture. For example, if you want the player to see more things, or angles, at once, increase the field of view.
- The aspect ratio of the camera is the dimensions it is going to output. For example, if you want the dimensions to be 16x9, the aspect ratio is `16/9 = 1.77777...`