# News Grid

[Contributing](CONTRIBUTING.md) · [Security and privacy](SECURITY.md) · [Source history](https://github.com/fruscai/news_grid-public/commits/main/)

Open `index.html` to view the fictional edition. The home, articles, and about pages
work offline without a server. All sample copy and CSS artwork were created for this
replacement. The project has no third-party media, runtime dependencies, or external requests.

## Try it locally

Clone the source with Git, or download the source archive from GitHub and extract it.

```sh
git clone https://github.com/fruscai/news_grid-public.git
cd news_grid-public
```

Open `index.html` directly in a browser. The navigation and article links use local files; there is no account, package installation, build step or server requirement. If you prefer an HTTP preview and have Python 3, run `python3 -m http.server 8000 --bind 127.0.0.1` from this folder, then open `http://127.0.0.1:8000`. Stop the preview with Ctrl-C.

## Files and scope

- `index.html`: fictional newspaper front page.
- `article.html`: sample articles and anchors.
- `about.html`: edition information.
- `style.css`: local presentation.

In a fresh checkout, all 23 local references and seven article anchors resolved; the three HTML pages and stylesheet all returned HTTP 200 from the documented local server. No automated test runner, live news feed, hosted deployment or packaged release is included. Interactive browser behavior was not tested in this documentation check.

## Testing a story link offline

[The home page](index.html) links to individual stories by fragment in [article.html](article.html). The three pages share [style.css](style.css). There is no client router or compilation step.

Follow the reading link from the home page to `article.html#reading`, then use the Home link. With the keyboard, focus the skip link and press Enter. The target is the main content on that page.

**Troubleshooting.** If the page opens at the top instead of the requested story, compare the fragment after the hash with the article’s `id`. If the page is unstyled, confirm that all three HTML files sit beside `style.css`.

## Source status

**December 26, 2026.** All three pages rendered in headless Chrome and their local file references resolved. A keyboard and narrow-screen review remains useful after layout changes.

No GitHub release was published as of this check. Use the source history above to identify the revision you tested.
