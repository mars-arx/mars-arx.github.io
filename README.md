# mars-arx.github.io

Public site: https://mars-arx.github.io/

A static HTML/CSS reference site for m.A.R.S., Holonic Design, Barrier Wall, and Barrier-Maze. No package installation or build step is required. GitHub Pages publishes the main branch from the repository root; .nojekyll disables Jekyll processing.

## Pages and discovery

- / — m.A.R.S. framework introduction and research overview.
- /holonic-design/ — research foundation, linked research guide, and source status.
- /barrier-wall/ — public architecture and qualification boundaries.
- /barrier-maze/ — the exact published definition.
- /sitemap/ — human-readable directory.
- /sitemap.xml — crawler sitemap; update when published pages change.
- /robots.txt — crawler access and sitemap location.
- /404.html — missing-page response; excluded from sitemap.xml.

## Source basis

Content checked December 4, 2026 against these public records:

- https://github.com/mars-arx/mars-arx/blob/main/README.md
- https://github.com/mars-arx/Barrier-Wall/blob/main/README.md
- https://github.com/mars-arx/Barrier-Wall/blob/main/PUBLICATION_AND_VALIDATION.md
- https://github.com/mars-arx/Barrier-Maze/blob/main/README.md

Summaries preserve the sources' proposed physical-system status and qualification limits. The home-page boundary study is a conceptual illustration.

## Local preview

Run `python -m http.server 8765 --bind 127.0.0.1` from this directory, then open http://127.0.0.1:8765/.

## Licenses

Apache-2.0 for site code; CC0-1.0 for prose and original graphics. See LICENSE_SELECTION.md for coverage.

## Second design pass

The home page leads with the m.A.R.S. name and full expansion. Existing implementation-standing information appears directly after the introduction. Barrier Wall has an on-page contents menu and earlier qualification information; project pages include breadcrumbs and prominent source links. Navigation targets have a minimum 44px height. The Barrier-Maze definition and the original four canonical sitemap URLs are preserved.

## Holonic Design addition

The site includes /holonic-design/, shared navigation, a home-page research entry, and a fifth sitemap URL. The original site summary is based on https://github.com/mars-arx/holonic-design/blob/c6c6b4180db1ac54995ed18ba974c7715c4288eb/README.md. Linked research materials retain their own licensing and qualification status. No source-repository license is selected by this site addition.
