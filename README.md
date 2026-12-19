# Where the Cloud Lands

This piece follows one data center from its fence line out to the whole planet, using a framework I built to read these projects. It draws on published research in urban studies and geography, but the framework itself has not been peer reviewed. The facts are sourced. The interpretation is mine.

The data center is the QTS campus in Van Wert, Ohio. You scroll through six scale models on one table, from the site itself (1:2,000) to the whole Earth (1:40,000,000). Power and water flow in, heat and costs flow out, and money lands in some places and not others.

A version with the full academic vocabulary lives in the separate repository **sociospatial-throughput-framework**.

## What is here

- `site/index.html` is the finished page, one self-contained file. It is online at https://spencerferrier.github.io/where-the-cloud-lands/, published by the workflow in `.github/workflows/pages.yml` whenever `site/` changes.
- `export/facebook/` holds the seven still images at 1080 x 1350, ready to post.
- `src/text/public.json` holds every word on screen.
- `src/data/van-wert.json` holds every fact, each with its source, its date and how well it is known.
- `src/scenes/` builds the six models in three.js, from code only.

## How to read the models

How solid a thing looks shows how well it is known. Facts on the record (a deed, filing or permit) are solid. What the company says is an outline with a see-through fill. What is planned but not built is a pale ghost. Anything not disclosed is a dashed outline marked "not disclosed". Tap any underlined number for its source and date.

## Build

1. Run `npm install`.
2. Serve the repository root with any static server and open `/src/index.html`.
3. Run `npm run render -- N` to render still N into `renders/frame-N.png`.
4. Run `npm run build`, then `npm run export`, to remake `site/index.html` and the images in `export/facebook/`.

## License

The code and text in this repository are released under the MIT License (see `LICENSE`), copyright 2026 Spencer Ferrier. Geography drawn from other sources keeps its own terms. Census TIGER/Line and USGS 3DEP data are public domain, Natural Earth is public domain, and the lake outlines from OpenStreetMap (via geo-maps) are under the Open Database License (ODbL), © OpenStreetMap contributors. Cited articles and filings belong to their publishers.

## Credit

Created by Spencer Ferrier.
