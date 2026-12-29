# google-maps

Source: [entry page](index.htm).


## Treat marker title and popup text as separate data

In [index.js](index.js), the marker title is the generic `image title` while its InfoWindow uses a different placeholder text. A future place catalog should populate both from its display label and description, not leave the marker title generic. Check title and popup independently in a configured test map; the existing example contains only placeholder data.
