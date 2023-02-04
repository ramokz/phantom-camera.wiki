![Wiki-Host](https://user-images.githubusercontent.com/5159399/216776259-3822e770-bd10-4699-8089-567158a31097.png)

# Overview
> **Inherits:** Node

Manages a scene's `pcam_2D`/`pcam_3D` and `Camera2D`/`Camera3D`. This node decides which `pcam_2D`/`pcam_3D` the `Camera2D`/`Camera3D` should be attached to and, consequently, what logic is should follow. For all intents and purposes, it's a set and forget node once it's a child of a Camera2D/Camera3D.

⚠️ Must be a direct child of a `Camera2D` or `Camera3D` in order to work.

**Note:** For the time being, only one pcam_host can exist in a given scene. Attempting to add another will remove and free it from memory the instant it enters the tree. This will be changed once [#26](https://github.com/ramokz/phantom-camera/issues/26) gets implemented.