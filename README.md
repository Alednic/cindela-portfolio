# Cindela Portfolio

A static portfolio for GitHub Pages. It uses HTML, a separate `styles.css` file, and a small amount of JavaScript, with no build step.

## Editing the site

- Update the hero and biography in the sections marked `home` and `about` in `index.html`.
- Update contact links in the section marked `contact`.
- Add certificates in the section marked `certificates`; place the image files in `images/` and update each card’s image path and caption.
- To add a project, copy one `<article class="card">` inside `.project-grid`. Change its title, description, category, tags, images, and link.
- Categories are `web`, `game`, `data`, `mobile`, and `design`; the buttons above the project cards filter by these values.
- Change colors, typography, and layout in `styles.css`.

## Images

Put project screenshots in the `images` folder. The gallery automatically gives every image an equal-sized tile: two screenshots use two columns, and three use three columns. Image names currently used by the site include:

- Starlight: `starlight.jpeg`, `starlight2.jpeg`, `starlight3.jpeg`
- Jelajah Seoul: `jelajahseoul.png`, `jelajahseoul2.png`
- Boink’ Boink! (Unity): `gamedev.jpeg`, `gamedev2.jpeg`, `gamedev3.jpeg`
- GPdI Bethlehem: `GPdI.jpeg`, `GPdI2.jpeg`, `GPdI3.jpeg`
- Where2Go: `where2go.jpeg`, `where2go2.jpeg`, `where2go3.jpeg`
- Proto-A-Thon: `protoathon.png`
- Ocean Blue: `ocean-blue.png`

Database coursework currently uses a placeholder because it has no screenshot in the `images` folder.

Projects without a screenshot keep a letter-based placeholder until you add an image. Add your portrait as `images/profile.jpg`. The hero will show it in the photo frame and hide the initial letter automatically. If you use another filename, update the `src` on the `profile-photo` image in `index.html`.

## GitHub Pages

Keep `index.html` and the `images` folder at the repository root. GitHub Pages can publish the site directly from the `main` branch and `/ (root)` folder.
