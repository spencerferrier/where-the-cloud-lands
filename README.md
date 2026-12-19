# Where the Cloud Lands

This piece follows one data center from its fence line out to the whole planet, using a framework I built to read these projects. It draws on published research in urban studies and geography, but the framework itself has not been peer reviewed. The facts are sourced. The interpretation is mine.

Each story follows one data center. You scroll through six scale models on one table, from the site itself (1:2,000) to the whole Earth (1:40,000,000). Power and water flow in, heat and costs flow out, and money lands in some places and not others. The sites are grouped by type on the opening page. The first story is the QTS campus in Van Wert, Ohio.

Online at https://spencerferrier.github.io/where-the-cloud-lands/ (all sites) and https://spencerferrier.github.io/where-the-cloud-lands/van-wert/ (Van Wert).

A version with the full academic vocabulary lives in the separate repository **sociospatial-throughput-framework**.

## What is here

- `site/` is the finished website. `site/index.html` lists the sites by type, `site/van-wert/` is the Van Wert story, and `site/assets/` holds the code, styles and fonts every story shares. It is published by the workflow in `.github/workflows/pages.yml` whenever `site/` changes on `main`.
- `export/facebook/` holds the seven Van Wert still images at 1080 x 1350, ready to post.
- `src/text/public.json` holds the wording every story shares, and `src/cases/van-wert/text/public.json` the Van Wert wording.
- `src/cases/van-wert/case.json` holds every Van Wert fact, each with its source, its date and how well it is known.
- `src/scenes/` builds the models in three.js, from code only.
- The code is shared with the academic version and copied from it. See `CLAUDE.md`.

## How to read the models

How solid a thing looks shows how well it is known. Facts on the record (a deed, filing or permit) are solid. What the company says is an outline with a see-through fill. What is planned but not built is a pale ghost. Anything not disclosed is a dashed outline marked "not disclosed". Tap any underlined number for its source and date.

## Build

1. Run `npm ci`.
2. Serve the repository root with any static server and open `/src/index.html`.
3. Run `npm run render -- N` to render still N into `renders/frame-N.png`.
4. Run `npm run build` to remake `site/`, and `npm run export` to remake the images in `export/facebook/`.

## License

The code and text in this repository are released under the MIT License (see `LICENSE`), copyright 2026 Spencer Ferrier. Geography drawn from other sources keeps its own terms. Census TIGER/Line and USGS 3DEP data are public domain, Natural Earth is public domain, and the lake outlines from OpenStreetMap (via geo-maps) are under the Open Database License (ODbL), © OpenStreetMap contributors. Cited articles and filings belong to their publishers.

## Credit

Created by Spencer Ferrier.
