# Huynh Nguyen — Academic Homepage

A simple, single-page academic website built with Jekyll and hosted on GitHub Pages.

**Website:** [huynh071.github.io/personal-homepage](https://huynh071.github.io/personal-homepage/)

## Project structure

```text
.
├── index.md                  # All homepage content
├── 404.html                 # Custom not-found page
├── _config.yml              # Identity, URLs, and profile links
├── _data/publications.yml   # Selected papers and authored books
├── _includes/               # Navigation, news, and contact details
├── _layouts/homepage.html   # Shared page template
└── assets/                  # One stylesheet, portrait, and favicon
```

## Run locally

Install Ruby and Bundler, then run:

```powershell
bundle install
bundle exec jekyll serve
```

Open <http://localhost:4000/personal-homepage/>. To serve from the root path instead:

```powershell
bundle exec jekyll serve --baseurl ""
```

## Update the site

- Edit general content in `index.md`.
- Edit recent papers and authored books in `_data/publications.yml`.
- Edit news or contact details in `_includes/`.
- Edit identity and profile links in `_config.yml`.
- Edit presentation in `assets/css/style.css`.

`_site/` and `.jekyll-cache/` are generated locally and are intentionally not tracked.

## Acknowledgement

The design is adapted from the [Minimal Light academic homepage template](https://github.com/yaoyao-liu/minimal-light).
