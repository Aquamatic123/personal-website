# Leo Rouleau - Personal Website

Minimal static personal site built with **Hugo** and deployed to **Cloudflare Pages**.

## Structure
- `hugo.toml` - Site config, links, and navigation
- `layouts/` - HTML templates
- `assets/css/` - Stylesheet
- `content/writing/` - Markdown blog posts
- `static/` - Static files (`CV_LEO_ROULEAU_1.pdf`, `LRICON.jpg`)

## Commands
- `npm run dev` - Local dev server including drafts (`hugo server -D`)
- `npm run build` - Build static site into `public/` (`hugo --minify`)
- `npm run preview` - Build and preview locally with Wrangler
- `npm run deploy` - Build and deploy to Cloudflare Pages
