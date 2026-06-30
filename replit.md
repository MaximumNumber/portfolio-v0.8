# Mohammed Khalil — Portfolio & Blog

A personal portfolio and blog site for Mohammed Khalil (Yare Sama), an ML Researcher focused on ML Optimization, NLP, and ML for Biology.

## Stack

- **Runtime:** Node.js 20 (no npm dependencies)
- **Server:** Plain Node.js HTTP server (`server.js`) on port 5000
- **Frontend:** Static HTML/CSS/JS files
- **Content:** Blog posts stored as Markdown in `data/blogs/`, metadata in `data/blogs.json`

## How to run

```bash
node server.js
```

The workflow "Start application" is already configured and will auto-start.

## Project structure

- `index.html` — Homepage
- `projects.html` — Projects page
- `publications.html` — Publications page
- `blogs.html` — Blog listing page
- `blog-post.html` — Blog post template (rendered server-side with OG meta injection)
- `404.html` — Custom 404 page
- `server.js` — HTTP server with gzip, caching, OG meta injection, sitemap, robots.txt
- `data/` — JSON data files and blog Markdown files
- `src/` — Frontend assets (JS/CSS)

## User preferences
