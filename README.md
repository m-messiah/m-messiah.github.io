# m-messiah.cc

Personal website for Maxim Muzafarov (`m-messiah`), built with Jekyll and hosted on GitHub Pages.

## Structure

- `index.html` - Minimal landing page (hero + links)
- `videos/index.html` - YouTube videos and Shorts gallery (driven by `_data/videos.yml` and `_data/shorts.yml`)
- `blog/` - Archived 2012-2016 Russian blog (`blog/_posts/`, `blog/categories/`, `blog/index.html`)
- `_layouts/` - Shared Jekyll layouts for the blog
- `css/` - Vanilla CSS (`main.css`, `blog.css`, `syntax.css`), light/dark mode aware
- `.github/workflows/` - PR build & link validation (`pr-check.yml`) and GitHub Pages deployment (`pages.yml`)

## Adding videos

Append a YouTube video ID to `_data/videos.yml` (16:9) or `_data/shorts.yml` (9:16):

```yaml
- id: VIDEO_ID
```

## Local preview

Using Docker with the exact GitHub Pages builder image:

```sh
docker run --rm --entrypoint /bin/sh \
  -v "$PWD":/srv/jekyll:ro \
  -v /tmp/site:/tmp/site \
  ghcr.io/actions/jekyll-build-pages:v1.0.13 \
  -c "github-pages build --source /srv/jekyll --destination /tmp/site"
python3 -m http.server 4000 --bind 127.0.0.1 --directory /tmp/site
```

Or with Bundler:

```sh
bundle install
bundle exec jekyll serve
```
