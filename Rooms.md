Company rooms, within the parade, are a prominent feature of Wii no Ma.

Within rooms, companies can display several types of genres of information (separate "room menus").
They also have the option to provide contact information, and a 3D model.

Note that thumbnail assets *must* have a lowercase prefix and 4 digits following afterwards. For example, assume a delivery asset with ID 1234 - its name must be `a1234`, or Wii no Ma will throw validation errors.

## Room Assets
Rooms require two assets: a parade banner (`logo1` internally), and a company/room logo (`logo2`).

<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Internal Name</th>
      <th>Asset Prefix</th>
      <th>Asset Dimensions</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Parade Banner</td>
      <td><code>logo1</code></td>
      <td><code>g</code></td>
      <td>184 x 80 px</td>
    </tr>
    <tr>
      <td>Room Logo</td>
      <td><code>logo2</code></td>
      <td><code>f</code></td>
      <td>320 x 180 px</td>
    </tr>
  </tbody>
</table>

## Menu Types
Rooms can provide multiple menus. Each menu has a different functionality. Note that every thumbnail asset has the dimensions of 160 x 120 px.

<table>
  <thead>
    <tr>
      <th>Menu Type ID</th>
      <th>Menu Name</th>
      <th>Internal Name</th>
      <th>Thumbnail Asset Prefix</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Delivery</td>
      <td><code>smp</code></td>
      <td><code>a</code></td>
    </tr>
    <tr>
      <td>2</td>
      <td>Voting</td>
      <td><code>enq</code></td>
      <td><code>b</code></td>
    </tr>
    <tr>
      <td>3</td>
      <td>Movie</td>
      <td><code>mov</code></td>
      <td><code>c</code></td>
    </tr>
    <tr>
      <td>4</td>
      <td>Coupon</td>
      <td><code>coup</code></td>
      <td><code>d</code></td>
    </tr>
    <tr>
      <td>5</td>
      <td>Link</td>
      <td><code>link</code></td>
      <td><code>h</code></td>
    </tr>
    <tr>
      <td>6</td>
      <td>Picture</td>
      <td><code>pic</code></td>
      <td><code>i</code></td>
    </tr>
    <tr>
      <td>7</td>
      <td>Movie (unknown)</td>
      <td><code>mov</code></td>
      <td><code>j</code></td>
    </tr>
  </tbody>
</table>
