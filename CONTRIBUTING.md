# Contributing to News Grid

Open `index.html` with networking off. Follow an article link, return home and open the About page. Repeat at a narrow viewport. If navigation fails, include the starting page and the target filename. The shell check below only checks that the four local files are present.

From the repository root, run the following check in a POSIX shell.

```sh
test -s index.html && test -s article.html && test -s about.html && test -s style.css
```

## What to include in a change

When adding a story, link directly to its unique fragment. Check keyboard navigation and the narrow layout with the network disabled.

Include the revision you tested and the first failing step. See [setup and troubleshooting](README.md) and [security guidance](SECURITY.md).
