# google-maps

Source: [entry page](index.htm).

## Check how the map height follows width

In [main.css](main.css), `#map` has `height: 0`, 22.25% bottom padding and 30px top padding. The percentage padding is based on the containing block's width, so the canvas becomes much shorter on a narrow embed. Compare the computed rectangle at 320px and 1200px after configuring the API; ensure there is enough room for map controls rather than troubleshooting the resize listener first.
