# artkauffman.com

A minimalist, static personal blog inspired by [Daring Fireball](https://daringfireball.net/) and [Bear Blog](https://bearblog.dev/).

The site is generated from Markdown files using a custom Python static site generator and deployed automatically through GitHub and Cloudflare Pages.

No database, application server, CMS, or third-party Python dependencies.

## How It Works

```text
GitHub Repository
       |
       | Push changes
       v
Cloudflare Pages
       |
       | Run build.py
       v
  Static HTML
       |
       v
  Published Blog
```

GitHub serves as the content management system. Creating or editing a Markdown file and committing the change triggers an automatic deployment.

## Repository Structure

```text
/
├── posts/           # Published blog posts
├── templates/       # HTML templates
├── static/          # CSS and other static assets
├── build.py         # Static site generator
└── README.md
```

## Writing Posts

Posts are Markdown files placed in the `posts/` directory.

Each post uses TOML frontmatter for metadata:

```markdown
+++
title = "The Future of Computing"
tag = "technology"
link = "https://example.com/article"
+++

Some thoughts about this article.

The actual post content goes here.
```

### Metadata

| Field | Required | Description |
|---|---|---|
| `title` | Yes | Post title |
| `tag` | No | Optional post category |
| `link` | No | Optional external article URL |

The Markdown body contains the post content and can be omitted for simple link posts.

### Publishing

Any Markdown file inside `posts/` is considered published.

- Creating a file publishes a new post.
- Editing a file updates the existing post.
- Deleting a file removes the post.
- The filename determines the post's URL slug.
- Publication dates are derived from Git history and remain unchanged when a post is edited.

No explicit publication date is required in frontmatter.

## Building Locally

Requires Python 3.11 or later.

No dependencies need to be installed.

```bash
python build.py
```

The generated website is written to `dist/`.

The `dist/` directory contains the complete, deployable website and is not committed to Git.

## Deployment

The repository is connected to Cloudflare Pages.

Cloudflare automatically builds and deploys the site whenever changes are pushed to the production branch.

Build configuration:

| Setting | Value |
|---|---|
| Framework preset | None |
| Build command | `python build.py` |
| Output directory | `dist` |
| Root directory | `/` |

## Design Principles

- **Static by default:** Published pages are plain HTML and CSS.
- **Zero dependencies:** The generator uses only the Python standard library.
- **Content portability:** Posts are plain Markdown files, independent of the publishing platform.
- **No database:** Git provides content storage and revision history.
- **No application backend:** No login system, server-side runtime, or public admin interface.
- **Simple publishing:** A Git commit is all it takes to publish.
- **Long-term maintainability:** The generator should be easy to understand, modify, or replace.

## Features

Planned functionality:

- Chronological homepage
- Individual post pages
- Link posts with external source attribution
- Optional tags and tag archives
- Archive by year
- RSS feed
- Atom feed
- XML sitemap
- Responsive typography
- Light and dark color schemes

The site intentionally avoids unnecessary JavaScript, complex layouts, and elaborate content management features.

---

*Just writing. Nothing more.*
