# yi-chen77.github.io

Source of Yi Chen's homepage, served by GitHub Pages at https://yi-chen77.github.io.

`index.html` is self-contained (styles and the one-line hero animation are inline).
It is generated from the working files in `~/homepage/strip` on CHPC:

    node build.js home.src.html line.js homepage-draft.html && node site.js

then copied here from `~/homepage/site/`.
