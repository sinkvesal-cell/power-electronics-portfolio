# Power Electronics Portfolio

A public portfolio site for documenting self-taught power electronics design work. The site is intentionally honest about what is and is not verified; add your real project evidence as it is ready to share.

The first sample is a set of PCB-editor screenshots for a self-contained test-load board in `assets/test-load/`. The board's power rating is not confirmed by these layout views; verify it from the schematic, component specifications, and test data before describing it as 15 W or 30 W.

## View the site

Once GitHub Pages finishes its first deployment, the site will be available at:

<https://sinkvesal-cell.github.io/power-electronics-portfolio/>

## Add a project

1. Create a folder such as `projects/buck-converter/`.
2. Add only files you own and are comfortable publishing publicly. Remove client-confidential details, private data, and anything you do not have permission to share.
3. Include a short project write-up: purpose and requirements, design assumptions, topology and calculations, schematic/PCB images, and test setup/results. Clearly label simulations, prototypes, and measured results.
4. Update the project card in `index.html` to link to the new write-up or files.

A few clear screenshots and a concise explanation are a good start; you do not need to upload every native CAD or manufacturing file. GitHub Pages hosting for this public repository is free. A custom domain is optional and can be added later.

## Publishing

The GitHub Actions workflow in `.github/workflows/pages.yml` publishes the site whenever changes are pushed to `main`. No build tools or packages are required.
