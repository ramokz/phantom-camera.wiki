<img src="https://raw.githubusercontent.com/ramokz/phantom-camera/1aa1f815f39ed99d3b7aa28d65380861f9c0b6e8/.github/assets/icons/Tween-On-Load.svg" width="256"/>

# Tween on Load

By default, the moment a `PhantomCamera` is instantiated, e.g., when loading a scene, and has the highest priority, it will perform its tween transition. This occurs even if it already has reached its target.

This is most obvious if a `PhantomCamera` has a long duration and a playable character can be moved the moment a scene is loaded.

To prevent this, you can optionally disable this behavior on the `Tween on Load` property in the inspector.