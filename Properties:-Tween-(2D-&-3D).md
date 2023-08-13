<img src="https://github.com/ramokz/phantom-camera/blob/1beeeddb5d05aa78b8fefc9e9da9d5d544e438c0/.github/assets/Icon-Tween.svg" height="256">

<br>

<img src="https://raw.githubusercontent.com/ramokz/phantom-camera/2551d5060fba8d2d243ea84a9600ef380ef08046/.github/assets/icons/Resource.svg" width="32" />
<br>
<b>OBS:</b> This is a Resource type

<h1>Tween</h1>
<p>
    Defines how <code>PhantomCameras</code> transitions between one another.
</p>

<p>
    Is a resource that can be reused in multiple PhantomCameras.
</p>

<p>
    By default, it'll linearly ease from one to another, but can be changed to many other types.
</p>

<h2>Resource</h2>
<h3>Methods</h3>
<table>
  <tr>
    <td width="1200">
      <h4>
        <code>void</code> set_tween_resource (PhantomCameraTween resource)</code>
      </h4>
      <blockquote><b>Example:</b> pcam.set_tween_resource(resource)</blockquote>
      <p>Assigns a new PhantomCameraTween resource to the <code>PhantomCamera</code>.</p>
    </td>
  </tr>
<tr>
    <td width="1200">
      <h4>
        <code>PhantomCameraTween</code> set_tween_resource ()</code>
      </h4>
      <blockquote><b>Example:</b> pcam.get_tween_resource()</blockquote>
      <p>Gets the PhantomCameraTween resource assigned to the <code>PhantomCamera</code>.</p>
      <p>Returns null if there's nothing assigned to it.</p>
    </td>
  </tr>
</table>

<hr>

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

<h3>Methods</h3>
<table>
  <tr>
    <td width="1200">
      <h4>
        <code>void</code> set_tween_duration (float duration)</code>
      </h4>
      <blockquote><b>Example:</b> pcam.set_tween_duration(4.2)</blockquote>
      <p>
        Assigns a new Tween Duration value. The duration value is in seconds.
      </p>
      <p>
        Note: This will override and make the Tween Resource unique to this <code>PhantomCamera</code>.
      </p>
    </td>
  </tr>
<tr>
    <td width="1200">
      <h4>
        <code>float</code> get_tween_duration ()</code>
      </h4>
      <blockquote><b>Example:</b> pcam.get_tween_duration()</blockquote>
      <p>
         Gets the current Tween Duration value. The duration value is in seconds.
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

<h3>Methods</h3>
<table>
  <tr>
    <td width="1200">
      <h4>
        <code>void</code> set_tween_transition (Constants.TweenTransitions TransitionType)</code>
      </h4>
      <blockquote><b>Example:</b> pcam.set_tween_transition(pcam.Constants.TweenTransitions.QUART)</blockquote>
      <p>
        Assigns a new Tween Transition value.
      </p>
      <p>
        Note: This will override and make the Tween Resource unique to this <code>PhantomCamera</code>.
      </p>
    </td>
  </tr>
<tr>
    <td width="1200">
      <h4>
        <code>int</code> get_tween_transition ()</code>
      </h4>
      <blockquote><b>Example:</b> pcam.get_tween_transition()</blockquote>
      <p>
         Gets the current Tween Transition value.
      </p>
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

<h3>Methods</h3>
<table>
  <tr>
    <td width="1200">
      <h4>
        <code>void</code> set_tween_ease (Constants.TweenEases EaseType)</code>
      </h4>
      <blockquote><b>Example:</b> pcam.set_tween_ease(pcam.Constants.TweenEases.EASE_OUT)</blockquote>
      <p>
        Assigns a new Tween Ease value.
      </p>
      <p>
        Note: This will override and make the Tween Resource unique to this <code>PhantomCamera</code>.
      </p>
    </td>
  </tr>
<tr>
    <td width="1200">
      <h4>
        <code>int</code> get_tween_ease ()</code>
      </h4>
      <blockquote><b>Example:</b> pcam.get_tween_ease()</blockquote>
      <p>
         Gets the current Tween Ease value.
      </p>
    </td>
  </tr>
</table>