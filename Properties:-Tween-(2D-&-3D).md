<img src="https://github.com/ramokz/phantom-camera/blob/1beeeddb5d05aa78b8fefc9e9da9d5d544e438c0/.github/assets/Icon-Tween.svg" height="256">

<h1>Tween</h1>
<p>
    Defines how <code>PhantomCameras</code> transitions between one another.
</p>

<p>
    By default it'll linearly ease from one to another, but can be changed to many other types.
</p>

<table>
    <thead>
        <tr>
            <th align="center" valign="top" width="1200">
              <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/dea63fd6136e716f5840fde05fe5db4bcd1aae2b/.github/assets/PhantomCamera2D.svg" width="32" height="32"/>
              <br/>
              <b>PhantomCamera2D</b>
            </th>
            <th align="center" valign="top" width="1200">
              <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/e0452e8c681ea51f9e678c903ad162a12037aa14/.github/assets/PhantomCamera3D.svg" width="32" height="32"/>
              <br/>
              <b>PhantomCamera3D</b>
            </th>
        </tr>
    </thead>
    <tr>
        <td align="center">
            <a href="https://raw.githubusercontent.com/ramokz/phantom-camera/main/.github/assets/videos/2D-Tweening.mp4">
                <b>Example Video</b>
            </a> 
        </td>
        <td align="center">
            <a href=https://raw.githubusercontent.com/ramokz/phantom-camera/main/.github/assets/videos/3D-Tweening.mp4">
                <b>Example Video</b>
            </a> 
        </td>
    </tr>
</table>

<h2>Duration</h2>
<p>
    Determines how long the transition between the previously active <code>PhantomCamera</code> and this one will be.
</p>

<h3>Properties</h3>
<table>
  <tr>
    <td width="1200">
      <h4>
        <code>float</code> Duration = <code>1</code>
      </h4>
      <p>
        The duration of the transition to this camera in seconds.
      </p>
      <p>
        For an instant switch between <code>PhantomCameras</code> apply a value of 0.
      </p>
    </td>
  </tr>
</table>

<hr>

<h2>Transition</h2>
<h3>Properties</h3>
<table>
  <tr>
    <td colspan="2" width="1200">
      <h4>
        <code>Tween.TransitionType</code> Transition = <code>Linear</code>
      </h4>
      <p>
        Sets the transition type, such as Sine, Circ, Bounce, when switching to this <code>pcam</code>.
      </p>
      <p>
        More information can be found at the <a href="https://docs.godotengine.org/en/latest/classes/class_tween.html#enum-tween-transitiontype">Godot's TransitionType documentation</a>.
      </p>
    </td>
  </tr>
  <tr>
    <td>
      Linear = <code>0</code>
    </td>
  </tr>
  <tr>
    <td>
      Sine = <code>1</code>
    </td>
  </tr>
  <tr>
    <td>
      Quint = <code>2</code>
    </td>
  </tr>
  <tr>
    <td>
      Quart = <code>3</code>
    </td>
  </tr>
  <tr>
    <td>
      Quad = <code>4</code>
    </td>
  </tr>
  <tr>
    <td>
      Expo = <code>5</code>
    </td>
  </tr>
  <tr>
    <td>
      Elastic = <code>6</code>
    </td>
  </tr>
  <tr>
    <td>
      Cubic = <code>7</code>
    </td>
  </tr>
  <tr>
    <td>
      Circ = <code>8</code>
    </td>
  </tr>
  <tr>
    <td>
      Bounce = <code>9</code>
    </td>
  </tr>
  <tr>
    <td>
      Back = <code>10</code>
    </td>
  </tr>
</table>

<hr>

<h2> Ease</h2>
<h3>Properties</h3>
<table>
  <tr>
    <td colspan="2" width="1200">
      <h4>
        <code>Tween.EaseType</code> Transition = <code>EaseInOut</code>
      </h4>
      <p>
        Defines the ease used for the camera tween to this node.
      </p>
      <p>
        More information can be found at the <a href="https://docs.godotengine.org/en/latest/classes/class_tween.html#enum-tween-easetype">Godot's EaseType documentation</a>.
      </p>
      <p>
        <b>Note:</b> The Ease property is disabled/hidden if the Transition property is set to Linear. This is to avoid any confusion due to Ease having no effect on a Linear Transition type. 
      </p>
    </td>
  </tr>
  <tr>
    <td>
      EaseIn = <code>0</code>
    </td>
  </tr>
  <tr>
    <td>
      EaseOut = <code>1</code>
    </td>
  </tr>
  <tr>
    <td>
      EaseInOut = <code>2</code>
    </td>
  </tr>
  <tr>
    <td>
      EaseOutIn = <code>3</code>
    </td>
  </tr>
</table>