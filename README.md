# google-maps

Responsive map layout experiment. [Entry page](index.htm) · [CSS](main.css) · [JS](index.js).

## Dependency initialization order

`index.js` first accesses `$`, then calls the `noisy()` plugin before setting up the Google Maps initializer. `index.htm` only links the local CSS and script; it does not import jQuery, Noisy or the Maps JavaScript API. For a real integration, load the dependencies in order or remove the optional decoration dependency so it cannot abort map setup. Use a legitimately configured Maps API loader; never add unrestricted credentials to the repository. The current files are a layout/source example rather than a working offline map.
