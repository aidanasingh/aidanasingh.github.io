# aidanasingh.github.io

Source for [aidanasingh.github.io](https://aidanasingh.github.io), my personal site. Built with Jekyll on the [al-folio](https://github.com/alshedivat/al-folio) theme, with the template's demo content removed.

## Where things live

| What | File |
|---|---|
| Bio and photo | `_pages/about.md`, `assets/img/headshot_small.jpeg` |
| Name, social links, site settings | `_config.yml` |
| Projects | `_projects/*.md` (cover images in `assets/img/`) |
| Repositories page | `_data/repositories.yml` |
| CV page | `assets/json/resume.json`, resume PDF in `assets/pdf/` |

The theme itself (`_layouts`, `_includes`, `_sass`, `_plugins`) is unchanged from al-folio.

## Deploying

Pushing to `master` runs the **Deploy site** workflow, which builds the site and publishes it to the `gh-pages` branch. It takes about four minutes, and GitHub Pages caches pages for up to ten more, so hard-refresh to see changes.

To preview locally, install Ruby 3.2 and run:

```sh
bundle install
bundle exec jekyll serve
```

## Upstream

Forked from al-folio in October 2024. To pull in theme updates, add it as a remote and merge selectively:

```sh
git remote add upstream https://github.com/alshedivat/al-folio.git
git fetch upstream
```

## License

The theme is MIT licensed (see `LICENSE`). Site content is my own.
