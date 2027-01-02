# google-maps

## Check readability of the map heading before map initialization

[main.css](main.css) sets the heading text to black on a `#474747` body background (about 2.26:1 contrast for the solid colors). The text shadow does not guarantee readability. In a future embed, first use a visibly contrasting foreground and then check the title independently of map-tile loading; a missing map should not obscure the heading.
