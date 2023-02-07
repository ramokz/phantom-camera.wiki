# Documentation

## What is Phantom Camera?
This plugin is designed to manage and control `Camera2D` and `Camera3D` nodes in 2D and 3D scenes, respectively.

It allows for common behaviours such as following and looking at specific nodes, but also adds slightly more advance options such as smoothing or heavy camera movement and the ability to animate between specific camera positions on demand.

In practice, it purely overrides the properties of a given `Camera2D` or `Camera3D` node. It's heavily inspired by a Unity package called Cinemachine.

# Usage Overview

## PhantomCamera
Is the primary node type for this plugin and the one that needs to be actively used.

Its purpose is to contain the positional and rotational data that should be applied to a scene's `Camera2D`/`Camera3D`. Because multiple of these can exist in a given scene, it doesn't communicate directly to a `Camera2D`/`Camera3D`. Instead, it sends signals to the scene's `pcam_host`. The `pcam_host` then determines which pcam should be followed and relays that to the `Camera2D`/`Camera3D`.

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