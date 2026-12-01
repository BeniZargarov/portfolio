# Portfolio

My personal portfolio site: a hand-drawn, "night notebook" style page that shows my projects and explains how each one works.

**Live site:** https://benizargarov.github.io/portfolio/

![The projects section of the portfolio](docs/screenshot.jpg)

## Features

- **Notebook design:** dark ruled paper, blue ink, handwritten margin notes, tape on the cards, and a lasso that circles items on hover.
- **Project cards with deep dives:** each project has a summary and "how it works" steps, plus a "More info" section that opens into a full write-up.
- **Demo media:** a project can show a video loop or a flipbook of screenshots, which plays only while it's on screen. Missing clips fall back to a sketched "demo clip coming soon" placeholder.
- **Content from one place:** all the text (bio, skills, projects, timeline) lives in a single `PROFILE` object, and the page is rendered from it.
- **Accessible:** semantic HTML, a skip link, keyboard-friendly controls, and support for the "reduce motion" setting.
- **No build step:** one HTML file with plain CSS and JavaScript.

## Tech stack

- HTML, CSS (custom properties, grid, multi-column) and vanilla JavaScript
- `IntersectionObserver` for lazy-loading media and highlighting the current section in the nav
- Google Fonts: Caveat, Newsreader and IBM Plex Mono
- Hosted on GitHub Pages

## Getting started

**Prerequisites:** a web browser. Python 3 is only needed to run a local server.

```bash
git clone https://github.com/BeniZargarov/portfolio.git
cd portfolio
python3 -m http.server 8765
```

Then open http://localhost:8765.

Use a local server rather than opening `index.html` directly, so the browser can load the media files from `assets/`.

## Usage

To change the content, edit the `PROFILE` object near the top of the `<script>` in `index.html`. Everything below the "no need to edit below this line" comment is rendering code.

Add a project like this:

```js
{
  slug: "my-project",
  title: "My Project",
  summary: "One or two sentences about what it is.",
  howItWorks: ["Step one", "Step two", "Step three"],
  deepDive: ["**Heading.** A paragraph with `code` allowed."],
  tech: ["Java", "Maven"],
  repo: "https://github.com/BeniZargarov/my-project",
  note: "optional handwritten note next to the title",
  media: null  // no media slot; or { video, webm, poster } or { frames: [...] }
}
```

To publish, push to `main`. GitHub Pages redeploys the site within about a minute.

## Project structure

```
index.html                       the whole site: PROFILE content, styles and rendering code
assets/clips/                    demo media (videos, or flipbook frames in subfolders)
docs/screenshot.jpg              the screenshot used in this README
.nojekyll                        tells GitHub Pages to serve the files as they are
```

## License

TODO: no license chosen yet. Until one is added, all rights are reserved.
