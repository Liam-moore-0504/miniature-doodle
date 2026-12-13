# Personal website

This is a static website built with GitHub Pages and Jekyll. The workflow at
`../.github/workflows/pages.yml` builds the contents of this folder and deploys
them when changes are pushed to `main`.

## Personalize

- Replace the `YOUR NAME`, `YOUR FULL NAME`, and other sample text in the HTML files.
- Add photos under `images/` as `photo-home.jpg` and `photo-bio.jpg`.
- Add animated GIFs as `images/sticker-1.gif` and `images/sticker-2.gif`; the
  outlined sticker spots show where they will appear until you add them.
- Add paper PDFs under `papers/` and update the links in `papers.html`.
- Add program files under `programs/` and update the links in `programs.html`.
- Add long-form essay PDFs under `thoughts/`.

## Publish a thought

Create a new file under `_posts/` named with the post date, for example
`_posts/2026-12-13-a-short-thought.md`, then write:

```markdown
---
title: A short thought
---

Write your thought here. Markdown formatting is supported.
```

Commit and push the file to GitHub. The Pages workflow will rebuild the site,
and the Thoughts page will show the post with the date from its filename. To
enable publishing, set **Settings → Pages → Build and deployment → Source** to
**GitHub Actions**. The date is based on the filename, so enter the date when
you create the post.
