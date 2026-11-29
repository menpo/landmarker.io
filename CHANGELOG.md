# Changelog

For releases before 3.0.0 see the [GitHub releases](https://github.com/menpo/landmarker.io/releases).

## 3.0.0 (unreleased)

landmarker.io builds again and is hosted on GitHub Pages (the landmarker.io domain is gone), and it talks to the
auto-fit of [landmarkerio-server](https://github.com/menpo/landmarkerio-server) 0.6.

**Breaking.**
- The **Dropbox backend is removed**. It needed a Dropbox app whose redirect address was the old domain, and the
  intro screen no longer offered it. A Dropbox setting stored by an older version starts over at the intro screen.
- The AppCache plugin is dropped (browsers removed the API).

**Build and hosting.**
- Built with Vite on current Node and tested with Vitest, instead of webpack 1, Babel 5 and node-sass 4 which no
  longer install. The bundle is about 280 kB smaller.
- CI builds and tests every pull request and deploys `master` to GitHub Pages.
- An https page may talk to a server on localhost (browsers allow it), which is what a site on `github.io` needs.
- The icon font and Roboto are bundled, so the page loads nothing from a third party and works offline (the
  protocol-relative octicons link had broken and the icons showed as empty boxes).

**New: auto-fit.** A *Fit* panel talks to the server's models: refine the landmarks you have placed with the model
that learns from your annotations, learn from this (saved) image, switch learning on save, fit with any number of
models and compare them, start from the previous frame, start from a drawn box, and count the images left out of
learning because of a landmark outside the image.

**New: landmarks.**
- Landmarks can be placed **outside the image** and marked as **occluded**.
- *Space evenly* (button, `s`) moves the points of the curves that the template's connectivity makes (a centripetal
  Catmull-Rom spline through each, as `menpo.shape.CatmullRom`) to equal steps between the template's anchors. It
  acts on the curves with a selected landmark, or on all of them, and undoes as one step; *Auto-space* does it when a
  dragged landmark is let go.
- *Snap to line* (button, `f`) closes the loops (eyes, mouth) into straight lines.
- Chains and loops are drawn as the spline through the landmarks; other connections stay lines.
- The `ibug68` template numbers its groups like 300-W (jaw 0-16, brows 17-26, nose 27-35, eyes 36-47, mouth 48-67).

**Fixed.** The viewport counts mouse positions from its own corner, not the page's.
