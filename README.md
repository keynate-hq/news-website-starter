# news-website-starter

A dependency-free, accessible starter for a modern news website, built with semantic HTML, modern CSS, and vanilla JavaScript. It is a new open-source project with no claimed users or adoption — fork it, make it yours, and help improve it.

## Features

- Semantic landmarks (`header`, `nav`, `main`, `article`, `aside`, `footer`) and a skip link for keyboard users.
- Responsive headline grid, category filter, and live search over sample articles.
- Dark-mode toggle that respects `prefers-color-scheme`.
- Sample article data in `articles.js` that you can replace with your CMS or API.
- No build step and no dependencies.

## Quick start

```bash
git clone https://github.com/keynate-hq/news-website-starter.git
cd news-website-starter
python3 -m http.server 8000
```

Open http://localhost:8000 in your browser. You can also open `index.html` directly.

## Project structure

- `index.html` — page structure and templates.
- `styles.css` — responsive layout and theming.
- `articles.js` — sample data; replace with a fetch from your API.
- `app.js` — rendering, search, category filtering, and theme toggle.

## Customizing

Edit the site name and navigation in `index.html`, colors in the `:root` variables in `styles.css`, and articles in `articles.js`. To load real data, replace the `ARTICLES` array with a `fetch()` call that returns objects with `title`, `category`, `excerpt`, `author`, and `publishedAt` fields.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Bug reports and accessibility improvements are especially welcome.

## Disclosure

Maintained by Kanhaiya Kumar, founder of Keynate (https://keynate.com). The starter itself is fully open source.

## License

[MIT](LICENSE)
