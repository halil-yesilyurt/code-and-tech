# Code & Tech

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/halil-yesilyurt/code-and-tech.svg)](https://github.com/halil-yesilyurt/code-and-tech/commits/main)
[![GitHub stars](https://img.shields.io/github/stars/halil-yesilyurt/code-and-tech.svg?style=social)](https://github.com/halil-yesilyurt/code-and-tech/stargazers)
[![Top Language](https://img.shields.io/github/languages/top/halil-yesilyurt/code-and-tech.svg)](https://github.com/halil-yesilyurt/code-and-tech)

Code & Tech is an independent technology publication and Next.js application for reading practical software and web development articles.

**[Live site](https://code-and-tech.halilyesilyurt.com)** · **[Source code](https://github.com/halil-yesilyurt/code-and-tech)**

## Current content source

The deployed application reads a recovered archive of 45 WordPress articles and their taxonomies from the local JSON files in `src/content/`. It does not currently query or require a live WordPress backend or WordPress REST API. The original WordPress service is no longer an application dependency; the `src/lib/wordpress.ts` module name and WordPress-shaped record types remain for compatibility with the recovered data.

Recovered article content is historical source material. Recovery alone does not verify every article's editorial accuracy or restore missing original media.

## Features

- Article pages with stable `/blog/<slug>` URLs, reading time and share links.
- Blog, interview, category and tag browsing based on the local archive.
- Title, excerpt and content search, with autocomplete suggestions.
- Sanitized rendering of recovered article HTML and normalization of known internal article links.
- Article metadata, XML sitemap and RSS feed generated from the archive.
- Projects page with a portfolio API request and fallback project records.
- Contact page linking to public professional channels; there is no active Resend contact-form endpoint.
- Newsletter form that sends a subscription to Mailchimp for confirmation.

## Screenshots

**Homepage**

<div align="center">

![Homepage](./public/main-page.webp)

</div>

**Blog listing**

<div align="center">

![Blog listing page](./public/blog.webp)

</div>

**Article page**

<div align="center">

![Article page](./public/post.webp)

</div>

**Interviews**

<div align="center">

![Interviews section](./public/interviews.webp)

</div>

**Category page**

<div align="center">

![Category page](./public/category.webp)

</div>

## Technology

- Next.js 16 App Router, React 19 and TypeScript.
- Tailwind CSS 4 with custom CSS.
- Local JSON archive for article and taxonomy data.
- Vercel for hosting.

## Run locally

Use a Node.js version supported by Next.js 16 and npm.

```bash
git clone https://github.com/halil-yesilyurt/code-and-tech.git
cd code-and-tech
npm ci
npm run dev
```

The site runs at [http://localhost:3000](http://localhost:3000). No WordPress server or `.env` file is required for the archive, search, sitemap or RSS features. Optional `NEXT_PUBLIC_SITE_URL`, Google site verification, and Google Analytics settings are read when configured.

## Checks

Run the project checks with:

```bash
npm run test:recovery
npm run test:home
npm run test:editorial
npm run test:site
npm run test:audit
npm run test:polish
npm run test:responsive
npm run lint
```

`npm run build` runs the project test scripts and then the Next.js production build.

## Project attribution

Code & Tech keeps its own publication identity. The project was built by [Halil Yesilyurt](https://halilyesilyurt.com/about); see the [Code & Tech portfolio case study](https://halilyesilyurt.com/projects/code-and-tech).

## License

This project is licensed under the [MIT License](LICENSE).
