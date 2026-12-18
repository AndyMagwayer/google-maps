# google-maps

Browser prototype. Source: [main.css](main.css), [index.js](index.js).

## Map height comes from padding

The `#map` rule in [main.css](main.css) sets `height: 0` and creates the visible area with bottom percentage padding and a top offset. If the demo is embedded in a narrow panel, inspect the container’s computed dimensions before blaming the map initializer for a vertically collapsed viewport.
