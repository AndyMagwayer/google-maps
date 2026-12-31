# google-maps

Source: [entry page](index.htm).

## Decouple the map readiness signal from the page load listener

[`index.js`](index.js) registers the initializer on a window `load` event inside a jQuery ready callback. A future asynchronously mounted map can arrive after that window event, so loading the bundle on demand is not equivalent to invoking initialization. In a configured fixture, initialize after both the Maps API and target element are ready, use an explicit one-time initialization guard, and verify late mounts don't produce a blank map or duplicate marker.
