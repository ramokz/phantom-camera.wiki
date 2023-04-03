<img src="https://raw.githubusercontent.com/ramokz/phantom-camera/main/.github/assets/icons/Update-Mode.svg" height="256">

<h1>Inactive Update Mode</h1>

### Properties

<table>
  <tr>
    <td width="1200" colspan="4">
        <h4>
          <code>enum</code> InactiveUpdateMode = <code>Always</code>
        </h4>
        <p>
          Determines how often an inactive <codePhantomCamera</code> should update its positional and rotational values.
          <br>
          This is meant to reduce the amount of calculations inactive ones are doing to improve performance.
        </p>
        <p>
          <b>Note:</b> Changing this property is only useful if the <code>PhantomCamera</code> node has either a <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Follow-(2D-&-3D)" target="_blank">Follow</a> or <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Look-At-(3D)" target="_blank">Look At</a>target applied.
        </p>
      </td>
    </tr>
    <tr>
      <td width="140"align="center" valign="center">
          <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Inactive-Update-Mode#always">
            <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/main/.github/assets/icons/Update-Mode-Always.svg"/>
          </a>
      </td>
      <td>
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Inactive-Update-Mode#always">Always</a>
      </td>
    </tr>
    <tr>
      <td width="140"align="center" valign="center">
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Inactive-Update-Mode#never">
          <img src="https://raw.githubusercontent.com/ramokz/phantom-camera/main/.github/assets/icons/Update-Mode-Never.svg"/>
        </a>
      </td>
      <td>
        <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Inactive-Update-Mode#never">Never</a>
      </td>
    </tr>
</table>

<hr>

<img src="https://raw.githubusercontent.com/ramokz/phantom-camera/main/.github/assets/icons/Update-Mode-Always.svg"/>
<h2>Always</h2>
Updates an inactive <code>PhantomCamera's</code> <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Follow-(2D-&-3D)" target="_blank">Follow</a> and <a href="https://github.com/ramokz/phantom-camera/wiki/Properties:-Look-At-(3D)" target="_blank">Look At</a> value every frame.
<br>
Allows inactive <code>PhantomCameras</code> to always have their latest positional and rotational property values before becoming active.

This will provide the most accuracy, but also comes with the highest performance cost.

<hr>

<img src="https://raw.githubusercontent.com/ramokz/phantom-camera/main/.github/assets/icons/Update-Mode-Never.svg"/>
<h2>Never</h2>
Prevents a <code>PhantomCamera</code> from doing any calculations until it becomes active.
<br>
Useful if a target will be standing still / not moving at all times to avoid doing unnecessary calculations.