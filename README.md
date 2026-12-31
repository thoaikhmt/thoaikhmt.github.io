# Thoai Nguyen — Personal Blog

Personal blog built with [Jekyll](https://jekyllrb.com/) and the
[Minimal](https://github.com/pages-themes/minimal) theme, automatically
published to **https://thoaikhmt.github.io/** via GitHub Pages.

---

## ✍️ How to write a new post

Create a new Markdown file inside the `_posts/` folder.

### File naming

Posts **must** use this filename format:

```
_posts/YYYY-MM-DD-post-slug.md
```

Example:

```
_posts/2026-12-31-five-little-monkeys-jumping-on-the-bed-song.md
```

The file name determines the post URL:

```
https://thoaikhmt.github.io/five-little-monkeys-jumping-on-the-bed-song.html
```

### Post template

Copy this template into your new file:

```markdown
---
layout: post
title: My Post Title
---

Write your post content here using Markdown.
```

The front matter (`---` block) is required:

| Field | Required | Description |
|---|---|---|
| `layout` | Yes | Always `post` for blog posts |
| `title` | Yes | Post title shown in the page and sidebar |
| `date` | No | Defaults to the date in the filename |
| `tags` | No | Optional list, e.g. `tags: [notes, life]` |

### Markdown cheat sheet

````markdown
## Heading 2

**bold text**, *italic text*, ~~strikethrough~~, and [a link](https://example.com).

- Bullet list
- Another item

1. Numbered list
2. Another item

> Blockquote

| Column A | Column B |
|----------|----------|
| value    | value    |

```python
print("Syntax-highlighted code block")
```

![Image description](/assets/img/my-image.png)
````

Tip: single line breaks are joined into one paragraph. Use a blank line
between paragraphs, or put two spaces at the end of a line for a line break.

---

## 🚀 How to publish

Publishing is automatic — there is no build command to run.

```bash
# 1. Write or edit a post inside _posts/
# 2. Stage and commit the changes
git add .
git commit -m "Add new post: My Post Title"

# 3. Push to GitHub
git push
```

Once pushed to the `main` branch, the GitHub Actions workflow in
`.github/workflows/pages.yml` builds the site and deploys it to GitHub Pages.
Deployment usually finishes in under a minute.

Live site: **https://thoaikhmt.github.io/**

You can check deployment status in the repository's **Actions** tab.

---

## 🖥️ Preview locally (optional)

Local preview requires Ruby and Bundler installed on your computer.

```bash
bundle install
bundle exec jekyll serve
```

Then open **http://localhost:4000** in your browser.

If you add a new gem to `Gemfile`, run `bundle install` again.

---

## 🗂️ Project structure

```
.
├── _config.yml                  # Site title, description, URL, theme settings
├── _layouts/
│   ├── default.html             # Main page layout: sidebar, nav, search, scripts
│   └── post.html                # Blog post layout with prev/next navigation
├── _posts/                      # All blog posts live here
├── assets/
│   └── css/style.scss           # Custom overrides for the Minimal theme
├── index.md                     # Homepage listing all posts
├── about.md                     # About page
└── .github/workflows/pages.yml  # Automatic GitHub Pages deployment
```

### Sidebar

The sidebar automatically shows:

- Site title and description (from `_config.yml`)
- **Home** and **About** links (`_layouts/default.html`)
- A **Search posts** box that filters post links as you type
- Links to every post in `_posts/` (newest first)

### Site settings

Edit `_config.yml` to change:

```yaml
title: Thoai Nguyen
description: Personal blog and notes.
author: Thoai
```

### Images

Put images in `assets/` (for example `assets/img/photo.jpg`) and reference them
in Markdown with:

```markdown
![Description](/assets/img/photo.jpg)
```

### Customizing styles

Theme overrides (sidebar width, font size, separator, navigation, search) are in
`assets/css/style.scss`. Changes take effect on the next push/deploy.

---

## 🔗 Useful links

- Live blog: https://thoaikhmt.github.io/
- Repository: https://github.com/thoaikhmt/thoaikhmt.github.io
- Jekyll documentation: https://jekyllrb.com/docs/
- Markdown guide: https://www.markdownguide.org/basic-syntax/
