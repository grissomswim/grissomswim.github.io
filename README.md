# Grissom Swim & Dive website

This repository contains the team’s static website for [grissomswimanddive.org](https://grissomswimanddive.org).

## Toolchain

- Use asdf to install the Ruby version pinned in [`.tool-versions`](.tool-versions). [asdf setup guide](https://asdf-vm.com/guide/getting-started.html)
- Bundler manages the gems in [`Gemfile`](Gemfile) and their resolved versions in [`Gemfile.lock`](Gemfile.lock).
- The `github-pages` gem supplies Jekyll, which renders Liquid templates, reads YAML and CSV data, and compiles Sass into CSS. The site uses the Minima theme and `jekyll-feed`.
- The site uses [Tailwind CSS](https://tailwindcss.com/) for styling and [Alpine.js](https://alpinejs.dev/) for interactivity. Both load from CDNs in the browser, and [`_includes/head.html`](_includes/head.html) configures Tailwind.

## Local setup

```sh
git clone https://github.com/grissomswim/grissomswim.github.io.git
cd grissomswim.github.io
```

Install the Ruby version in `.tool-versions`. With asdf and its Ruby plugin installed, run `asdf install`. If Bundler is missing, install it with `gem install bundler`. Then install the project gems from the repository root.

```sh
bundle install
```

If Bundler reports that your platform is missing from the lockfile, run `bundle lock --add-platform "$(ruby -e 'puts Gem::Platform.local')"` and retry `bundle install`.

## Run locally

```sh
bundle exec jekyll serve --livereload
```

Open [localhost:4000](http://localhost:4000). Jekyll rebuilds when source files change. Restart the server after editing `_config.yml`.

- Update rosters, meets, board members, banquet details, and time standards in `_data/`.
- Edit the root HTML files for individual pages and `_layouts/` or `_includes/` for shared markup.
- Find styles in `_sass/` and `assets/css/`, and images in `assets/images/`.

Run `bundle exec jekyll build` for a one-off build. Jekyll writes the generated site to `_site/`, which Git ignores.

## Deploy

Merging a pull request into `main` triggers GitHub Pages to build and publish the site from source. [GitHub Pages publishing documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

Check the Pages build and deployment run in the repository’s **Actions** tab, then verify the changed pages on the live site. The repository’s [`CNAME`](CNAME) specifies `grissomswimanddive.org` as the custom domain.
