![Wiki-PhantomCamera2D](https://user-images.githubusercontent.com/5159399/216775720-f97259db-b8d8-4e52-a995-d82f35abe2f7.png)
# Overview
> Inherits: Node2D

Shorten to `pcam_2D`, is used in 2D scenes and allows for following any node that is inherited from `Node2D`.

⚠️ A scene must contain a [`pcam_host`](https://github.com/ramokz/phantom-camera/wiki/PhantomCameraHost) for the `pcam_2D` node to work.

### Example Scene
Can be found in: `res://addons/phantom_camera/examples/2DExampleScene.tscn`

---

# Properties

## Priority
> Type: int

> Default: 0

Determines which Phantom Camera is currently used. The one with the highest priority will be what decides what pcam the scene's Camera2D is attached to.

Changing this property will send an event to the scene's pcam_host, which will then determine whether if the Priority value is greater than or equal to the current highest pcam property in the scene and reattach the Camera2D accordingly.

## 🏃 Follow
Enables the pcam to copy the movement of an assigned Node.

### Follow Target
> Type: Node2D

> Default: null

Determines which `Node2D` should be followed. The `pcam2D` will follow the position of the Follow Target based on the Follow Mode and its parameters.

### Follow Mode
> Type: Enum

> Default: None

Determines the logic of how the Camera2D should follow its target.

#### None
Disables any follow logic. This is to prevent any unintended behaviour after assigning a Follow target.

#### Glued Follow
Mimics the positional movement of the target.

##### Dampening
> Type: Bool

> Default: false

##### Dampening Value
> Type: Float

> Default: 10.0
Determines the damping value. Lower value leads to slower/heavier camera movement.

#### Simple Follow

##### Follow Target Offset
> Type: Vector2

> Default: Vector3(0, 0)

Sets the offset from the follow target. Use to it to position the `pcam2D` relative to its target.

##### Dampening
> Type: Bool

> Default: false

When enabled, makes the `pacm_2D`'s follow movement feel heavier and provides a more smooth follow behaviour.

##### Dampening Value
> Type: Float

> Default: 10.0

Determines the damping value. Lower value leads to slower/heavier camera movement.


### Follow Target Offset
> Type: Vector2

> Default: Vector2(0, 0)

Sets the offset from the follow target. Use to it to position the pcam node relative to its target.

## 📷 Zoom
> Type: Vector2

> Default: (0, 0)

Sets the zoom level for the Camera2D.

## 🌀 Tween Properties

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
> Example: `pcam_2D.set_priority(10)`

Sets the priority of a given pcam - use this to switch between pcams.
Note: While it's possible to set the priority property of a pcam directly, it's shorter to use the setter method, as it does the exact same thing.

The property can be set manually with: `pcam2D.Properties.priority = value`. Again, calling the method is simply a shorthand.