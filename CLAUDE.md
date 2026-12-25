# theme-frederick

A personal Micro.blog theme for troykitch.com, forked from microdotblog/theme-blank. It serves one site, so choose the simplest thing that works.

## Setup

- Theme repo: `~/Sites/troykitch/theme-frederick`, branch `master`. The repo is public.
- Preview site: `~/Sites/troykitch/preview`, outside this repo. It holds exported posts and config. Never copy anything from it into this repo.
- Hugo version: 0.158.0, to match Micro.blog. Don't use features added in later versions.

Check whether <http://localhost:1313> is already running. If it isn't, run this from `~/Sites/troykitch`:

```sh
hugo server --source preview --themesDir .. --theme theme-frederick
```

This builds the preview site's content with this theme, serves it at that address, and reloads the page when a file changes. Press Ctrl+C to stop it.

In `preview/config.json`, `plugins_html`, `plugins_css`, and `plugins_js` are empty on purpose, because the plug-in files aren't available locally. The original is `config.json.bak`.

## Rules

- Write plain CSS with no build step and no frameworks. Use as little JavaScript as possible.
- Keep the feeds, the microformats (h-entry, h-feed, h-card), and the IndieAuth, Micropub, and Webmention links.
- Keep the blank theme's files, even ones we don't change.
- Design for short posts, posts with no title, and posts with photos. Most posts are at least one of these.
- Don't commit or push. Leave changes uncommitted and provide a draft commit message.
- Never put secrets or private notes in any file here.
- Explain commands in plain language and use US spelling.

## Where things are

All paths are under `layouts/`.

- `_default/baseof.html`: the outer page and the browser tab title. The templates below fill its `main` block.
- `index.html`: home page
- `_default/single.html`: single posts and standalone pages
- `_default/list.html`: the category list, single categories, and year pages
- `list.archivehtml.html` and `list.photoshtml.html`: archive and photos pages. Hugo uses these copies, not the ones in `_default/`. Keep both copies identical anyway. Hugo treats these pages as the home page, so each sets its own `title` block.
- `partials/post-entry.html`: one post in a list, used by the home and list pages
- `partials/head.html`: contents of the page head, except the title. It loads `microblog_head.html`, which holds the feed links, IndieWeb links, stylesheet link, and plug-in hooks.
- `partials/footer.html`: footer, plus plug-in scripts
- The `.xml` and `.json` files: feeds and other machine-readable output
