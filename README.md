# Huynh Nguyen — Academic Homepage

A simple academic website built with Jekyll and hosted on GitHub Pages.

**Website:** [nvhuynh.github.io](https://nvhuynh.github.io/)

## Project structure

```text
.
├── index.md                 # About introduction and Recent News on the homepage
├── news.html                # Redirects old news links to the homepage
├── education.md             # Education page
├── experience.md            # Academic experience page
├── publications.md          # Selected publications and books page
├── group.md                 # Research group page
├── teaching.md              # Teaching page
├── funding.md               # Research funding page
├── service.md               # Professional service page
├── contact.md               # Contact page
├── 404.html                 # Custom not-found page
├── _config.yml              # Identity, URLs, and profile links
├── _data/publications.yml   # Selected papers and authored books
├── _data/navigation.yml     # Shared page navigation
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

- Edit the About introduction in `index.md` and each section in its own Markdown file.
- Each section declares its public URL with `permalink` in its front matter.
- Edit menu labels and links in `_data/navigation.yml`. The matching `nav_key`
  in each page highlights its current menu item.
- Edit recent papers and authored books in `_data/publications.yml`.
- Edit homepage news in `_includes/news.md` and contact details in `_includes/contact.md`.
- Edit identity, office address, and profile links in `_config.yml`.
- Edit presentation in `assets/css/style.css`.

`_site/` and `.jekyll-cache/` are generated locally and are intentionally not tracked.

## Acknowledgement

The design is adapted from the [Minimal Light academic homepage template](https://github.com/yaoyao-liu/minimal-light).
