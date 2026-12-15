<div align="center">

<img src="./logo.png" alt="Baramjo logo" width="88" />

# Baramjo

**My personal site — a fully static portfolio driven by a single `config.json`.**

[![Live Site](https://img.shields.io/badge/site-baramjo.tech-4caf50)](https://www.baramjo.tech)
![Status](https://img.shields.io/badge/status-personal%20site-blue)
![Static](https://img.shields.io/badge/stack-HTML%20%2F%20CSS%20%2F%20JS-orange)

</div>

---

## About

Baramjo is my personal website and portfolio. The name comes from **Bara'** + **Jo**rdan (I'm from Irbid). It's plain HTML, CSS and vanilla JavaScript with no build step and no framework. Everything you see on the page (hero, projects, articles, skills, timelines) is rendered from one file, `config.json`, so updating the site means editing JSON or dropping in a Markdown file.

## Features

- 🧑‍💻 **Hero section** with title, subtitle, short intro, logo, and social/contact links
- ⌨️ **Command-line navigation** — type in the navbar prompt (e.g. `cd projects`) and pick from autocomplete suggestions to jump to Projects, Articles, or About
- 🗂️ **Projects grid** — cards that open each project in a new tab (external repos or a site hosted inside this repo)
- 📝 **Articles** — write a Markdown file, register it in `config.json`, and it's rendered on `article.html` with [marked](https://marked.js.org)
- 🏆 **Certifications & awards** shown in a browser-window mockup with clickable tabs
- 🧠 **Skills** displayed as tags with a proficiency level
- 🕒 **Timelines** for Experience, Education, and Life Experience, sorted newest first. A timeline hides itself automatically when its array is empty.
- ✨ **Design** — glassmorphism panels, animated background blobs, fade-in on scroll, responsive down to small phones
- 🌐 **Custom domain** at `www.baramjo.tech` (via `CNAME`)

## Tech Stack

| Layer | Choice |
|---|---|
| Markup / logic | HTML + vanilla JavaScript (no build step) |
| Styling | Plain CSS (`css/style.css`) |
| Content | `config.json` + Markdown files |
| Markdown rendering | marked (loaded from jsDelivr) |
| Icons | Font Awesome 6.4 (cdnjs) |
| Fonts | Inter, Fira Code, Outfit (Google Fonts) |
| Hosting | Static hosting with a custom domain |

## Getting Started

```bash
# 1. Clone
git clone https://github.com/baramrayyan/baramjo.git
cd baramjo

# 2. Serve it locally (don't open index.html directly)
python -m http.server 8000
# then open http://localhost:8000
```

The site loads `config.json` and the article Markdown files with `fetch()`, which browsers block on `file://` URLs. Always use a local server.

## Editing Content

All content lives in `config.json`:

| Key | What it controls | Fields |
|---|---|---|
| `hero` | Top intro section | `title`, `subtitle`, `description`, `logo`, `links[]` (`name`, `icon`, `url`) |
| `projects` | Project cards (open in a new tab) | `id`, `title`, `description`, `url` |
| `articles` | Article cards | `id` (unique, used in the URL), `title`, `date`, `description`, `file` |
| `certifications` | Tabs in the awards mockup | `title`, `description`, `year` (optional) |
| `skills` | Skill tags | `name`, `level` |
| `education` | Education timeline | `title`, `institution`, `year`, `description` |
| `experience` | Experience timeline | `title`, `company`, `year`, `description` |
| `lifeExperience` | Life timeline | `title`, `year`, `description` |

### Adding an article

1. Create `articles/my-post.md` and write it in Markdown.
2. Add an entry to `articles` in `config.json`:

   ```json
   {
     "id": "my-post",
     "title": "My Post",
     "date": "2026-01-01",
     "description": "Short snippet for the card.",
     "file": "articles/my-post.md"
   }
   ```

3. It's now live at `article.html?id=my-post`.

### Adding a project

Add an entry to `projects`. For an external project, use a full URL. For a site hosted inside this repo, put it in `sites/<name>/` and use `sites/<name>` as the URL.

### How timelines are sorted

Items in each timeline are sorted newest first using the **first word of the `year` string** (e.g. `"2024 - 2029"` sorts as `2024`), so keep the start year first.

## Deploying

There's no build step. Push to the branch the site is served from and the static files go live as they are. The `CNAME` file points the site at `www.baramjo.tech`, so don't delete it or the custom domain will break.

## Project Structure

```
baramjo/
├── index.html          # Home page (sections are filled in by main.js)
├── article.html        # Article template, loads ?id=<article-id>
├── config.json         # All site content
├── css/
│   └── style.css
├── js/
│   ├── main.js         # Renders sections from config.json, CLI-style nav, animations
│   └── article.js      # Fetches and renders an article's Markdown
├── articles/           # Markdown articles
│   └── intro.md
├── sites/
│   └── qs/index.html   # Standalone single-file version of my quiz platform
├── logo.png
└── CNAME               # Custom domain
```

## Notes to Self

- `config.json` has a `mainSiteUrl` key that nothing in the code reads yet. Either use it or remove it.
- Titles, descriptions, and Markdown are inserted into the page as HTML (`innerHTML`, `marked.parse`) without sanitizing. That's fine for content I write myself, but never paste untrusted content into `config.json` or an article.
- `marked` is loaded from jsDelivr without a pinned version, so a future major release could change how articles render. Pin a version if something breaks.
- `articles/intro.md` is still a placeholder, so the Introduction article is basically empty.
- Fonts, icons, and `marked` come from CDNs, so the site needs an internet connection to look right.
