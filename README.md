# Education Matters Blog

Welcome to the **Education Matters** blog repository for Mohikontok Sound Lab.

This repo will host markdown posts, assets, and any site‑generation configuration needed to publish the blog at `https://blog.mohikontok.com` (served via the existing Cloudflare tunnel).

## Repository Structure

- `posts/` – markdown files for each blog post.
- `assets/` – images, audio, and other media referenced by posts.
- `site/` – static site generator configuration (e.g., Jekyll, Hugo, or Next.js) used by the Cloudflare tunnel.

## Getting Started

1. Add a new post in `posts/` as a markdown file (`YYYY-MM-DD-title.md`).
2. Commit and push; the site will rebuild automatically via the CI pipeline.

Feel free to edit this README to reflect your chosen static‑site generator or publishing workflow.
