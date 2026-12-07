# News Aggregator App

![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E)
![Webpack](https://img.shields.io/badge/Webpack-4-8DD6F9)
![Sass](https://img.shields.io/badge/Sass-styling-CC6699)

A news headline aggregator that fetches top stories from the **NewsAPI** and renders them
as a responsive article list. Built on a lightweight Webpack starter with Babel and Sass.

---

## Features

- Fetches top headlines from NewsAPI.
- Renders image, title, description, and author per article.
- Empty-state message when no articles match.
- Webpack dev server with hot reload.
- Modular SCSS and a production build pipeline.

## Tech stack

- JavaScript (ES6), Babel
- Webpack 4 + dev server
- Sass
- NewsAPI

## Run it

```bash
npm install
npm start          # dev server
npm run build      # production build
```

The API key and URL are defined at the top of `src/scripts/index.js`:

```js
let url = "https://newsapi.org/v2/top-headlines?country=us&apiKey=...";
```

**Replace this key with your own** and keep it out of version control. The committed key
should be treated as compromised and revoked in the NewsAPI dashboard.

## Project structure

```
.
├── src/
│   ├── index.html
│   ├── scripts/index.js
│   └── styles/
├── webpack/
│   ├── webpack.common.js
│   ├── webpack.config.dev.js
│   └── webpack.config.prod.js
└── package.json
```

## Notes

- Based on the `wbkd/webpack-starter` template (MIT).
- NewsAPI's free tier does not allow browser requests from production domains; use a
  small proxy or a server-side key for a deployed demo.

## Author

**Rohini Koli**

- GitHub: [@Rohini341999](https://github.com/Rohini341999)
