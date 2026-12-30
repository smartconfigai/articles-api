# Articles API

> **This is the data source for an interview question.** It is a static, fake "paginated articles API" that candidates fetch during the "Summarize a Paginated API" coding exercise. The problem statement, evaluation guides, and reference solutions live in the internal `articles-api-solutions` repo.

Static JSON API served via GitHub Pages.

## Structure

- JSON files are in `api/articles/`
- Files use linked list navigation via `nextPage`/`previousPage` metadata
- Navigation path: page-1 → page-2 → page-3 → page-5 → page-6 (page-4 is orphaned)

## Deployment

Deployed via GitHub Actions to GitHub Pages. Files are accessible at:
- `https://smartconfigai.github.io/articles-api/api/articles/page-1.json`
