<img src="https://github.com/ramokz/phantom-camera/blob/4c3fa378d380573895aed169f5e4e3cac962aad8/.github/assets/icons/Icon-Follow.svg" height="256">

<h1>Follow</h1>

<h2>Follow Mode</h2>

<p>
    Enables the <code>PhantomCamera</code> to follow the location of either one or many targets.
</p>

<h3>Properties</h3>
<table>
  <tr>
    <td width="1200" colspan="4">
        <h4>
          <code>enum</code> FollowMode = <code>None</code>
        </h4>
        <p>
          Determines the logic of which and how many targets should be followed.
        </p>
        <p>
          The options are:
        </p>
      </td>
    </tr>
    <tr>
      <td width="140"align="center" valign="center">
          <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Follow-(2D-&-3D)#none">
            <img src="https://github.com/ramokz/phantom-camera/blob/98213a142c8385f89ea1177cd4e6fd910fbf3ed9/.github/assets/icons/Follow-None.svg"/>
          </a>
      </td>
      <td>
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Follow-(2D-&-3D)#none">None</a>
      </td>
    </tr>
    <tr>
      <td width="140"align="center" valign="center">
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Follow-(2D-&-3D)#glued">
          <img src="https://github.com/ramokz/phantom-camera/blob/98213a142c8385f89ea1177cd4e6fd910fbf3ed9/.github/assets/icons/Follow-Glued.svg"/>
        </a>
      </td>
      <td>
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Follow-(2D-&-3D)#glued">Glued</a>
      </td>
    </tr>
    <tr>
      <td width="140"align="center" valign="center">
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Follow-(2D-&-3D)#simple">
          <img src="https://github.com/ramokz/phantom-camera/blob/98213a142c8385f89ea1177cd4e6fd910fbf3ed9/.github/assets/icons/Follow-Simple.svg"/>
        </a>
      </td>
      <td>
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Follow-(2D-&-3D)#simple">Simple</a>
      </td>
    </tr>
    <tr>
      <td width="140"align="center" valign="center">
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Follow-(2D-&-3D)#group">
          <img src="https://github.com/ramokz/phantom-camera/blob/98213a142c8385f89ea1177cd4e6fd910fbf3ed9/.github/assets/icons/Follow-Group.svg"/>
        </a>
      </td>
      <td>
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Follow-(2D-&-3D)#group">Group</a>
      </td>
    </tr>
<tr>
      <td width="140"align="center" valign="center">
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Follow-(2D-&-3D)#path">
          <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/main/.github/assets/icons/Follow-Path.svg"/>
        </a>
      </td>
      <td>
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Follow-(2D-&-3D)#path">Path</a>
      </td>
    </tr>
    <tr>
      <td width="140"align="center" valign="center">
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Follow-(2D-&-3D)#framed">
          <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/444f220190ae3b86c5f57d1a2b5706a4dcc69b12/.github/assets/icons/Follow-Framed.svg"/>
        </a>
      </td>
      <td>
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Follow-(2D-&-3D)#framed">Framed</a>
      </td>
    </tr>
    <tr>
      <td width="140"align="center" valign="center">
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Follow-(2D-&-3D)#third-person">
          <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/main/.github/assets/icons/Follow-Third-Person.svg"/>
        </a>
      </td>
      <td>
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Follow-(2D-&-3D)#third-person">Third Person</a>
      </td>
    </tr>
</table>

<hr/>

<img src="https://github.com/ramokz/phantom-camera/blob/98213a142c8385f89ea1177cd4e6fd910fbf3ed9/.github/assets/icons/Follow-None.svg"/>

<h2>None</h2>

This is the default Follow Mode, where all follow logic is disabled. This is to prevent any unintended behavior after assigning a Follow target.

<hr/>

<img src="https://github.com/ramokz/phantom-camera/blob/98213a142c8385f89ea1177cd4e6fd910fbf3ed9/.github/assets/icons/Follow-Glued.svg"/>

<h2>Glued</h2>
Mimics the positional movement of the target.

<p>
    This is the simplest of the follow modes and, likely, requires additional external logic.
</p>

<h3>Properties</h3>

<table>
  <tr>
    <td colspan="2">
        <h4>
          <code>bool</code> Damping = <code>false</code>
        </h4>
        <p>
          Enables damping follow movement, which leads to heavier / slower camera follow movement.
        </p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <h4>
          <code>float</code> Damping Value = <code>10</code>
        </h4>
        <blockquote>Requires: <code>Damping</code> = <code>true</code> </blockquote>
        <p>
          Defines the weight of the damping movement. Lower values lead to slower / heavier follow movement.
        </p>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/dea63fd6136e716f5840fde05fe5db4bcd1aae2b/.github/assets/PhantomCamera2D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera2D</b>
    </td>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/e0452e8c681ea51f9e678c903ad162a12037aa14/.github/assets/PhantomCamera3D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera3D</b>
    </td>
  </tr>
  <tr>
    <td>
        <h4>
          <code>Node2D</code> Follow Target = <code>null</code>
        </h4>
        <p>
          Determines which <code>Node2D</code> should be followed. The camera will follow the position of the <code>Follow Target</code> based on the <code>Follow Mode</code> and its parameters.
        </p>
    </td>
    <td>
      <h4>
        <code>Node3D</code> Follow Target = <code>null</code>
      </h4>
      <p>
        Determines which <code>Node3D</code> should be followed. The camera will follow the position of the <code>Follow Target</code> based on the <code>Follow Mode</code> and its parameters. 
      </p>
    </td>
  </tr>
</table>

