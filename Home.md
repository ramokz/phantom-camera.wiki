# Documentation

## What is Phantom Camera?
**TBA**

# Usage Overview

## PhantomCamera (`pcam`)
Is the primary node type for this plugin and the one that needs to be actively used.

Its purpose is to contain the positional and rotational data that should be applied to a scene's `Camera2D`/`Camera3D`. Because multiple of these can exist in a given scene, it doesn't communicate directly to a `Camera2D`/`Camera3D`. Instead, it sends signals to the scene's `pcam_host`. The `pcam_host` then determines which pcam should be followed and relays that to the `Camera2D`/`Camera3D`.

| **PhantomCamera2D** (`pcam_2D`) | **PhantomCamera3D** (`pcam_3D`) |
|---------------------------------|---------------------------------|
| ![Wiki-PhantomCamera2D](https://user-images.githubusercontent.com/5159399/216775720-f97259db-b8d8-4e52-a995-d82f35abe2f7.png) | ![Wiki-PhantomCamera3D](https://user-images.githubusercontent.com/5159399/216775794-37266ea3-9287-43f2-93ea-01168b725867.png) |
| [Read Documentation](https://github.com/ramokz/phantom-camera/wiki/PhantomCamera2D)  | [Read Documentation](https://github.com/ramokz/phantom-camera/wiki/PhantomCamera3D) |


## PhantomCameraHost (`pcam_host`)
Manages a scene's `pcams` and `Camera2D`/`Camera3D`. The node decides which `pcam` the `Camera2D`/`Camera3D` should be attached to.
For all intents and purposes, it's a set and forget node once it's a child of a `Camera2D`/`Camera3D`.

⚠️ Note: For the time being, only one `pcam_host` can exist in a given scene. Attempting to add another will remove and free it from memory the instant it enters the tree. This will be changed once [#26](https://github.com/ramokz/phantom-camera/issues/26) gets implemented.

| **PhantomCameraHost** (`pcam_host`) |
|-------------------------------------|
| ![Wiki-Host](https://user-images.githubusercontent.com/5159399/216776259-3822e770-bd10-4699-8089-567158a31097.png) |
| Read Documentation (Link TBA) |

> ⚠️ Note A scene must use a pcam_host and either `pcam_2D` or `pcam_3D`, depending on whether if it's a 2D or 3D scene.