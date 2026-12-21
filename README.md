# google-maps

Browser prototype. Source: [main.css](main.css), [index.js](index.js).

## A missing marker can be separate from a missing map

[index.js](index.js) loads the marker icon through an `http://` URL. An HTTPS host may upgrade or refuse that request while the map itself still loads. Check the icon request independently and prefer a secure or local asset when reusing the demo.
