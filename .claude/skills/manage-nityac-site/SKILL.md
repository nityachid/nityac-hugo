---
name: manage-nityac-site
description: >-
  Operating guide for nityac.com — Nitya's personal Hugo website (repo
  nityac-hugo). Use whenever the user asks anything about managing, editing,
  publishing, or understanding her website: adding or editing an essay/post,
  changing a page (about, work, connect, contact), changing the sidebar name,
  subtitle, avatar, or menu, previewing the site locally, publishing/deploying,
  fixing a broken link or URL, "where does X show up", "how do I add Y to my
  site", or any reference to nityac.com, "my website", "my Hugo site", or "my
  blog/essays". Explains what file renders what page, where things live, the
  publish pipeline, and common gotchas — written so someone with zero Hugo
  knowledge can act.
---

# Managing nityac.com (for dummies)

This is the operating manual for **nityac.com**, Nitya's personal website.
Read this first whenever she asks about her site — it tells you the structure,
what renders where, and how to make changes safely.

## The 30-second mental model

- The site is built with **Hugo** (a static site generator) using the
  **Stack theme**. Hugo is **not a CMS** — there's no dashboard. You **write
  Markdown files**, Hugo turns them into styled web pages.
- Repo: `nityachid/nityac-hugo`. Local path: `/Users/nityac/Code/nityac-hugo`.
- Live domain: **nityac.com** (set by `static/CNAME`), hosted on **GitHub Pages**.
- **Publishing is automatic:** commit + push to `main` → a GitHub Action
  (`.github/workflows/hugo.yml`) builds the site and deploys it. ~20–60s later
  it's live. No manual upload.

```
edit a .md file  →  git push to main  →  GitHub Action builds  →  live on nityac.com
```

## What renders what, and where (the key map)

Everything that becomes a page lives in `content/`. File → URL:

| File | Live URL | What it is |
|---|---|---|
| `content/_index.md` | `nityac.com/` | **Homepage body only.** ⚠️ See "Homepage is a custom template" below — this file's markdown renders as a plain paragraph block *underneath* a hardcoded hero, it is NOT the whole page. |
| `content/essays/_index.md` | `/essays/` | **Essays list page** — auto-lists every essay as cards. |
| `content/essays/<slug>.md` | `/essays/<slug>/` | **One essay.** e.g. `scaling-without-breaking.md` → `/essays/scaling-without-breaking/` |
| `content/about.md` | `/about/` | About page (currently "Coming soon"). |
| `content/work.md` | `/work/` | Work page (currently "Coming soon"). |
| `content/connect.md` | `/connect/` | Connect page (currently "Coming soon"). |
| `content/contact.md` | `/contact/` | Contact page (exists but NOT in the nav menu). |

**Essays are the main section.** In `config.toml`, `mainSections = ['essays']`
tells the theme that `content/essays/` is the blog feed. (It used to be called
`posts` — it was renamed to `essays` so the URL matches the "Essays" nav item.)

### ⚠️ Homepage is a custom template, NOT the default Stack theme layout
`layouts/index.html` is a **hand-written override** that completely replaces
the Stack theme's homepage rendering. It is the "Northern Editorial" design
(terracotta/bone, Libre Caslon serif) — NOT parked, NOT unused, it is what
actually renders live at `nityac.com/`.

This file **hardcodes the big hero heading and lede directly as literal HTML
text** (around line 107: `<h1>Founder.<br>Operator.<br>...</h1>` and the
`.lede` paragraph right after it). Those are plain strings in the template —
they do **not** read from `config.toml`'s `subtitle`, and they do **not** read
from `content/_index.md`'s frontmatter.

`content/_index.md`'s markdown body still matters, but only as filler: the
template drops it in via `{{ .Content }}` on the line `<main class="about">
{{ .Content }}</main>`, which renders as plain paragraphs *below* the hero
photo — it has no special styling and is easy to mistake for a stray/orphaned
line if you're not expecting it.

**The #1 mistake here:** editing the big orange "Operator. Builder. Systems
thinker."-style headline. If Nitya asks to change that big colored text (the
hero), **edit `layouts/index.html` directly**, not `content/_index.md` or
`config.toml`. Editing the wrong file silently succeeds (git commits fine,
build succeeds, no errors) but produces zero visible change to the actual
hero — the new text just shows up as a small plain-text line further down the
page, which looks like a bug but is actually "wrong file, right deploy."

### Site chrome (sidebar, menu, footer) — config.toml vs. the homepage override
`config.toml`'s `[params.sidebar]` block (`title`, `subtitle`, avatar) is Stack
theme's normal sidebar config. **On the homepage specifically, it is NOT used**
because `layouts/index.html` bypasses the sidebar entirely. It likely still
applies to the `<title>`/meta tags and to any other page that falls back to
the default Stack theme layout (e.g. if `/about/`, `/work/`, `/connect/` don't
have their own override) — check whether a given page uses the Stack sidebar
or also has a custom `layouts/` override before assuming `config.toml` changes
will be visible there.
- **Name** ("Nitya Chidambaram") = `title` at top of `config.toml`.
- **Subtitle** = `[params.sidebar] subtitle` — homepage ignores this, see above.
- **Avatar photo** = `[params.sidebar.avatar] src` → points at `img/profile-thumb.jpg`
  (actual file: `static/img/profile-thumb.jpg`; `static/` is served at the site root).
