# Responsive map exercise

## Clarify the two map-related elements

[index.htm](index.htm) declares sibling elements `#map_container` and `#map`. [index.js](index.js) constructs the map in `#map`, while [main.css](main.css) positions `#map_container` without placing the actual map inside it. If redesigning the surrounding wrapper, inspect the actual DOM relationship before applying parent-based selectors. Styling only `#map_container` does not directly size the map element.
