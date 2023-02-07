![Wiki-PhantomCamera3D](https://user-images.githubusercontent.com/5159399/216775794-37266ea3-9287-43f2-93ea-01168b725867.png)
# Overview
> Inherits: Node3D

Shorten to `pcam_3D`, is used in 3D scenes and allows for following any node that is inherited from `Node3D`.

⚠️ A scene must contain a [`pcam_host`](https://github.com/ramokz/phantom-camera/wiki/PhantomCameraHost) for the `pcam_3D` node to work.

### Example Scene
Can be found in: `res://addons/phantom_camera/examples/3DExampleScene.tscn`

# Properties

## 🥇 Priority
<table>
    <tr>
        <td width="200">
            <blockquote>
                Type
                <br>
                <code>int</code>
            </blockquote>
            <blockquote>
                Default
                <br>
                <code>0</code>
            </blockquote>
        </td>
        <td>
            <p>
                Determines which <code>pcam</code> is currently used. The one with the highest priority will be what decides what <coed>pcam</code> the scene's <code>Camera3D</code> is attached to.
            </p>
            <p>
                Changing this property will send an event to the scene's pcam_host, which will then determine whether if the Priority value is greater than or equal to the current highest <code>pcam</code> property in the scene and reattach the <code>Camera3D</code> accordingly.
            </p>
        </td>
    </tr>
</table>


## 🏃 Follow
Enables the <code>pcam</code> to copy the movement of an assigned Node.

### Follow Target
<table>
    <tr>
        <td width="200">
            <blockquote>
                Type
                <br>
                <code>Node3D</code>
            </blockquote>
            <blockquote>
                Default
                <br>
                <code>null</code>
            </blockquote>
        </td>
        <td>
            <p>
                Determines which <code>Node3D</code> should be followed. The <code>pcam3D</code> will follow the position of the Follow Target based on the Follow Mode and its parameters.
            </p>
        </td>
    </tr>
</table>

### Follow Mode
<table>
    <tr>
        <td width="200">
            <blockquote>
                Type
                <br>
                <code>enum</code>
            </blockquote>
            <blockquote>
                Default
                <br>
                <code>NONE</code>
            </blockquote>
            <blockquote>
                Requires
                <br>
                <code>Follow Target</code>
            </blockquote>
        </td>
        <td>
            <p>
                Determines the logic of how the <code>Camera3D</code> should follow its target.
            </p>
            <table>
                <thead>
                    <tr >
                        <th align="left" colspan="2">
                            Enum Types
                        </th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>
                            <b>None</b>
                        </td>
                        <td>
                            <p>
                                Disables any follow logic. This is to prevent any unintended behaviour after assigning a Follow target.
                            </p>
                        </td>
                    </tr>
                    <tr>
                        <td>
                            <b>Glued Follow</b>
                        </td>
                        <td>
                            <p>
                                Mimics the positional movement of the target.
                            </p>    
                        </td>
                    </tr>
                    <tr>
                        <td>
                            <b>Simple Follow</b>
                        </td>
                        <td>
                            <p>
                                Sets the offset from the follow target. Use to it to position the <code>pcam3D</code> relative to its target.</p>
                            </p>    
                        </td>
                    </tr>
                </tbody>
            </table>
        </td>
    </tr>
</table>

#### FollowMode.GluedFollow
<table>
    <thead>
        <tr>
            <th align="left" colspan="2">
                Damping
            </th>
        </tr>
    </thead>    
    <tr>
        <td width="200">
            <blockquote>
                Type
                <br>
                <code>bool</code>
              </blockquote>
             <blockquote>
               Default
               <br>
               <code>false</code>
             </blockquote>
        </td>
        <td>
            <p>
                Enables damping follow movement, which leads to heavier / slower camera follow movement.
            </p>
        </td>
    </tr>
    <th colspan="2"></th>
    <thead>
        <tr>
            <th align="left" colspan="2">
                Dampening Value
            </th>
        </tr>
    </thead>   
    <tr>
        <td>
            <blockquote>
                Type
                <br>
                <code>bool</code>
              </blockquote>
             <blockquote>
               Default
               <br>
               <code>false</code>
             </blockquote>
        </td>
        <td>
            <p>
                Defines the weight of the damping movement. Lower values leads to slower follow.</p>
        </td>
    </tr>
</table>

#### FollowMode.SimpleFollow
<table>
    <thead>
        <tr>
            <th align="left" colspan="2">
                Follow Target Offset
            </th>
        </tr>
    </thead>    
    <tr>
        <td width="200">
            <blockquote>
                Type
                <br>
                <code>Vector3</code>
              </blockquote>
             <blockquote>
               Default
               <br>
               <code>Vector3(0, 0, 1)</code>
             </blockquote>
        </td>
        <td>
            <p>
                Sets the offset from the follow target. Use to it to position the <code>pcam3D</code> relative to its target.
            </p>
            <p>
                ⚠️ The 1 in the z value is to prevent. Attempting to set it to 0 will automatically set the z value to 0.001.
            </p>
        </td>
    </tr>
    <th colspan="2"></th>
    <thead>
        <tr>
            <th width="200" align="left" colspan="2">
                Damping
            </th>
        </tr>
    </thead>    
    <tr>
        <td>
            <blockquote>
                Type
                <br>
                <code>bool</code>
              </blockquote>
             <blockquote>
               Default
               <br>
               <code>false</code>
             </blockquote>
        </td>
        <td>
            <p>
                Enables damping follow movement, which leads to heavier / slower camera follow movement.
            </p>
        </td>
    </tr>
    <th colspan="2"></th>
    <thead>
        <tr>
            <th width="200" align="left" colspan="2">
                Dampening Value
            </th>
        </tr>
    </thead>   
    <tr>
        <td>
            <blockquote>
                Type
                <br>
                <code>bool</code>
              </blockquote>
             <blockquote>
               Default
               <br>
               <code>false</code>
             </blockquote>
        </td>
        <td>
            <p>
                Defines the weight of the damping movement. Lower values leads to slower follow.
            </p>
        </td>
    </tr>
</table>

## 👀 Look At
<table>
    <tr>
        <td width="200">
            <blockquote>
                Type
                <br>
                <code>Node3D</code>
            </blockquote>
            <blockquote>
                Default
                <br>
                <code>null</code>
            </blockquote>
        </td>
        <td>
            <p>
                Sets the forward vector of the <code>pcam_3D</code> to point towards a target <code>Node3D</code>. In effect, makes the <code>Camera3D</code> always look at a given target.
            </p>
        </td>
    </tr>
</table>

## 🌀 Tween Properties
<table>
    <tr>
        <td width="200">
            <blockquote>
                Type
                <br>
                <code>float</code>
            </blockquote>
            <blockquote>
                Default
                <br>
                <code>1.0</code>
            </blockquote>
        </td>
        <td>
            <p>
                Sets the duration of the transition to this camera in seconds.
            </p>
        </td>
    </tr>
</table>

### Transition
<table>
    <tr>
        <td width="200">
            <blockquote>
                Type
                <br>
                <code>Tween.TransitionType</code>
            </blockquote>
            <blockquote>
                Default
                <br>
                <code>Linear</code>
            </blockquote>
        </td>
        <td>
            <p>
                Sets the transition type, such as Sine, Circ, Bounce, when switching to this pcam.
            </p>
            <p>
                More information can be found at the <a href="https://docs.godotengine.org/en/latest/classes/class_tween.html#enum-tween-transitiontype">Godot's TransitionType documentation.</a>
            </p>
        </td>
    </tr>
</table>



### Ease
<table>
    <tr>
        <td width="200">
            <blockquote>
                Type
                <br>
                <code>Tween.EaseType</code>
            </blockquote>
            <blockquote>
                Default
                <br>
                <code>EaseInOut</code>
            </blockquote>
        </td>
        <td>
            <p>
                Defines the ease used for the camera tween to this node.
            </p>
            <p>
                More information can be found at the <a href="https://docs.godotengine.org/en/latest/classes/class_tween.html#enum-tween-easetype">Godot's Tween EaseType documentation.</a>
            </p>
            <p>
                ⚠️ The Ease property is disabled/hidden if the Transition property is set to Linear. This is to avoid any confusion due to Ease having no effect on a Linear Transition type.
            </p>
        </td>
    </tr>
</table>

---

# Methods

## `void set_priority(int priority)`
> Example: `pcam_3D.set_priority(10)`

Sets the priority of a given pcam - use this to switch between pcams.

Note: While it's possible to set the priority property of a pcam directly, it's shorter to use the setter method, as it does the exact same thing.

The property can be set manually with: `pcam3D.Properties.priority = value`. Again, calling the method is simply a shorthand.