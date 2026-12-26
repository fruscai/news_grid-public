# News Grid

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

## Contributing

Open `index.html` with networking off. Follow an article link, return home and open the About page. Repeat at a narrow viewport. If navigation fails, include the starting page and the target filename. The shell check below only checks that the four local files are present.

From the repository root, run the following check in a POSIX shell.

```sh
test -s index.html && test -s article.html && test -s about.html && test -s style.css
```
