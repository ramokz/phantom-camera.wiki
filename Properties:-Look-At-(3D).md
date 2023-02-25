⚠️ Page is work-in-progress ⚠️

# Look At

## Look At Mode


Sets the forward vector of the `pcam_3D` to point towards either a single or multiple `Node3D`. In effect, this overrides the rotational property.

### Properties 
<table>
  <tr>
    <td width="1200" colspan="4">
        <h4>
          <code>enum</code> LookAtMode = <code>None</code>
        </h4>
        <p>
          Determines the logic of which and how many targets should be looked at.
        </p>
        <p>
          The options are:
        </p>
      </td>
    </tr>
    <tr>
      <td align="center" valign="center">
        TBD
      </td>
      <td>
        <a href="">None</a>
      </td>
    </tr>
    <tr>
      <td align="center" valign="center">
        TBD
      </td>
      <td>
        <a href="">Mimic</a>
      </td>
    </tr>
    <tr>
      <td align="center" valign="center">
        TBD        
      </td>
      <td>
        <a href="">Simple</a>
      </td>
    </tr>
    <tr>
      <td align="center" valign="center">
        TBD
      </td>
      <td>
        <a href="">Group</a>
      </td>
    </tr>
</table>

<hr/>

## None
This is the default Look At Mode, where all look at logic is disabled. This is to prevent any unintended behavior after assigning a Look At target.

<hr>

## Mimic
The simplest of the available options. Effectively copies the rotational value of the targeted `Node3D`

<table>
  <tr>
    <td width="1200">
      <h4>
        <code>Node3D</code> Look At Target = <code>null</code>
      </h4>
      <p>
        Determines which <code>Node2D</code> should be followed. The camera will follow the position of the <code>Follow Target</code> based on the <code>Follow Mode</code> and its parameters.
      </p>
    </td>
  </tr>
</table>

<hr>

## Simple
Similar to `Mimic`, but allows for offsetting the position that is being looked at.

<table>
  <tr>
    <td width="1200">
      <h4>
        <code>Node3D</code> Look At Target = <code>null</code>
      </h4>
      <p>
        Determines which <code>Node2D</code> should be followed. The camera will follow the position of the <code>Follow Target</code> based on the <code>Follow Mode</code> and its parameters.
      </p>
  </td>
  </tr>
  <tr>
    <td width="1200">
      <h4>
        <code>Vector3</code> Look At Target Offset = <code>Vector3(0,0,0)</code>
      </h4>
      <p>
        Offsets the forward vector of the camera from the target's Vector3 position.
      </p>
    </td>
  </tr>
</table>

## Group
Allows for multiple targets to be looked at. The camera will look at the averaged, or the centre, of the assigned targets' Vector3 coordinate.

<table>
  <tr>
    <td width="1200">
      <h4>
        <code>Array[Node3D]</code> Look At Group = <code>null</code>
      </h4>
      <p>
        Select a group of `Node3D` to have the camera keep its position in the centre of the assigned targets.
      </p>
    </td>
  </tr>
</table>