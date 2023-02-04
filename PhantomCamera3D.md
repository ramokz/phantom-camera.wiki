![Wiki-PhantomCamera3D](https://user-images.githubusercontent.com/5159399/216775794-37266ea3-9287-43f2-93ea-01168b725867.png)
# Overview
> Inherits: Node3D

Is used in 3D scenes and allows for following and/or looking at any node that is inherited from `Node3D`.

⚠️ A scene must contain a [`pcam_host`](https://github.com/ramokz/phantom-camera/wiki/PhantomCameraHost) for the `pcam_3D` node to work.

### Example Scene
Can be found in: `res://addons/phantom_camera/examples/3DExampleScene.tscn`

---

# Properties

## Priority
> Type: int

> Default: 0

Determines which Phantom Camera is currently used. The one with the highest priority will be what decides what pcam the scene's Camera3D is attached to.

Changing this property will send an event to the scene's pcam_host, which will then determine whether if the Priority value is greater than or equal to the current highest pcam property in the scene and reattach the Camera3D accordingly.

## Follow
Enables the pcam to copy the movement of an assigned Node.

### Follow Target
> Type: Node3D

> Default: null

Determines which Node3D should be followed. The `pcam3D` will follow the position of the Follow Target based on the Follow Mode and its parameters.

### Follow Mode
> Type: Enum

> Default: None

Determines the logic of how the Camera3D should follow its target.

#### None
Disables any follow logic. This is to prevent any unintended behaviour after assigning a Follow target.

#### Glued Follow
Mimics the positional movement of the target.

##### Dampening
> Type: Bool

> Default: false

When enabled, makes the `pacm_3D`'s follow movement feel heavier and provides a more smooth follow behaviour.

##### Dampening Value
> Type: Float

> Default: 10.0

Determines the damping value. Lower value leads to slower/heavier camera movement.

#### Simple Follow

##### Follow Target Offset
> Type: Vector3

> Default: Vector3(0, 0, 1)

Sets the offset from the follow target. Use to it to position the pcam node relative to its target. ⚠️ **Note** the 1 in the z value is to prevent. Attempting to set it to 0 will automatically set the z value to 0.001.  

##### Dampening
> Type: Bool

> Default: false

When enabled, makes the `pacm_3D`'s follow movement feel heavier and provides a more smooth follow behaviour.

##### Dampening Value
> Type: Float

> Default: 10.0

Determines the damping value. Lower value leads to slower/heavier camera movement.

#### Framed Follow
Not added yet. See [#78](https://github.com/ramokz/phantom-camera/issues/78)

#### 

## Look At
Changes the rotation of the pcam_3D by constantly looking at a given Target.
Note: This property is only for pcam_3D.
### Look At Target
> Type: Node3D

> Default: null

Sets the forward vector of the `pcam_3D` to point towards a target Node3D. In effect, makes the Camera3D always look at a given target.


## Tween Properties

Defines the tweening animation that occurs when moving to this pcam.

### Duration
> Type: float

> Default: 1.0

Sets the duration of the transition to this camera in seconds.

### Transition
> Type: Tween.TransitionType

> Default: Linear

Sets the transition type, such as Sine, Circ, Bounce, when switching to this pcam.

More information can be found at the [Godot's TransitionType documentation](https://docs.godotengine.org/en/latest/classes/class_tween.html#enum-tween-transitiontype).

### Ease
> Type: Tween.EaseType

> Default: EaseInOut
Defines the ease used for the camera tween to this node.

More information can be found at the [Godot's Tween EaseType documentation](https://docs.godotengine.org/en/latest/classes/class_tween.html#enum-tween-easetype).

⚠️ Note: The Ease property is disabled/hidden if the Transition property is set to Linear. This is to avoid any confusion due to Ease having no effect on a Linear Transition type.

---

# Methods

## `void set_priority(int priority)`
> Example: `pcam_3D.set_priority(10)`

Sets the priority of a given pcam - use this to switch between `pcams`.
Note: While it's possible to set the priority property of a pcam directly, it's shorter to use the setter method, as it does the exact same thing.

The property can be set manually with: `pcam3D.Properties.priority = value`. Again, calling the method is simply a shorthand.