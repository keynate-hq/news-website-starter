# news-website-starter

A dependency-free, accessible starter for a modern news website, built with semantic HTML, modern CSS, and vanilla JavaScript in a single `index.html`. It is a new open-source project with no claimed users or adoption — fork it, make it yours, and help improve it.

## Features

- Semantic landmarks and a skip link for keyboard users.
- Responsive headline grid, category filter, and live search over sample articles.
- Dark-mode toggle that respects `prefers-color-scheme`.
- Sample article data you can replace with your CMS or API.
- No build step and no dependencies.

## Quick start

```bash
git clone https://github.com/keynate-hq/news-website-starter.git
cd news-website-starter
python3 -m http.server 8000
```

Open http://localhost:8000, or open `index.html` directly.

## Customizing

Edit the site name in `index.html`, colors in the `:root` CSS variables, and the `ARTICLES` array in the script. For real data, replace `ARTICLES` with a `fetch()` call returning objects with `title`, `category`, `excerpt`, `author`, and `publishedAt`.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Bug reports and accessibility improvements are especially welcome.

## Disclosure

Maintained by Kanhaiya Kumar, founder of Keynate (https://keynate.com). The starter itself is fully open source.

## License

[MIT](LICENSE)
