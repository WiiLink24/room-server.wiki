Company rooms, within the parade, are a prominent feature of Wii no Ma.

Within rooms, companies can display several types of genres of information (separate "room menus").
They also have the option to provide contact information, and a 3D model.

Note that thumbnail assets *must* have a prefix and 4 digits following afterwards. For example, assume a delivery asset with ID 1234 - its name must be `a1234`.

## Room Assets
Rooms require two assets: a parade banner (`logo1` internally), and a company/room logo (`logo2`).

Parade banners must have an asset prefix of `g`. They are 184 x 80 px.

Room logos must have an asset prefix of `f`. They are 320 x 180 px.

## Menu Types
Rooms can provide multiple menus. Each menu has a different functionality.

<table>
  <thead>
    <tr>
      <th>Type ID</th>
      <th>Name</th>
      <th>Internal Name</th>
      <th>Thumbnail Asset Prefix</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Delivery</td>
      <td>`smp`</td>
      <td>`a`</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Voting</td>
      <td>`enq`</td>
      <td>`b`</td>
    </tr>
    <tr>
      <td>3</td>
      <td>Movie</td>
      <td>`mov`</td>
      <td>`c`</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Coupon</td>
      <td>`coup`</td>
      <td>`d`</td>
    </tr>
    <tr>
      <td>5</td>
      <td>Link</td>
      <td>`link`</td>
      <td>`h`</td>
    </tr>
    <tr>
      <td>6</td>
      <td>Picture</td>
      <td>`pic`</td>
      <td>`i`</td>
    </tr>
    <tr>
      <td>7</td>
      <td>Movie (unknown)</td>
      <td>`mov`</td>
      <td>`j`</td>
    </tr>
  </tbody>
</table>

Every thumbnail is 160 x 120 px.
