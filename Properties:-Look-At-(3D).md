<img src="https://github.com/ramokz/phantom-camera/blob/4c3fa378d380573895aed169f5e4e3cac962aad8/.github/assets/icons/Icon-Look-At.svg" height="256">

<h1>Look At</h1>

<p>
    Modifies the rotational value of the <code>Camera3D</code>. As the name implies, it uses the built-in Godot method for keeping a persistent look at a given target.
</p>
<h2>Look At Mode</h2>

<p>
    Sets the forward vector of the `PhantomCamera3D` to point towards either a single or multiple `Node3D`. In effect, this overrides the rotational property.
</p>

<h3>Properties</h3>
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
      <td width="140"align="center" valign="center">
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Look-At-(3D)#none">
          <img src="https://github.com/ramokz/phantom-camera/blob/4c3fa378d380573895aed169f5e4e3cac962aad8/.github/assets/icons/Icon-Look-At-None.svg"/>
        </a>
      </td>
      <td>
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Look-At-(3D)#none">None</a>
      </td>
    </tr>
    <tr>
      <td width="140" align="center" valign="center">
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Look-At-(3D)#mimic">
          <img src="https://github.com/ramokz/phantom-camera/blob/4c3fa378d380573895aed169f5e4e3cac962aad8/.github/assets/icons/Icon-Look-At-Mimic.svg"/>
        </a>
      </td>
      <td>
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Look-At-(3D)#mimic">Mimic</a>
      </td>
    </tr>
    <tr>
      <td width="140" align="center" valign="center">
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Look-At-(3D)#simple">
          <img src="https://github.com/ramokz/phantom-camera/blob/4c3fa378d380573895aed169f5e4e3cac962aad8/.github/assets/icons/Icon-Look-At-Simple.svg"/>
        </a>
      </td>
      <td>
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Look-At-(3D)#simple">Simple</a>
      </td>
    </tr>
    <tr>
      <td width="140" align="center" valign="center">
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Look-At-(3D)#group">
          <img src="https://github.com/ramokz/phantom-camera/blob/4c3fa378d380573895aed169f5e4e3cac962aad8/.github/assets/icons/Icon-Look-At-Group.svg"/>
        </a>
      </td>
      <td>
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Look-At-(3D)#group">Group</a>
      </td>
    </tr>
</table>

<hr/>

<img src="https://github.com/ramokz/phantom-camera/blob/4c3fa378d380573895aed169f5e4e3cac962aad8/.github/assets/icons/Icon-Look-At-None.svg" height="128"/>

## None
This is the default Look At Mode, where all look at logic is disabled. This is to prevent any unintended behavior after assigning a Look At target.

<hr>

<img src="https://github.com/ramokz/phantom-camera/blob/4c3fa378d380573895aed169f5e4e3cac962aad8/.github/assets/icons/Icon-Look-At-Mimic.svg" height="128"/>
<h2>Mimic</h2>
<p>
The simplest of the available options. Effectively copies the rotational value of the targeted `Node3D`
</p>

### Properties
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

<h3>Methods</h3>
<table>
    <tr>
        <td width="1200">
            <h4><code>int</code> get_look_at_mode ()</h4>
            <blockquote><b>Example:</b> pcam.get_look_at_mode()</blockquote>
            <p>Gets Look At Mode. Value is based on LookAtMode enum.
            <br/>
            <b>Note:</b> To set a new Look At Mode, a separate PhantomCamera3D should be used.</p>
        </td>
    </tr>
</table>

<hr>

<img src="https://github.com/ramokz/phantom-camera/blob/4c3fa378d380573895aed169f5e4e3cac962aad8/.github/assets/icons/Icon-Look-At-Simple.svg" height="128"/>
<h2>Simple</h2>
<p>
Similar to `Mimic`, but allows for offsetting the position that is being looked at.
</p>

<h3> Properties </h3>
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

<h3>Methods</h3>
<table>
    <tr>
        <td width="1200">
            <h4><code>int</code> get_look_at_mode ()</h4>
            <blockquote><b>Example:</b> pcam.get_look_at_mode()</blockquote>
            <p>Gets Look At Mode. Value is based on LookAtMode enum.
            <br/>
            <b>Note:</b> To set a new Look At Mode, a separate PhantomCamera3D should be used.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_look_at_target (<code>Node3D</code> target)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_target_node(target)</blockquote>
            <p>Assigns a new <code>Node3D</code> as the Look At Target.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>any</code> get_look_at_target ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_target_node()</blockquote>
            <p>Gets the current <code>Node3D</code> target. If there's no target assigned it will return <code>null</code>.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_look_at_target_offset (<code>Vector3</code> offset)</h4>
            <blockquote><b>Example:</b> pcam.set_look_at_target_offset(target)</blockquote>
            <p>Assigns a new <code>Vector3</code> to the Look At Target Offset value.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>Vector3</code> get_look_at_target_offset ()</h4>
            <blockquote><b>Example:</b> pcam.get_look_at_target_offset()</blockquote>
            <p>Gets the current Look At Target Offset value.</p>
        </td>
    </tr>
</table>

<hr>


<img src="https://github.com/ramokz/phantom-camera/blob/4c3fa378d380573895aed169f5e4e3cac962aad8/.github/assets/icons/Icon-Look-At-Group.svg" height="128"/>

<h2>Group</h2>

<p>
    Allows for multiple targets to be looked at. The camera will look at the centre of the assigned targets' <code>Vector3</code> coordinate.
</p>

<h3> Properties </h3>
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

<h3>Methods</h3>
<table>
    <tr>
        <td width="1200">
            <h4><code>int</code> get_look_at_mode ()</h4>
            <blockquote><b>Example:</b> pcam.get_look_at_mode()</blockquote>
            <p>Gets Look At Mode. Value is based on LookAtMode enum.
            <br/>
            <b>Note:</b> To set a new Look At Mode, a separate PhantomCamera3D should be used.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> append_look_at_group_node (<code>Node3D</code> target)</h4>
            <blockquote><b>Example:</b> pcam.append_look_at_group_node(target)</blockquote>
            <p>Appends <code>Node3D</code> to Look At Group array.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> append_look_at_group_node_array (<code>Array[Node3D]</code> nodes)</h4>
            <blockquote><b>Example:</b> pcam.append_look_at_group_node_array(nodes)</blockquote>
            <p>Appends array of type <code>Node3D</code> to Look At Group array.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> erase_look_at_group_node (<code>Node3D</code> target)</h4>
            <blockquote><b>Example:</b> pcam.erase_look_at_group_node(target)</blockquote>
            <p>Removes <code>Node3D</code> from Look At Group array.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>Array[Node3D]</code> get_look_at_group_nodes ()</h4>
            <blockquote><b>Example:</b> pcam.get_look_at_group_nodes()</blockquote>
            <p>Gets all the <code>Node3D</code> nodes in Look At Group array. </p>
        </td>
    </tr>
</table>