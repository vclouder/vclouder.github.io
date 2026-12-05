# Angelo Luciani

Personal site for Angelo Luciani, published at <https://vclouder.github.io>. Posts that are on [virtuwise.com](https://virtuwise.com/) today are not in this repo yet. See [Moving posts from virtuwise.com](#moving-posts-from-virtuwisecom) when you are ready to bring them over.

The design is a small theme in this repo: `_layouts`, `_includes`, and `assets/css/main.scss`. Text is [Inter](https://rsms.me/inter/). Code is [Geist Mono](https://vercel.com/font). Both are self-hosted from `assets/fonts` under the SIL Open Font License. The palette is near-black on white, with a quiet blue for links in body text, and a dark mode that follows the system until someone uses the header toggle. There is no theme gem.

Colors and type are the CSS variables at the top of `assets/css/main.scss`. Header links are `nav` in `_config.yml`. Footer links are `footer_links` in the same file. Layout changes are edits to the files under `_layouts` and `_includes`. The only JavaScript is `assets/js/theme.js`, which stores the light or dark choice.

There is no `LICENSE` file. The posts and pages are Angelo's writing, and this repository does not grant a license to reuse them.

## Preview locally

Ruby **3.4.13** is pinned in `.ruby-version` and in the `Gemfile`. Use a version manager that reads `.ruby-version` (rbenv, mise, asdf), then:

```bash
bundle install
bundle exec jekyll serve
```

Open <http://127.0.0.1:4000>. The server rebuilds when you save a file. `_config.yml` changes need a restart.

GitHub Pages serves `404.html` for unknown URLs. `jekyll serve` does not, so open <http://127.0.0.1:4000/404.html> to preview that page.

To build the site the way CI does, and to check internal links:

```bash
bundle exec jekyll build
bundle exec htmlproofer ./_site --disable-external
```

`html-proofer` checks the generated HTML, images, and internal links. External links are skipped so a third-party outage does not fail the check. Pull requests run this in [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

## Write a post

Add a Markdown file in `_posts`. The name is the date, then the slug:

```text
_posts/2026-12-05-my-post-title.md
```

```yaml
---
title: "My post title"
date: 2026-12-05 00:00:00 +0000
categories:
  - Notes
tags:
  - agents
description: "One or two sentences for the meta description and the home page."
---

First paragraph. If you leave `description` blank, this is shortened onto the home page.
```

| Field | Role |
| --- | --- |
| `title` | Headline. |
| `date` | Sort order, the byline, and the feed. Include a time and offset. The site timezone is UTC. |
| `categories`, `tags` | Shown next to the date. They are not part of the URL. |
| `description` | Meta description, and the line under the title on the home page. |

You do not need to set `layout`. Posts use `post`. Other pages use `page`. The theme does not render hero images. A Markdown image in the body is still shown at the column width. Put files in `assets/` when a post needs one.

## URLs, and keeping old ones

Permalinks are `/:title/`. `:title` is the slug in the filename, the part after `YYYY-MM-DD-`. This file is served at `/the-quiet-catastrophe-ais-compounding-errors-undermining-everything/`:

```text
_posts/2026-03-01-the-quiet-catastrophe-ais-compounding-errors-undermining-everything.md
```

Dates and categories stay out of the path on purpose. [virtuwise.com](https://virtuwise.com/) publishes each post at `/<slug>/`, and a date or category change should not move a URL that is already in the wild.

To publish a post at a specific old path, put that slug in the filename:

```text
_posts/2025-07-07-the-vmware-exit-tax-is-real-and-it-hurts.md
```

That becomes `/the-vmware-exit-tax-is-real-and-it-hurts/`, which matches the existing virtuwise.com path. The date in the filename can be the original publish date. It only affects ordering.

When the new slug and the old path differ, keep the old path with [`jekyll-redirect-from`](https://github.com/jekyll/jekyll-redirect-from). The plugin is already in the `Gemfile` and in `plugins` in `_config.yml`. Add the old path to the post:

```yaml
title: "A renamed post"
permalink: /new-slug/
redirect_from:
  - /the-old-slug/
  - /2024/03/01/the-old-slug/
```

Jekyll writes a page at each `redirect_from` path that sends the reader to the post. Use a leading slash and a trailing slash, matching the old URL's path (not the domain). The same key works on pages.

A one-off permalink on a single post overrides the site-wide style. Prefer the filename slug so every post stays consistent.

## Publishing

1. Open a pull request. The CI workflow builds the site and runs `html-proofer`.
2. Merge to `main`. [`.github/workflows/pages.yml`](.github/workflows/pages.yml) builds with the committed `Gemfile.lock`, uploads the site, and deploys it with GitHub's Pages actions (`configure-pages`, `upload-pages-artifact`, `deploy-pages`).

This repo already publishes with GitHub Actions. Leave **Settings → Pages → Build and deployment → Source** set to **GitHub Actions**. Pushes to `main` deploy to <https://vclouder.github.io>.

Dependabot opens weekly pull requests for Ruby gems and GitHub Actions. Merge those the same way.

## Custom domain later

virtuwise.com is the likely domain. Do this only after the posts you care about are already in this repo. Pointing DNS here before the content has moved will replace the current site.

This repo publishes with GitHub Actions. For that source, the custom domain is stored in the repo settings. A `CNAME` file is not required, and GitHub ignores it for an Actions deploy. Record the domain in settings, and commit a `CNAME` file so the intended domain is visible in the repo:

1. In the repo, open **Settings → Pages → Custom domain**, enter `virtuwise.com`, and save.
2. Add a `CNAME` file at the root of `main` whose only line is `virtuwise.com`.
3. At the DNS host for virtuwise.com, point the apex domain at GitHub Pages with these `A` records:

   ```text
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```

   Optional IPv6 `AAAA` records: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`.

   For `www.virtuwise.com`, add a `CNAME` record pointing at `vclouder.github.io`. Remove any old `A` or `CNAME` records that still point at the previous host. Avoid wildcard records such as `*.virtuwise.com`.
4. After DNS answers with those addresses, turn on **Enforce HTTPS** in Pages settings.
5. Change `url` in `_config.yml` to `https://virtuwise.com` (no trailing slash) and redeploy. Canonical links, the sitemap, and the feed use `url`.

Verify the domain on the GitHub account before cutting DNS, so the name cannot be claimed by another Pages site. GitHub's guide is [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

## Moving posts from virtuwise.com

virtuwise.com is a Bear blog. Each post is already at `https://virtuwise.com/<slug>/`, which is the path this site will use if the filename slug matches.

- [ ] Export the posts from Bear.
- [ ] For each post, add `_posts/YYYY-MM-DD-<existing-slug>.md`. Use the original publish date. Use the slug from the current URL, unchanged.
- [ ] Copy the title and body into the front matter and Markdown. Bear's export may be HTML. Convert it to Markdown and fix headings, code fences, and images.
- [ ] Set `description` to the old summary or the first paragraph. Add `tags` and `categories` you want on the new site. They do not change the URL.
- [ ] If a post has figures, put the files in `assets/` and embed them in the Markdown. This theme does not add hero images. Do not leave hotlinks to the old host if you can help it.
- [ ] If a slug cannot be kept (characters Jekyll strips, or a title you want to change), set the new filename and add `redirect_from` with the old path. See [URLs, and keeping old ones](#urls-and-keeping-old-ones).
- [ ] Run `bundle exec jekyll build` and `bundle exec htmlproofer ./_site --disable-external`. Open a few old paths locally and confirm they match.
- [ ] Merge, then spot-check the same paths on `https://vclouder.github.io/<slug>/`.
- [ ] Only then move DNS for virtuwise.com and update `url`. See [Custom domain later](#custom-domain-later).

The one-line under the name on the home page is `subtitle` in `_config.yml`.

## Migrating another post from Bear

The five newest posts are already in `_posts`. Bring the rest over the same way. Bear can also export every post as CSV from **Settings**, which saves copying each page by hand. The file rules stay the same either way.

1. Take the slug from the virtuwise.com path and the date from the post. Save `_posts/YYYY-MM-DD-<slug>.md`. The filename slug has to match the old path so `permalink: /:title/` keeps the URL.
2. Front matter needs the exact `title`, the original `date`, a `description` taken from the opening line, any Bear `tags`, and `canonical_url` set to the full virtuwise.com URL. `{% seo %}` already turns `canonical_url` into the canonical link, so search engines keep pointing at the original while both sites are live.
3. Convert the body to Markdown without changing the wording. Keep headings, links, lists, and quotes. Turn an embed into a link to the same address. If the post has images, save them under `assets/images/posts/<slug>/` and point the Markdown at those files, with alt text.
4. Do not paste the attribution line into the post. The post layout adds “Originally published on virtuwise.com” when `canonical_url` is set, and links it at the original.
