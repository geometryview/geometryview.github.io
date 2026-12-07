# geometryview.github.io

GeometryView's hosted viewer, at **https://geometryview.github.io/**: view STEP and STL files in
your browser, with nothing to install. The files never leave your computer.

This repository only deploys it. The viewer, its source and its releases are at
[atharvaaalok/geometryview](https://github.com/atharvaaalok/geometryview). Every hour,
`.github/workflows/deploy.yml` looks for a newer release there and deploys the
`geometryview-web.zip` it carries, unchanged.
