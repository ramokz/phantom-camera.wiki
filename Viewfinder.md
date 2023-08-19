
<img src="https://raw.githubusercontent.com/ramokz/phantom-camera/main/.github/assets/icons/Icon-Viewfinder.svg" height="256" />
<h1>Viewfinder</h1>

https://github.com/ramokz/phantom-camera/assets/5159399/6c9d1653-b4c6-4b5d-8855-402776645689

<p>Preview what the <code>Camera2D</code> / <code>Camera3D</code> sees when attached to a PhantomCamera. Accessible from the bottom panel labelled <code>Phantom Camera</code>. The viewfinder rendering of the scene will only work when the combination of a <code>Camera</code>, <code>PhantomCameraHost</code> and <code>PhantomCamera</code> are present in the scene.</p>

### Dead Zones
![image](https://github.com/ramokz/phantom-camera/assets/5159399/d47d467b-ed3f-4cab-b2db-9eb573abb712)

When Follow Mode is set to Framed, dead zones will also be visible in the viewfinder and, if enabled, when playing the game from the editor.

*Note:* Dead Zones will ***never*** be visible in build exports.

### Empty States
![image](https://github.com/ramokz/phantom-camera/assets/5159399/1be8bc28-d25d-464f-a96d-254988492445)
When creating a new scene, the Viewfinder will not work by default due to the missing required nodes.
To improve the user experience, and to provide better guidance for why it isn't working, the Viewfinder provides a quick and simple button flow to adding any missing required nodes.

### *About 2D Support*
Most of the setup is there, however, getting the 2D view to render in the viewfinder doesn't quite work yet.
Issue can be found here: https://github.com/ramokz/phantom-camera/issues/105