<h3>Methods</h3>
<table>
    <tr>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/dea63fd6136e716f5840fde05fe5db4bcd1aae2b/.github/assets/PhantomCamera2D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera2D</b>
    </td>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/e0452e8c681ea51f9e678c903ad162a12037aa14/.github/assets/PhantomCamera3D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera3D</b>
    </td>
    </tr>
    <tr>
        <td width="1200" colspan="2">
          <h4><code>int</code> get_follow_mode ()</code></h4>
          <blockquote><b>Example:</b> pcam.get_follow_mode()</blockquote>
            <p>Gets the current follow mode as an enum int based on <code>Constants.FOLLOW_MODE</code> enum.</p>
            <p>Note: Setting Follow Mode purposely not added. A separate <code>PhantomCamera</code> should be used instead.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_target_node (<code>Node2D</code> target)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_target_node(target)</blockquote>
            <p>Assigns a new <code>Node2D</code> as the Follow Target.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_follow_target_node (<code>Node3D</code> target)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_target_node(target)</blockquote>
            <p>Assigns a new <code>Node3D</code> as the Follow Target.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>Node2D</code> get_follow_target_node ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_target_node()</blockquote>
            <p>Gets the current <code>Node2D</code> target.</p>
        </td>
        <td width="1200">
            <h4><code>Node3D</code> get_follow_target_node ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_target_node()</blockquote>
            <p>Gets the current <code>Node3D</code> target.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_has_damping (<code>bool</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_has_damping(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_follow_has_damping (<code>bool</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_has_damping(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>bool</code> get_follow_has_damping ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_has_damping()</blockquote>
            <p>Assigns new Damping value.</p>
        </td>
        <td width="1200">
            <h4><code>bool</code> get_follow_has_damping ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_has_damping()</blockquote>
            <p>Assigns new Damping value.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_damping_value (<code>float</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_damping_value(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_follow_damping_value (<code>float</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_damping_value(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>float</code> get_follow_damping_value ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_damping_value()</blockquote>
            <p>Gets the currents Follow Damping property.</p>
        </td>
        <td width="1200">
            <h4><code>float</code> get_follow_damping_value ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_damping_value()</blockquote>
            <p>Gets the currents Follow Damping property.</p>
        </td>
    </tr>
</table>

<hr/>

<img src="https://github.com/ramokz/phantom-camera/blob/98213a142c8385f89ea1177cd4e6fd910fbf3ed9/.github/assets/icons/Follow-Simple.svg"/>

<h2>Simple</h2>

<p>
    Has similar logic to glued, but with the additional option to be offset from its target location.
</p>

<h3>Properties</h3>
<table>
  <tr>
    <td colspan="2">
        <h4>
          <code>bool</code> Damping = <code>false</code>
        </h4>
        <p>
          Enables damping follow movement, which leads to heavier / slower camera follow movement.
        </p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <h4>
          <code>float</code> Damping Value = <code>10</code>
        </h4>
        <blockquote>Requires: <code>Damping</code> = <code>true</code> </blockquote>
        <p>
          Defines the weight of the damping movement. Lower values lead to slower / heavier follow movement.
        </p>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/dea63fd6136e716f5840fde05fe5db4bcd1aae2b/.github/assets/PhantomCamera2D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera2D</b>
    </td>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/e0452e8c681ea51f9e678c903ad162a12037aa14/.github/assets/PhantomCamera3D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera3D</b>
    </td>
  </tr>
  <tr>
    <td>
        <h4>
          <code>Node2D</code> Follow Target = <code>null</code>
        </h4>
        <p>
          Determines which <code>Node2D</code> should be followed. The camera will follow the position of the <code>Follow Target</code> based on the <code>Follow Mode</code> and its parameters.
        </p>
    </td>
    <td>
      <h4>
        <code>Node3D</code> Follow Target = <code>null</code>
      </h4>
      <p>
        Determines which <code>Node3D</code> should be followed. The camera will follow the position of the <code>Follow Target</code> based on the <code>Follow Mode</code> and its parameters. 
      </p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>
        <code>Vector2</code> Target Offset = <code>Vector2(0,0)</code>
      </h4>
      <blockquote>
        Requires: <code>Follow Target</code> = <code>Node2D</code>
      </blockquote>
      <p>
        Offsets the targeted centre of the Rect2's bounding box.
      </p>
    </td>
    <td valign="top">
      <h4>
        <code>Vector3</code> Target Offset = <code>Vector3(0,0,0)</code>
      </h4>
      <blockquote>
        Requires: <code>Follow Target</code> = <code>Node3D</code>
      </blockquote>
      <p>
        Offsets the targeted centre of the AABB's bounding box.
      </p>
    </td>
  </tr>
</table>

<h3>Methods</h3>
<table>
    <tr>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/dea63fd6136e716f5840fde05fe5db4bcd1aae2b/.github/assets/PhantomCamera2D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera2D</b>
    </td>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/e0452e8c681ea51f9e678c903ad162a12037aa14/.github/assets/PhantomCamera3D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera3D</b>
    </td>
    </tr>
    <tr>
        <td width="1200" colspan="2">
          <h4><code>int</code> get_follow_mode ()</code></h4>
          <blockquote><b>Example:</b> pcam.get_follow_mode()</blockquote>
            <p>Gets the current follow mode as an enum int based on <code>Constants.FOLLOW_MODE</code> enum.</p>
            <p>Note: Setting Follow Mode purposely not added. A separate <code>PhantomCamera</code> should be used instead.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_target_node (<code>Node2D</code> target)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_target_node(target)</blockquote>
            <p>Assigns a new <code>Node2D</code> as the Follow Target.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_follow_target_node (<code>Node3D</code> target)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_target_node(target)</blockquote>
            <p>Assigns a new <code>Node3D</code> as the Follow Target.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>Node2D</code> get_follow_target_node ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_target_node()</blockquote>
            <p>Gets the current <code>Node2D</code> target.</p>
        </td>
        <td width="1200">
            <h4><code>Node3D</code> get_follow_target_node ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_target_node()</blockquote>
            <p>Gets the current <code>Node3D</code> target.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_target_offset (<code>Vector2</code> offset)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_target_offset(offset)</blockquote>
            <p>Assigns a new <code>Vector2</code> for the Follow Target Offset property.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_follow_target_offset (<code>Vector3</code> offset)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_target_offset(offset)</blockquote>
            <p>Assigns a new <code>Vector3</code> for the Follow Target Offset property.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>Vector2</code> get_follow_target_offset ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_target_offset()</blockquote>
            <p>Gets the current <code>Vector2</code> for the Follow Target Offset property.</p>
        </td>
        <td width="1200">
            <h4><code>Vector3</code> get_follow_target_offset ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_target_offset()</blockquote>
            <p>Gets the current <code>Vector3</code> for the Follow Target Offset property.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_has_damping (<code>bool</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_has_damping(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_follow_has_damping (<code>bool</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_has_damping(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>bool</code> get_follow_has_damping ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_has_damping()</blockquote>
            <p>Assigns new Damping value.</p>
        </td>
        <td width="1200">
            <h4><code>bool</code> get_follow_has_damping ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_has_damping()</blockquote>
            <p>Assigns new Damping value.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_damping_value (<code>float</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_damping_value(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_follow_damping_value (<code>float</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_damping_value(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
    </tr>
</table>

<hr/>

<img src="https://github.com/ramokz/phantom-camera/blob/98213a142c8385f89ea1177cd4e6fd910fbf3ed9/.github/assets/icons/Follow-Group.svg"/>

<h2>Group</h2>

<p>
    Allows for multiple nodes to be selected.
</p>

<h3>Properties</h3>

<table>
  <tr>
    <td colspan="2">
        <h4>
          <code>Array</code> Group Targets = <code>null</code>
        </h4>
        <p>
          Sets a group of Nodes to be followed. An AABB (3D) and Rect2(2D) bounding box will be created around the target Nodes where the camera will track the centre of this bounding box.
        </p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <h4>
          <code>bool</code> Damping = <code>false</code>
        </h4>
        <p>
          Enables damping follow movement, which leads to heavier / slower camera follow movement.
        </p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <h4>
          <code>float</code> Damping Value = <code>10</code>
        </h4>
        <blockquote>Requires: <code>Damping</code> = <code>true</code> </blockquote>
        <p>
          Defines the weight of the damping movement. Lower values lead to slower / heavier follow movement.
        </p>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/dea63fd6136e716f5840fde05fe5db4bcd1aae2b/.github/assets/PhantomCamera2D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera2D</b>
    </td>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/e0452e8c681ea51f9e678c903ad162a12037aa14/.github/assets/PhantomCamera3D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera3D</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <p>Equivalent of this in 2D is defined in the <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Zoom-(2D)"><code>Zoom Property</code></a></p>
    </td>
    <td>
      <h4>
        <code>float</code> Distance = <code>1</code>
      </h4>
      <p>Sets a group of Nodes to be followed. An AABB bounding box will be created around the target Nodes where the camera will track the centre of this bounding box.</p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>
        <code>bool</code> Auto Zoom = <code>false</code>
      </h4>
      <p>
        Sets a group of Nodes to be followed. An AABB bounding box will be created around the target Nodes where the camera will track the centre of this bounding box.
      </p>
    </td>
    <td>
      <h4>
        <code>bool</code> Auto Distance = <code>false</code>
      </h4>
      <p>
        Enables the camera to automatically distance itself based on the targets' distances between each other.
      </p>
      <p>
        It looks at the longest axis between the different targets and interpolates the distance length between the <code>Minimum Distance</code> and <code>Maximum Distance</code> properties below.
      </p>
      <p>
        <b>Note:</b> Enabling this property hides and disables the Distance property (above) as this effectively overrides that value.
      </p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>
        <code>float</code> Min Zoom = <code>1</code>
      </h4>
      <p>
        Sets the minimum zoom level for the camera.
      </p>
    </td>
    <td valign="top">
      <h4>
        <code>float</code> Min Distance = <code>1</code>
      </h4>
      <p>
        Sets the minimum distance between the camera.
      </p>
      <p>
        <b>Note:</b> This distance will only ever be reached when all the targets' positions are in the exact same <code>Vector3</code> coordinate. 
      </p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>
        <code>float</code> Max Zoom = <code>5</code>
      </h4>
      <p>
        Sets the maximum zoom level between the camera.
      </p>
    </td>
    <td valign="top">
      <h4>
        <code>float</code> Max Distance = <code>5</code>
      </h4>
      <p>
        Sets the maximum distance between the camera.
      </p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>
        <code>Vector4</code> Zoom Margin = <code>Vector4(0,0,0,0)</code>
      </h4>
      <p>
        Determines how close to the edges the targets are allowed to be.
      </p>
      <p>
        The Vector4 parameter order goes: Left - Top - Right - Bottom.
      </p>
      <p>
    </td>
    <td valign="top">
      <h4>
        <code>float</code> Auto Distance Divisor = <code>10</code>
      </h4>
      <p>
        Determines the speed of the <code>Auto Distance</code> calculation reaches the maximum distance. The higher the value, the faster the maximum distance is reached.
      </p>
      <p>  
        This value should be based on the sizes of the Distance Limitations above. E.g. if the value between the <code>Minimum Distance</code> and <code>Maximum Distance</code> is small short, consider keeping the number low and vice versa.
      </p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>
        <code>Vector2</code> Target Offset = <code>Vector2(0,0)</code>
      </h4>
      <p>
        Offsets the targeted centre of the Rect2's bounding box.
      </p>
    </td>
    <td valign="top">
      <h4>
        <code>Vector3</code> Target Offset = <code>Vector3(0,0,0)</code>
      </h4>
      <p>
        Offsets the targeted centre of the AABB's bounding box.
      </p>
    </td>
  </tr>
</table>

<h3>Methods</h3>
<table>
    <tr>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/dea63fd6136e716f5840fde05fe5db4bcd1aae2b/.github/assets/PhantomCamera2D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera2D</b>
    </td>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/e0452e8c681ea51f9e678c903ad162a12037aa14/.github/assets/PhantomCamera3D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera3D</b>
    </td>
    </tr>
    <tr>
        <td width="1200" colspan="2">
          <h4><code>int</code> get_follow_mode ()</code></h4>
          <blockquote><b>Example:</b> pcam.get_follow_mode()</blockquote>
            <p>Gets the current follow mode as an enum int based on <code>Constants.FOLLOW_MODE</code> enum.</p>
            <p>Note: Setting Follow Mode purposely not added. A separate <code>PhantomCamera</code> should be used instead.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_target_offset (<code>Vector2</code> offset)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_target_offset(offset)</blockquote>
            <p>Assigns a new <code>Vector2</code> for the Follow Target Offset property.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_follow_target_offset (<code>Vector3</code> offset)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_target_offset(offset)</blockquote>
            <p>Assigns a new <code>Vector3</code> for the Follow Target Offset property.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>Vector2</code> get_follow_target_offset ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_target_offset()</blockquote>
            <p>Gets the current <code>Vector2</code> for the Follow Target Offset property.</p>
        </td>
        <td width="1200">
            <h4><code>Vector3</code> get_follow_target_offset ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_target_offset()</blockquote>
            <p>Gets the current <code>Vector3</code> for the Follow Target Offset property.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_has_damping (<code>bool</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_has_damping(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_follow_has_damping (<code>bool</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_has_damping(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>bool</code> get_follow_has_damping ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_has_damping()</blockquote>
            <p>Assigns new Damping value.</p>
        </td>
        <td width="1200">
            <h4><code>bool</code> get_follow_has_damping ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_has_damping()</blockquote>
            <p>Assigns new Damping value.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_damping_value (<code>float</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_damping_value(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_follow_damping_value (<code>float</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_damping_value(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>float</code> get_follow_damping_value ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_damping_value()</blockquote>
            <p>Gets the currents Follow Damping property.</p>
        </td>
        <td width="1200">
            <h4><code>float</code> get_follow_damping_value ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_damping_value()</blockquote>
            <p>Gets the currents Follow Damping property.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <p>Equivalent of this in 2D is defined in the <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Zoom-(2D)#--------void-set_zoom-vector2-zoom------">set_zoom</a></p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_follow_distance (<code>float</code> distance)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_distance(distance)</blockquote>
            <p>Assigns a new Follow Distance value.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <p>Equivalent of this in 2D is defined in the <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Zoom-(2D)#------------vector2-get_zoom-----------">get_zoom</a></p>
        </td>
        <td width="1200">
            <h4><code>float</code> get_follow_distance ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_distance()</blockquote>
            <p>Gets Follow Distance value.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> append_follow_group_node (<code>Node2D</code> node)</h4>
            <blockquote><b>Example:</b> pcam.append_follow_group_node(node)</blockquote>
            <p>Adds a single <code>Node2D</code> to Follow Group array.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> append_follow_group_node (<code>Node3D</code> node)</h4>
            <blockquote><b>Example:</b> pcam.append_follow_group_node(node)</blockquote>
            <p>Adds a single <code>Node3D</code> to Follow Group array.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> append_follow_group_node_array (<code>Array[Node2D]</code> nodes)</h4>
            <blockquote><b>Example:</b> pcam.append_follow_group_node_array(nodes)</blockquote>
            <p>Adds an Array of type <code>Node2D</code> to Follow Group array.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> append_follow_group_node_array (<code>Array[Node3D]</code> nodes)</h4>
            <blockquote><b>Example:</b> pcam.append_follow_group_node_array(nodes)</blockquote>
            <p>Adds an Array of type <code>Node3D</code> to Follow Group array.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> erase_follow_group_node (<code>Node2D</code> node)</h4>
            <blockquote><b>Example:</b> pcam.erase_follow_group_node(node)</blockquote>
            <p>Removes <code>Node2D</code> from Follow Group array.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> erase_follow_group_node (<code>Node3D</code> node)</h4>
            <blockquote><b>Example:</b> pcam.erase_follow_group_node(node)</blockquote>
            <p>Removes <code>Node3D</code> from Follow Group array.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>Array[Node2D]</code> get_follow_group_nodes ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_group_nodes()</blockquote>
            <p>Gets all <code>Node2D</code> from Follow Group array.</p>
        </td>
        <td width="1200">
            <h4><code>Array[Node3D]</code> get_follow_group_nodes ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_group_nodes()</blockquote>
            <p>Gets all <code>Node3D</code> from Follow Group array.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_auto_zoom (<code>bool</code> is_auto_zoom)</h4>
            <blockquote><b>Example:</b> pcam.set_auto_zoom(is_auto_zoom)</blockquote>
            <p>Enables or disables <code>Auto zoom</code> when using <code>Group Follow</code>.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_auto_follow_distance (<code>bool</code> is_auto_distance)</h4>
            <blockquote><b>Example:</b> pcam.set_auto_follow_distance(is_auto_distance)</blockquote>
            <p>Enables or disables <code>Auto Follow Distance</code> when using <code>Group Follow</code>.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>bool</code> get_auto_zoom ()</h4>
            <blockquote><b>Example:</b> pcam.get_auto_zoom()</blockquote>
            <p>Gets <code>Auto Zoom</code> state.</p>
        </td>
        <td width="1200">
            <h4><code>bool</code> get_auto_follow_distance ()</h4>
            <blockquote><b>Example:</b> pcam.get_auto_follow_distance()</blockquote>
            <p>Gets Auto Distance state.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_min_auto_zoom (<code>float</code> min_zoom)</h4>
            <blockquote><b>Example:</b> pcam.set_auto_zoom(min_zoom)</blockquote>
            <p>Assigns new <code>Min Auto Zoom</code> value.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_min_auto_follow_distance (<code>float</code> min_distance)</h4>
            <blockquote><b>Example:</b> pcam.set_min_auto_follow_distance(min_distance)</blockquote>
            <p>Assigns new <code>Min Auto Distance</code> value.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>float</code> get_min_auto_zoom ()</h4>
            <blockquote><b>Example:</b> pcam.get_auto_zoom()</blockquote>
            <p>Gets <code>Min Auto Zoom</code> value.</p>
        </td>
        <td width="1200">
            <h4><code>float</code> get_min_auto_follow_distance ()</h4>
            <blockquote><b>Example:</b> pcam.get_min_auto_follow_distance()</blockquote>
            <p>Gets <code>Min Auto Distance</code> value.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_max_auto_zoom (<code>float</code> max_zoom)</h4>
            <blockquote><b>Example:</b> pcam.set_max_auto_zoom(max_zoom)</blockquote>
            <p>Assigns new <code>Max Auto Zoom</code> value.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_max_auto_follow_distance (<code>float</code> max_distance)</h4>
            <blockquote><b>Example:</b> pcam.set_max_auto_follow_distance(max_distance)</blockquote>
            <p>Assigns new <code>Max Auto Distance</code> value.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>float</code> get_max_auto_zoom ()</h4>
            <blockquote><b>Example:</b> pcam.get_max_auto_zoom()</blockquote>
            <p>Gets <code>Max Auto Zoom</code> value.</p>
        </td>
        <td width="1200">
            <h4><code>float</code> get_max_auto_follow_distance ()</h4>
            <blockquote><b>Example:</b> pcam.get_min_auto_follow_distance()</blockquote>
            <p>Gets <code>Min Follow Distance</code> value.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_zoom_auto_margin (<code>Vector4</code> auto_margin)</h4>
            <blockquote><b>Example:</b> pcam.set_zoom_auto_margin(auto_margin)</blockquote>
            <p>Assigns new <code>Zoom Auto Margin</code> value.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_auto_follow_distance_divisor (<code>float</code> distance_divisor)</h4>
            <blockquote><b>Example:</b> pcam.get_auto_follow_distance_divisor(distance_divisor)</blockquote>
            <p>Assigns new <code>Auto Follow Distance Divisor</code> value.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>float</code> get_zoom_auto_margin ()</h4>
            <blockquote><b>Example:</b> pcam.get_zoom_auto_margin()</blockquote>
            <p>Gets <code>Zoom Auto Margin</code> value.</p>
        </td>
        <td width="1200">
            <h4><code>float</code> get_auto_follow_distance_divisor ()</h4>
            <blockquote><b>Example:</b> pcam.get_auto_follow_distance_divisor()</blockquote>
            <p>Gets <code>Auto Follow Divisor</code> value.</p>
        </td>
    </tr>
</table>

<hr/>

<img src="https://raw.githubusercontent.com/ramokz/phantom-camera/main/.github/assets/icons/Follow-Path.svg"/>

<h2>Path</h2>

<p>
   Follows a target while being positionally confined to a Path node. The position on the path is based on the closest baked point relative to the target's position.
</p>

<h3>Properties</h3>
<table>
  <tr>
    <td colspan="2">
        <h4>
          <code>bool</code> Damping = <code>false</code>
        </h4>
        <p>
          Enables damping follow movement, which leads to heavier / slower camera follow movement.
        </p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <h4>
          <code>float</code> Damping Value = <code>10</code>
        </h4>
        <blockquote>Requires: <code>Damping</code> = <code>true</code> </blockquote>
        <p>
          Defines the weight of the damping movement. Lower values lead to slower / heavier follow movement.
        </p>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/dea63fd6136e716f5840fde05fe5db4bcd1aae2b/.github/assets/PhantomCamera2D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera2D</b>
    </td>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/e0452e8c681ea51f9e678c903ad162a12037aa14/.github/assets/PhantomCamera3D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera3D</b>
    </td>
  </tr>
  <tr>
    <td>
        <h4>
          <code>Node2D</code> Follow Target = <code>null</code>
        </h4>
        <p>
          Determines which <code>Node2D</code> should be followed. The camera will follow the position of the <code>Follow Target</code> based on the <code>Follow Mode</code> and its parameters.
        </p>
    </td>
    <td>
      <h4>
        <code>Node3D</code> Follow Target = <code>null</code>
      </h4>
      <p>
        Determines which <code>Node3D</code> should be followed. The camera will follow the position of the <code>Follow Target</code> based on the <code>Follow Mode</code> and its parameters. 
      </p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>
        <code>Path2D</code> Follow Path = <code>null</code>
      </h4>
      <p>
        Determines which <code>Path2D</code> the PhantomCamera2D should be bound to. The camera will follow the position of the <code>Follow Target</code> while sticking to the closest point on the path. 
      </p>
    </td>
    <td valign="top">
      <h4>
        <code>Path3D</code> Follow Path = <code>null</code>
      </h4>
      <p>
        Determines which <code>Path3D</code> the PhantomCamera3D should be bound to. The camera will follow the position of the <code>Follow Target</code> while sticking to the closest point on the path. 
      </p>
    </td>
  </tr>
</table>

<h3>Methods</h3>
<table>
    <tr>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/dea63fd6136e716f5840fde05fe5db4bcd1aae2b/.github/assets/PhantomCamera2D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera2D</b>
    </td>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/e0452e8c681ea51f9e678c903ad162a12037aa14/.github/assets/PhantomCamera3D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera3D</b>
    </td>
    </tr>
    <tr>
        <td width="1200" colspan="2">
          <h4><code>int</code> get_follow_mode ()</code></h4>
          <blockquote><b>Example:</b> pcam.get_follow_mode()</blockquote>
            <p>Gets the current follow mode as an enum int based on <code>Constants.FOLLOW_MODE</code> enum.</p>
            <p>Note: Setting Follow Mode purposely not added. A separate <code>PhantomCamera</code> should be used instead.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_path (<code>Path2D</code> path)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_path(path)</blockquote>
            <p>Assigns a new <code>Path2D</code> to the Follow Path property.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_follow_path (<code>Path3D</code> path)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_path(path)</blockquote>
            <p>Assigns a new <code>Path3D</code> to the Follow Path property.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>Path2D</code> get_follow_path ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_path()</blockquote>
            <p>Gets the current <code>Path2D</code> from the Follow Path property.</p>
        </td>
        <td width="1200">
            <h4><code>Path3D</code> get_follow_path ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_path()</blockquote>
            <p>Gets the current <code>Path3D</code> from the Follow Path property.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_has_damping (<code>bool</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_has_damping(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_follow_has_damping (<code>bool</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_has_damping(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>bool</code> get_follow_has_damping ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_has_damping()</blockquote>
            <p>Assigns new Damping value.</p>
        </td>
        <td width="1200">
            <h4><code>bool</code> get_follow_has_damping ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_has_damping()</blockquote>
            <p>Assigns new Damping value.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_damping_value (<code>float</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_damping_value(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_follow_damping_value (<code>float</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_damping_value(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>float</code> get_follow_damping_value ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_damping_value()</blockquote>
            <p>Gets the currents Follow Damping property.</p>
        </td>
        <td width="1200">
            <h4><code>float</code> get_follow_damping_value ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_damping_value()</blockquote>
            <p>Gets the currents Follow Damping property.</p>
        </td>
    </tr>
</table>

<hr/>

<img src="https://raw.githubusercontent.com/ramokz/phantom-camera/444f220190ae3b86c5f57d1a2b5706a4dcc69b12/.github/assets/icons/Follow-Framed.svg"/>
<h2>Framed</h2>

<p>
    Enables dynamic framing of a given target using dead zones. Dead zones enable the camera to remain still until the target moves far enough away from the camera's view. This is determined by the horizontal and vertical dead zone size in their respective properties within the inspector.
</p>

<h4>Previewing the Dead Zone </h4>
<p>Open the <code>Phantom Camera</code> panel at the bottom of the editor to open the viewfinder and preview the dead zone area. <b>Note:</b> This particular approach is <u>only</u> supported in 3D scenes for now.</p>
<p>Alternatively, enable the <code>Play Viewfinder</code> property in the inspector to show the dead zone while running the game from the editor - this property, and thus dead zone visibility, will <b><i>always</i></b> be disabled in build exports.</p>

<h3>Properties</h3>
<table>
  <tr>
    <td colspan="2">
        <h4>
          <code>bool</code> Damping = <code>false</code>
        </h4>
        <p>
          Enables damping follow movement, which leads to heavier / slower camera follow movement.
        </p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <h4>
          <code>float</code> Damping Value = <code>10</code>
        </h4>
        <blockquote>Requires: <code>Damping</code> = <code>true</code> </blockquote>
        <p>
          Defines the weight of the damping movement. Lower values lead to slower / heavier follow movement.
        </p>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/dea63fd6136e716f5840fde05fe5db4bcd1aae2b/.github/assets/PhantomCamera2D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera2D</b>
    </td>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/e0452e8c681ea51f9e678c903ad162a12037aa14/.github/assets/PhantomCamera3D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera3D</b>
    </td>
  </tr>
  <tr>
    <td>
        <h4>
          <code>Node2D</code> Follow Target = <code>null</code>
        </h4>
        <p>
          Determines which <code>Node2D</code> should be followed. The camera will follow the position of the <code>Follow Target</code> based on the <code>Follow Mode</code> and its parameters.
        </p>
    </td>
    <td>
      <h4>
        <code>Node3D</code> Follow Target = <code>null</code>
      </h4>
      <p>
        Determines which <code>Node3D</code> should be followed. The camera will follow the position of the <code>Follow Target</code> based on the <code>Follow Mode</code> and its parameters. 
      </p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>
        <code>Vector2</code> Target Offset = <code>Vector2(0,0)</code>
      </h4>
      <blockquote>
        Requires: <code>Follow Target</code> = <code>Node2D</code>
      </blockquote>
      <p>
        Offsets the targeted centre of the Rect2's bounding box.
      </p>
    </td>
    <td valign="top">
      <h4>
        <code>Vector3</code> Target Offset = <code>Vector3(0,0,0)</code>
      </h4>
      <blockquote>
        Requires: <code>Follow Target</code> = <code>Node3D</code>
      </blockquote>
      <p>
        Offsets the targeted centre of the AABB's bounding box.
      </p>
    </td>
  </tr>
    <tr>
        <td colspan="2" valign="top">
            <h4>
                <code>float</code> Dead Zone Horizontal = <code>0</code>
            </h4>
            <p>Defines the horizontal dead zone area. While the target is within it, the camera will not move in the horizontal axis. If the targeted node tries to exit the horizontal bounds, the camera will follow the target horizontally to keep it within bounds.</p>
        </td>
    </tr>
    <tr>
        <td colspan="2" valign="top">
            <h4>
                <code>float</code> Dead Zone Vertical = <code>0</code>
            </h4>
            <p>Defines the vertical dead zone area. While the target is within it, the camera will not move in the vertical axis. If the targeted node tries to exit the vertical bounds, the camera will follow vertically to keep it within bounds.</p>
        </td>
    </tr>
    <tr>
        <td colspan="2" valign="top">
          <h4>
            <code>bool</code> Play Viewfinder = <code>false</code>
          </h4>
          <p>
            Enables the dead zones to be visible when running the game from the editor.
          </p>
            <p>
                Dead zones will <b><i>never</i></b> be visible in build exports.
            </p>
        </td>
    </tr>
</table>

<h3>Methods</h3>
<table>
    <tr>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/dea63fd6136e716f5840fde05fe5db4bcd1aae2b/.github/assets/PhantomCamera2D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera2D</b>
    </td>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/e0452e8c681ea51f9e678c903ad162a12037aa14/.github/assets/PhantomCamera3D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera3D</b>
    </td>
    </tr>
    <tr>
        <td width="1200" colspan="2">
          <h4><code>int</code> get_follow_mode ()</code></h4>
          <blockquote><b>Example:</b> pcam.get_follow_mode()</blockquote>
            <p>Gets the current follow mode as an enum int based on <code>Constants.FOLLOW_MODE</code> enum.</p>
            <p>Note: Setting Follow Mode purposely not added. A separate <code>PhantomCamera</code> should be used instead.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_target_node (<code>Node2D</code> target)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_target_node(target)</blockquote>
            <p>Assigns a new <code>Node2D</code> as the Follow Target.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_follow_target_node (<code>Node3D</code> target)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_target_node(target)</blockquote>
            <p>Assigns a new <code>Node3D</code> as the Follow Target.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>Node2D</code> get_follow_target_node ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_target_node()</blockquote>
            <p>Gets the current <code>Node2D</code> target.</p>
        </td>
        <td width="1200">
            <h4><code>Node3D</code> get_follow_target_node ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_target_node()</blockquote>
            <p>Gets the current <code>Node3D</code> target.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_target_offset (<code>Vector2</code> offset)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_target_offset(offset)</blockquote>
            <p>Assigns a new <code>Vector2</code> for the Follow Target Offset property.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_follow_target_offset (<code>Vector3</code> offset)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_target_offset(offset)</blockquote>
            <p>Assigns a new <code>Vector3</code> for the Follow Target Offset property.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>Vector2</code> get_follow_target_offset ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_target_offset()</blockquote>
            <p>Gets the current <code>Vector2</code> for the Follow Target Offset property.</p>
        </td>
        <td width="1200">
            <h4><code>Vector3</code> get_follow_target_offset ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_target_offset()</blockquote>
            <p>Gets the current <code>Vector3</code> for the Follow Target Offset property.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_has_damping (<code>bool</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_has_damping(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_follow_has_damping (<code>bool</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_has_damping(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>bool</code> get_follow_has_damping ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_has_damping()</blockquote>
            <p>Assigns new Damping value.</p>
        </td>
        <td width="1200">
            <h4><code>bool</code> get_follow_has_damping ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_has_damping()</blockquote>
            <p>Assigns new Damping value.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_damping_value (<code>float</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_damping_value(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_follow_damping_value (<code>float</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_damping_value(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
    </tr>
     <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <p>Equivalent of this in 2D is defined in the <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Zoom-(2D)#--------void-set_zoom-vector2-zoom------">set_zoom</a></p>
        </td>
        <td width="1200">
            <h4><code>void</code> set_follow_distance (<code>float</code> distance)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_distance(distance)</blockquote>
            <p>Assigns a new Follow Distance value.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <p>Equivalent of this in 2D is defined in the <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Zoom-(2D)#------------vector2-get_zoom-----------">get_zoom</a></p>
        </td>
        <td width="1200">
            <h4><code>float</code> get_follow_distance ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_distance()</blockquote>
            <p>Gets Follow Distance value.</p>
        </td>
    </tr>
</table>

<hr>

<img src="https://raw.githubusercontent.com/ramokz/phantom-camera/main/.github/assets/icons/Follow-Third-Person.svg"/>
<h2>Third Person</h2>
<p>
As the name implies, this mode is meant to be used for third person camera experiences.
It works by applying a <code>SpringArm3D</code> where the properties, such as <code>Collison Mask</code>, <code>Spring Length</code> and <code>Margin</code>, can be controlled from the <code>PhantomCamera3D</code>.
<br>
To adjust the orbit rotation around the target, the <code>PhantomCamera3D</code> uses the setter function <code>set_third_person_rotation()</code> (radians) or <code>set_third_person_rotation_degrees()</code> (degrees).
</p>

### Example Setup

``` GDScript

var mouse_sensitivity: float = 0.05

var min_yaw: float = -89.9
var max_yaw: float = 50

var min_pitch: float = 0
var max_pitch: float = 360

func _unhandled_input(event) -> void:
  # Trigger whenever the mouse moves
  if event is InputEventMouseMotion:
    var pcam_rotation_degrees: Vector3

    # Assigns the current 3D rotation of the SpringArm3D node - so it starts off where it is in the editor 
    pcam_rotation_degrees = pcam.get_third_person_rotation_degrees()

    # Change the X rotation
    pcam_rotation_degrees.x -= event.relative.y * mouse_sensitivity
		
    # Clamp the rotation in the X axis so it go over or under the target
    pcam_rotation_degrees.x = clampf(pcam_rotation_degrees.x, min_yaw, max_yaw)

    # Change the Y rotation value
    pcam_rotation_degrees.y -= event.relative.x * mouse_sensitivity
		
    # Sets the rotation to fully loop around its target, but witout going below or exceeding 0 and 360 degrees respectively
    pcam_rotation_degrees.y = wrapf(pcam_rotation_degrees.y, min_pitch, max_pitch)
		
    # Change the SpringArm3D node's rotation and rotate around its target
    pcam.set_third_person_rotation_degrees(pcam_rotation_degrees)
```

A working example of the above can be found in <code>3DFollowThirdPersonExampleScene.tscn</code> inside <code>addon/phantom_camera/examples</code>.

<h3>Properties</h3>
<table>
  <tr>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/e0452e8c681ea51f9e678c903ad162a12037aa14/.github/assets/PhantomCamera3D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera3D</b>
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <h4>
          <code>bool</code> Damping = <code>false</code>
        </h4>
        <p>
          Enables damping follow movement, which leads to heavier / slower camera follow movement.
        </p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
        <h4>
          <code>float</code> Damping Value = <code>10</code>
        </h4>
        <blockquote>Requires: <code>Damping</code> = <code>true</code> </blockquote>
        <p>
          Defines the weight of the damping movement. Lower values lead to slower / heavier follow movement.
        </p>
    </td>
  </tr>
  <tr>
    <td>
      <h4>
        <code>Node3D</code> Follow Target = <code>null</code>
      </h4>
      <p>
        Determines which <code>Node3D</code> should be followed. The camera will follow the position of the <code>Follow Target</code> based on the <code>Follow Mode</code> and its parameters. 
      </p>
    </td>
  </tr>
    <tr>
        <td valign="top">
        <h4>
            <code>Vector3</code> Target Offset = <code>Vector3(0,0,0)</code>
        </h4>
        <blockquote>
            Requires: <code>Follow Target</code> = <code>Node3D</code>
        </blockquote>
        <p>
            Offsets the targeted centre of the AABB's bounding box.
        </p>
        </td>
    </tr>
    <tr>
        <td valign="top">
        <h4>
            <code>float</code> Spring Length = <code>1.0</code>
        </h4>
        <p>
            Defines the <code>SpringArm3D</code> node's length.  
        </p>
        </td>
    </tr>
    <tr>
        <td valign="top">
        <h4>
            <code>int</code> Collision Mask = <code>1</code>
        </h4>
        <p>
            Defines the <code>SpringArm3D</code> node's Collision Mask. 
        </p>
        </td>
    </tr>
    <tr>
        <td valign="top">
        <h4>
            <code>Shape3D</code> Shape = <code>null</code>
        </h4>
        <p>
            Defines the <code>SpringArm3D</code> node's Shape3D.
        </p>
        </td>
    </tr>
    <tr>
        <td valign="top">
        <h4>
            <code>float</code> Margin = <code>0.01</code>
        </h4>
        <p>
            Defines the <code>SpringArm3D</code> node's Margin. 
        </p>
        </td>
    </tr>
</table>

<h3>Methods</h3>
<table>
    <tr>
    <td align="center" valign="top" width="1200">
      <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/e0452e8c681ea51f9e678c903ad162a12037aa14/.github/assets/PhantomCamera3D.svg" width="32" height="32"/>
      <br/>
      <b>PhantomCamera3D</b>
    </td>
    </tr>
    <tr>
        <td width="1200" colspan="2">
          <h4><code>int</code> get_follow_mode ()</code></h4>
          <blockquote><b>Example:</b> pcam.get_follow_mode()</blockquote>
            <p>Gets the current follow mode as an enum int based on <code>Constants.FOLLOW_MODE</code> enum.</p>
            <p>Note: Setting Follow Mode purposely not added. A separate <code>PhantomCamera</code> should be used instead.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_target_node (<code>Node3D</code> target)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_target_node(target)</blockquote>
            <p>Assigns a new <code>Node3D</code> as the Follow Target.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>Node3D</code> get_follow_target_node ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_target_node()</blockquote>
            <p>Gets the current <code>Node3D</code> target.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_target_offset (<code>Vector3</code> offset)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_target_offset(offset)</blockquote>
            <p>Assigns a new <code>Vector3</code> for the Follow Target Offset property.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>Vector3</code> get_follow_target_offset ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_target_offset()</blockquote>
            <p>Gets the current <code>Vector3</code> for the Follow Target Offset property.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_has_damping (<code>bool</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_has_damping(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>bool</code> get_follow_has_damping ()</h4>
            <blockquote><b>Example:</b> pcam.get_follow_has_damping()</blockquote>
            <p>Assigns new Damping value.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_follow_damping_value (<code>float</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_follow_damping_value(value)</blockquote>
            <p>Enables or disables Follow Damping.</p>
        </td>
    </tr>
     <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_third_person_rotation (<code>Vector3</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_third_person_rotation(value)</blockquote>
            <p>Assigns new rotation (in radians) value to SpringArm for Third Person Follow mode.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>Vector3</code> get_third_person_rotation ()</h4>
            <blockquote><b>Example:</b> pcam.get_third_person_rotation()</blockquote>
            <p>Gets the rotation value (in radians) from the SpringArm for Third Person Follow mode.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_third_person_rotation_degrees (<code>Vector3</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_third_person_rotation_degrees(value)</blockquote>
            <p>Assigns new rotation (in degrees) value to SpringArm for Third Person Follow mode.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>Vector3</code> get_third_person_rotation_degrees ()</h4>
            <blockquote><b>Example:</b> pcam.get_third_person_rotation_degrees()</blockquote>
            <p>Gets the rotation value (in degrees) from the SpringArm for Third Person Follow mode.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_spring_arm_spring_length (<code>float</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_spring_arm_spring_length(value)</blockquote>
            <p>Assigns a new Third Person SpringArm3D Length value.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>float</code> get_spring_arm_spring_length ()</h4>
            <blockquote><b>Example:</b> pcam.get_spring_arm_spring_length()</blockquote>
            <p>Gets Third Person SpringArm3D Length value.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_spring_arm_collision_mask (<code>int</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_spring_arm_collision_mask(value)</blockquote>
            <p>Assigns a new Third Person SpringArm3D Collision Mask value.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>int</code> get_spring_arm_collision_mask ()</h4>
            <blockquote><b>Example:</b> pcam.get_spring_arm_collision_mask()</blockquote>
            <p>Gets Third Person SpringArm3D Collision Mask value.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_spring_arm_shape (<code>Shape3D</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_spring_arm_shape(value)</blockquote>
            <p>Assigns a new Third Person SpringArm3D Shape value.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>Shape3D</code> get_spring_arm_shape ()</h4>
            <blockquote><b>Example:</b> pcam.get_spring_arm_shape()</blockquote>
            <p>Gets Third Person SpringArm3D Shape value.</p>
        </td>
    </tr>
    <tr><td colspan="2">&nbsp;</td></tr>
    <tr>
        <td width="1200">
            <h4><code>void</code> set_spring_arm_margin (<code>Margin</code> value)</h4>
            <blockquote><b>Example:</b> pcam.set_spring_arm_margin(value)</blockquote>
            <p>Assigns a new Third Person SpringArm3D Margin value.</p>
        </td>
    </tr>
    <tr>
        <td width="1200">
            <h4><code>Shape3D</code> get_spring_arm_margin ()</h4>
            <blockquote><b>Example:</b> pcam.get_spring_arm_margin()</blockquote>
            <p>Gets Third Person SpringArm3D Margin value.</p>
        </td>
    </tr>
</table>