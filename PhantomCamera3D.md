![Wiki-PhantomCamera3D](https://user-images.githubusercontent.com/5159399/216775794-37266ea3-9287-43f2-93ea-01168b725867.png)
# Overview
> Inherits: Node3D

Shorten to `pcam_3D`, is used in 3D scenes and allows for following any node that is inherited from `Node3D`.

⚠️ A scene must contain a [`pcam_host`](https://github.com/ramokz/phantom-camera/wiki/PhantomCameraHost) for the `pcam_3D` node to work.

### Example Scene
Can be found in: `res://addons/phantom_camera/examples/3DExampleScene.tscn`

# Properties
<table>
  <tr>
    <td width="140">
      <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Priority-(2D-&-3D)">
        <img src="https://github.com/ramokz/phantom-camera/blob/94cd88bac148e4d2f2e53bb0b3f370827d14fc4d/.github/assets/Icon-Priority.svg" width="100" height="100"/>
      </a>
    </td>
    <td width="1200">
      <h3>
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Priority-(2D-&-3D)">Priority</a>
      </h3>
      <p>
        Determines which <code>pcam_3D</code> should be active with the <code>Camera3D</code>.
      </p>
    </td>
  </tr>
  <tr>
    <td width="140">
      <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Follow-(2D-&-3D)">
        <img src="https://github.com/ramokz/phantom-camera/blob/94cd88bac148e4d2f2e53bb0b3f370827d14fc4d/.github/assets/Icon-Follow.svg" width="100" height="100"/>
      </a>
    </td>
    <td width="1200">
      <h3>
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Follow-(2D-&-3D)">Follow</a>
      </h3>
      <p>
        Defines how the <code>Camera2D</code> should follow.
      </p>
    </td>
  </tr>
  <tr>
    <td width="140">
      <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Look-At-(3D)">
        <img src="https://github.com/ramokz/phantom-camera/blob/94cd88bac148e4d2f2e53bb0b3f370827d14fc4d/.github/assets/Icon-Look-At.svg" width="100" height="100"/>
      </a>
    </td>
    <td width="1200">
      <h3>
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Look-At-(3D)">Look At</a>
      </h3>
      <p>
        Defines where the camera should be looking—adjusting its rotational value.
      </p>
    </td>
  </tr>
  <tr>
    <td width="140">
      <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Tween-(2D-&-3D)">
        <img src="https://github.com/ramokz/phantom-camera/blob/94cd88bac148e4d2f2e53bb0b3f370827d14fc4d/.github/assets/Icon-Tween.svg" width="100" height="100"/>
      </a>
    </td>
    <td width="1200">
      <h3>
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Tween-(2D-&-3D)">Tween</a>
      </h3>
      <p>
        Tweak how the <code>Camera2D</code> tweens to this camera once becoming active.
      </p>
    </tr>
  </tr>
</table>