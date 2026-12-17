# google-maps

Browser prototype. Source: [main.css](main.css), [index.js](index.js).

## The map and pin share one location

In [`index.js`](index.js), `myLatlng` sets both the initial map center and marker position. Change that value to move the sample location, and change `contentString` separately to update the clicked pin’s placeholder address. The resize listener re-centers on the map’s current center, not on the original marker.
