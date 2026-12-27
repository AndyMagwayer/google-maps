# google-maps

Source: [entry page](index.htm).

## Validate document structure before integration

[index.htm](index.htm) puts the `.container` markup inside `<head>` and closes `</body>` without an explicit opening body tag. Browsers may repair this into a different DOM than the source suggests. A future integration should move the visible elements into an explicit body; inspect the rendered DOM and validate the document before debugging the map layout.
