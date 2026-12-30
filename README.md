# google-maps

Source: [entry page](index.htm).

## Keep decorative texture optional in a map embed

[index.js](index.js) applies the `noisy` plugin to the entire body using a 200-pixel grain size, 0.28 opacity and 0.2 intensity. A map-only embedding may not want this page-wide effect: retain the host text contrast and confine any decoration to an explicitly chosen wrapper. Compare a configured map with the texture omitted, without changing the map's coordinates or marker data.
