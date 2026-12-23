# Hassan Shoayb Portfolio

A responsive, single-page portfolio for Hassan Shoayb, an AI researcher and engineer. The site presents projects, skills, education, work experience, publications, and contact information.

**Live site:** https://hassan-shoayb.github.io/

## Overview

The portfolio is a static website built with HTML, CSS, and vanilla JavaScript. It has no package-manager or build-step requirements and can be hosted by any static web server.

The page includes:

- A responsive desktop and mobile navigation
- An animated research-theme canvas
- Project and research cards with expandable detail sheets
- Research videos with WebM/MP4 fallbacks and lazy playback
- Scroll-triggered reveals, counters, and section progress
- Education, experience, publication, and recognition sections
- Downloadable CV
- Email, GitHub, and LinkedIn contact links
- Reduced-motion support and accessible keyboard controls

## Project Structure

```text
.
├── index.html                 # Complete page, styles, and JavaScript
├── assets/
│   ├── Hassan_Shaibu_CV.pdf   # Downloadable resume
│   ├── about.png              # About-section image
│   ├── hero.png               # Additional hero artwork
│   ├── landing.png            # Additional landing artwork
│   ├── hassan-shaibu-portrait.webp
│   └── research/              # Posters, GIFs, and WebM/MP4 videos
└── README.md
```

The site deliberately keeps its CSS and JavaScript inline in `index.html`, so there are no external local scripts or stylesheets to manage.

## Run Locally

Because this is a static site, open `index.html` directly in a browser. For the closest experience to a deployed site, serve the directory with a local HTTP server:

```bash
cd /path/to/Hassan-Shoayb.github.io
python3 -m http.server 8000
```

Then visit http://localhost:8000/.

## Deploy to GitHub Pages

This repository is configured for a user GitHub Pages site. Push changes to the `main` branch:

```bash
git add README.md index.html assets
git commit -m "Update portfolio"
git push origin main
```

GitHub Pages serves the repository root, so `index.html` is the entry point. Repository settings should use the `main` branch and `/ (root)` directory as the Pages source.

## Editing Content

Most content is in `index.html`:

- Page metadata and social-preview text are in the `<head>`.
- Navigation and page sections are near the start of `<body>`.
- Project and research details are in the corresponding sections and `<template>` elements.
- Page styling is in the main `<style>` block.
- Interaction logic is in the inline `<script>` blocks near the end of the file.

When updating personal details, search for the existing email, GitHub, LinkedIn, education, and experience text in `index.html`.

## Assets

Keep asset paths relative to `index.html`:

- Portrait: `assets/hassan-shaibu-portrait.webp`
- CV: `assets/Hassan_Shaibu_CV.pdf`
- Research posters: `assets/research/<name>.jpg`
- Research videos: `assets/research/<name>.webm` and `.mp4`
- Research GIF previews: `assets/research/<name>.gif`

The research video elements use WebM first and MP4 as a fallback. Preserve both formats when replacing a project animation.

## Browser and Accessibility Notes

- The layout is responsive for desktop, tablet, and mobile screens.
- Navigation, project sheets, and media dialogs support keyboard interaction.
- `prefers-reduced-motion` disables nonessential animations and autoplay.
- The contact form opens the user's email application with a prefilled message; it does not send data to a server.
- Google Fonts are loaded from the network. The page has system-font fallbacks if they cannot be reached.

## License

No license has been specified for this portfolio repository. Add a license file if you intend to permit reuse of the source or assets.
