# Huynh Nguyen — Academic Homepage

A simple, single-page academic website built with Jekyll and hosted on GitHub Pages.

**Website:** [nvhuynh.github.io](https://nvhuynh.github.io/)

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

```sh
bundle install
bundle exec jekyll serve
```

Open <http://localhost:4000/>.

## Deploy

GitHub Actions builds the site with Jekyll and deploys it to GitHub Pages after
each push to `main`. The workflow can also be run manually from the Actions tab.
In the repository's **Settings → Pages**, the build source is **GitHub Actions**.

## Update the site

- Edit general content in `index.md`.
- Edit recent papers and authored books in `_data/publications.yml`.
- Edit news or contact details in `_includes/`.
- Edit identity and profile links in `_config.yml`.
- Edit presentation in `assets/css/style.css`.

`_site/` and `.jekyll-cache/` are generated locally and are intentionally not tracked.

## Acknowledgement

The design is adapted from the [Minimal Light academic homepage template](https://github.com/yaoyao-liu/minimal-light).
