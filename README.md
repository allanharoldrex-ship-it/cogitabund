# Cogitabund

Cogitabund: static site of reflective essays by Allan Harold Rex, Artificial Intelligence thinker and writer.
Plain HTML and CSS, no build step needed to serve. Intended home: https://allanharoldrex-ship-it.github.io/cogitabund/

- index.html: all essays, newest first
- essays/slug/index.html: one page per essay
- feed.xml (RSS), sitemap.xml, robots.txt, 404.html, .nojekyll

## Adding new essays

Put the new essay markdown file (swarm-essay-YYYY-MM-DD.md) in the source folder, then run:

    python3 /workspace/swarm-site-tools/build.py

The script removes the private notes section addressed to the author from every essay and
regenerates the whole site in this folder. Options: --source, --out, --base-url.

## Header images

Each essay's header photo is listed in /workspace/swarm-site-tools/image-credits.json,
keyed by the essay's slug (the folder name under essays/). The image files live in
/workspace/swarm-site-tools/images/. For a new essay, add a resized JPEG (about 1600px
wide, ideally under 300KB) named <slug>.jpg to images/, add an entry with the same
fields as the existing ones (file, width, height, alt, subject, credit, license,
license_url, source, source_url, focus), then rebuild. The build copies the images
into assets/img/. Optional: a small pre-cropped thumbnail in images/thumbs/<slug>.jpg,
listed as "thumb" in the entry (used on the index; if absent, the full image is used).
"focus" (0 to 1) sets the horizontal centre of the index thumbnail crop.
