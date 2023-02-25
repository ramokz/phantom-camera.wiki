⚠️ Page is work-in-progress ⚠️

# Follow Mode
Enables the `pcam` to copy the movement of either a single `Node2` or `Node3D`.

## None

This is the default Follow Mode, where all follow logic is disabled. This is to prevent any unintended behavior after assigning a Follow target. 

## Glued Follow
Mimics the positional movement of the target.

This is the simplest of the follow modes and, likely, requires additional external logic to be utilized.

### Properties

#### `bool` Damping = `false`
Enables damping follow movement, which leads to heavier / slower camera follow movement. 

### `float` Damping Value = `1`
> Requires: Damping = true

Defines the weight of the damping movement. Lower values lead to slower / heavier follow movement.

## Simple Follow
Has similar logic to glued, but with the additional option to be offset from its target location.

### Properties

#### `Vector2 / Vector3` Target Offset = Vector2(0,0,0) / Vector3(0,0,0)
Sets the offset from the follow target. Use to it to position the pcam2D relative to its target. 


#### `bool` Damping = `false`
Enables damping follow movement, which leads to heavier / slower camera follow movement. 


#### `float` Damping Value = `1`
> Requires: Damping = true

Defines the weight of the damping movement. Lower values lead to slower / heavier follow movement.


## Group Follow
Allows for multiple nodes to be selected.

<table>
    <thead>
        <th colspan="2" align="left">
            <h3>Properties</h3>
        </th>
    </thead>
    <tbody>
        <tr>
            <td>
               <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/e0452e8c681ea51f9e678c903ad162a12037aa14/.github/assets/PhantomCamera3D.svg" width="32" height="32"/> 
            </td>
            <td>
               <h4> <code>Array</code> `Array` Group Targets </h4>
               Sets a group of Nodes to be followed. An AABB bounding box will be created around the target Nodes where the camera will track the centre of this bounding box.
            </td>
        </tr>
    </tbody>
</table>

#### `float` Distance = `1`

#### `bool` Auto Distance = `false`