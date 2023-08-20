# About PhantomCameras
Is the primary node type for this plugin and the one that needs to be actively used.

Its purpose is to contain the positional and rotational data that should be applied to a scene's `Camera2D`/`Camera3D`. Because multiple of these can exist in a given scene, it doesn't communicate directly to a `Camera2D`/`Camera3D`. Instead, it sends signals to the scene's `PhantomCameraHost`. The `PhantomCameraHost` then determines which `PhantomCamera` should be followed and relays that to the `Camera2D`/`Camera3D`.

<table>
    <tr>
        <th>
            PhantomCamera2D
            ( <code>pcam_2D</code> )
        </th>
        <th>
            PhantomCamera3D
            ( <code>pcam_3D</code> )
        </th>
    </tr>
    <tr>
        <td align="center">
            <a href="https://github.com/ramokz/phantom-camera/wiki/PhantomCamera2D">
                <img src="https://user-images.githubusercontent.com/5159399/216775720-f97259db-b8d8-4e52-a995-d82f35abe2f7.png" alt="Phantom Camera 2D icon" />
            </a>
        </td>
        <td align="center">
            <a href="https://github.com/ramokz/phantom-camera/wiki/PhantomCamera3D">
                <img src="https://user-images.githubusercontent.com/5159399/216775794-37266ea3-9287-43f2-93ea-01168b725867.png" alt="Phantom Camera 3D icon" />
            </a>
        </td>
    </tr>
    <tr>
        <td align="center">
            <a href="https://github.com/ramokz/phantom-camera/wiki/PhantomCamera2D">
                Read Documentation
            </a>
        </td>
        <td align="center">
            <a href="https://github.com/ramokz/phantom-camera/wiki/PhantomCamera3D">
                Read Documentation
            </a>
        </td>
    </tr>
</table>

## PhantomCameraHost
Manages a scene's `pcam_2D`/`pcam_3D` and `Camera2D`/`Camera3D`. This node decides which `pcam_2D`/`pcam_3D` the `Camera2D`/`Camera3D` should be attached to and, consequently, what logic is should follow. For all intents and purposes, it's a set and forget node once it's a child of a `Camera2D`/`Camera3D`.

<table>
  <tr>
    <th align="center">
      PhantomCameraHost
      ( <code>pcam_host</code> )
    </th>
  </tr>
  <tr>
    <td align="center">
      <a href="https://github.com/ramokz/phantom-camera/wiki/PhantomCameraHost">
        <img src="https://user-images.githubusercontent.com/5159399/216776259-3822e770-bd10-4699-8089-567158a31097.png" alt="PhantomCameraHost icon" />
      </a>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="https://github.com/ramokz/phantom-camera/wiki/PhantomCameraHost">
        Read Documentation
      </a>
    </td>
  </tr>
</table>

# How does it work?

## A Basic Setup
To get started with the plugin, all the scene needs is:
- `Camera2D`/`Camera3D`
  - `PhantomCameraHost`, as a child of the camera
- `PhantomCamera2D`/`PhantomCamera3D`


<img width="437" alt="Basic-Setup" src="https://github.com/ramokz/phantom-camera/assets/5159399/5def8100-f866-4f10-b5e7-35b8f02cb00b">


At this point, the `Camera2D`/`Camera3D` will follow the `PhantomCamera` based on its property logic.

## Priority System – Determining how the camera should behave
[`Priority`](https://github.com/ramokz/phantom-camera/wiki/Properties:-Priority-(2D-&-3D)) is one of the core properties of the plugin. Changing it tells the `Camera2D`/`Camera3D` which `PhantomCamera` should control it.

This is also how to tween, or interpolate, between different PhantomCameras. See the [Tween page](https://github.com/ramokz/phantom-camera/wiki/Properties:-Tween-(2D-&-3D)) for more on this.

<img width="1384" alt="Priority-Overview" src="https://github.com/ramokz/phantom-camera/assets/5159399/9e79c504-84de-41c4-b852-fd60dc00a6d7">