- **Nav menu** (Work, Essays, About, Connect) = the `[menu]` block in config.toml,
  but the homepage's own nav is ALSO hardcoded separately in `layouts/index.html`
  (lines ~94-102) — the two can drift out of sync, check both if a nav link
  needs to change.
- **Footer text** = `[params.footer] customText` in config.toml, but again the
  homepage has its own hardcoded `<footer>` in `layouts/index.html` (~line 126)
  that overrides it.

## How to do the common things

### Add a new essay
```bash
cd /Users/nityac/Code/nityac-hugo
hugo new essays/my-essay-title.md     # scaffolds the file with frontmatter
```
Then edit `content/essays/my-essay-title.md`:
- Write the body in Markdown (use `##` for section headings).
- **Set `draft: false`** (the scaffold defaults to `draft: true`, which hides it from the live build).
- Optional: fill in `description`, `tags`, `categories: ["Essays"]`.
- URL will be `/essays/my-essay-title/`.

### Edit an existing page or essay
Just open the matching `.md` file from the table above and edit the Markdown.

### Change the name / subtitle / menu / avatar
Edit `config.toml` (see "Site chrome" above). **Config changes require a server
restart** to preview — Hugo does NOT hot-reload `config.toml`.

### Preview locally before publishing
```bash
cd /Users/nityac/Code/nityac-hugo
hugo server          # then open http://localhost:1313/
```
Content edits live-reload automatically. Stop with `pkill hugo`.

### Publish (make it live)
```bash
git add -A
git commit -m "your message"
git pull --rebase origin main   # in case remote is ahead
git push origin main            # triggers the deploy Action
```
Watch the deploy: `gh run watch $(gh run list --branch main --limit 1 --json databaseId --jq '.[0].databaseId')`

## Gotchas (these will bite you — read them)

1. **Drafts are invisible.** A file with `draft: true` won't appear on the live
   site. Plain `hugo server` also hides drafts; use `hugo server -D` to preview them.
2. **`config.toml` changes need a server restart** (content changes don't).
3. **Stale `public/` folder** can make the local dev server show old/ghost pages
   (e.g. a deleted URL still returning 200). Fix: `pkill hugo; rm -rf public resources/_gen; hugo server`.
   The real test of what will deploy is a clean build: `hugo --cleanDestinationDir -d /tmp/check`.
4. **The theme is a git submodule** (`themes/hugo-theme-stack`). If `themes/` is
   empty after a fresh clone or branch switch, run `git submodule update --init --recursive`.
5. **CNAME = the domain.** Don't delete `static/CNAME` (contains `nityac.com`) or
   the custom domain breaks on the next deploy.

## History / context (so you're not confused later)

- The site was originally a Hugo blog with a sample "first-post" and a `posts`
  section. In June 2026 the section was renamed `posts` → `essays`, the sample
  post and a "Coming soon" essays placeholder were removed, and the first real
  essay ("Scaling Without Breaking") was added.
- **The "Northern Editorial" redesign IS live on the homepage** — via the
  `layouts/index.html` override described above, not as a separate static site.
  There are THREE places this same design shows up, and they are **not kept in
  sync with each other**:
  1. `layouts/index.html` — the real, live, deployed homepage.
  2. `homepage-mock/index.html` — a standalone local prototype file, not part
     of the Hugo build, not deployed anywhere. Useful for quickly previewing a
     tweak before touching the real template, but editing it has **zero**
     effect on nityac.com.
  3. `git stash` (`git stash@{1}` or similar — check `git stash list`) — an
     earlier, more complete static-HTML version of the same redesign
     (`index.html`, an `_hugo_old/` move, a static-deploy workflow), from
     before it was adapted into the `layouts/index.html` override. Likely
     superseded/stale now that the design is live via the Hugo override, but
     check with Nitya before assuming it's safe to drop.
  Design notes are in `DESIGN.md` at the repo root. **If a design change is
  requested, confirm which of these three Nitya means before editing** — this
  ambiguity has caused real confusion (an edit to #2 while she meant #1
  produced no visible change and took a long debugging detour to catch).
- Known small loose ends (may still exist): a leftover test file
  `essays/placeholder/index.html`, and a dead `/posts/first-post` link in
  `content/work.md`.

## Quick command cheat sheet
```bash
cd /Users/nityac/Code/nityac-hugo
hugo new essays/<slug>.md     # new essay
hugo server                   # preview at localhost:1313
hugo server -D                # preview incl. drafts
pkill hugo                    # stop preview
hugo --cleanDestinationDir -d /tmp/check   # test a real build
git add -A && git commit -m "..." && git push origin main   # publish
```
