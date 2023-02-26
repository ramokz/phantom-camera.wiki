<img src="https://github.com/ramokz/phantom-camera/blob/1beeeddb5d05aa78b8fefc9e9da9d5d544e438c0/.github/assets/Icon-Priority.svg" height="256">

<h1>Priority</h1>
<p>
  The most important property of the plugin.
</p>
<p>
It defines which <code>PhantomCamera</code> (<code>pcam</code>), a scene's <code>Camera2D</code>/<code>Camera3D</code> should be corresponding with and be attached to. This is decided by the <code>pcam</code> with the highest <code>Priority</code>.
</p>
<p>
  Changing <code>Priority</code> will send an event to the scene's <code>pcam_host</code>, which will then determine whether if the <code>Priority</code> value is greater than <i><u>or</u></i> equal to the currently highest <code>pcam</code>'s in the scene and reattach the <code>Camera2D</code>/<code>Camera3D</code> accordingly.
</p>

### Properties
<table>
  <tr>
    <td width="1200">
      <h4>
        <code>int</code> Priority = <code>0</code>
      </h4>
      <p>
        Determines which <code>pcam</code> is currently used. The one with the highest priority will be what decides what pcam the scene's <code>Camera2D</code>/<code>Camera3D</code> is attached to.
      </p>
    </td>
  </tr>
</table>


### Methods
<table>
  <tr>
    <td width="1200">
      <h4>
        <code>void</code> set_priority (int priority)</code>
      </h4>
      <blockquote><b>Example:</b> pcam.set_priority(value)</blockquote>
      <p>
        Sets the priority of a given <code>pcam</code> - use this to switch between <code>pcams</code> with code.
      </p>
      <p>
        <b>Note:</b> While it's possible to set the priority property of a <code>pcam</code> directly, it's shorter to use the setter method, as it does the same thing.
      </p>
    </td>
  </tr>
</table>