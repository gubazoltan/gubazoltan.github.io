# gubazoltan.github.io

My academic website. A small hand-written [Jekyll](https://jekyllrb.com) site: text lives in
two Markdown pages, lists live in `_data/`, and pushing to `main` publishes it.

## How to change things

| I want to…                              | Edit…                                                    |
| --------------------------------------- | -------------------------------------------------------- |
| change the text on the home page        | `index.md`                                               |
| change the research description         | `research.md`                                            |
| add a publication                       | `_data/publications.yml`                                 |
| add a conference, school or talk        | `_data/events.yml`                                       |
| add a course I taught                   | `_data/teaching.yml`                                     |
| add a degree                            | `_data/education.yml`                                    |
| change photo, bio or sidebar links      | `author:` in `_config.yml` (photo file is in `images/`)  |
| add or remove a link in the top bar     | `_data/navigation.yml`                                   |
| write a blog post                       | new file in `_posts/` (see below)                        |
| change colors, fonts or spacing         | `assets/css/main.css` (variables are at the top)         |

Each data file starts with a comment that lists its fields and shows an example.
New entries go at the top; they are shown in the order they are written.

### Blog posts

Create `_posts/YYYY-MM-DD-some-title.md`:

```markdown
---
title: Some title
tags: [hikes, numerics]
---

First paragraph (this one is used as the preview on the Extra page).

Math works with $e^{i\pi} = -1$ inline and $$ ... $$ on its own line.
```

The date and the address (`/posts/YYYY/MM/some-title/`) come from the file name.
Posts are listed on `/extra/`. That page is not linked in the top bar yet; uncomment
the entry in `_data/navigation.yml` to show it.

### A new page

Create e.g. `cv.md` with `title:` and `permalink: /cv/` between two `---` lines at the top,
write Markdown below, and add it to `_data/navigation.yml`.

## Preview on my computer

```bash
bundle install              # first time only
bundle exec jekyll serve    # then open http://localhost:4000
```

The preview refreshes when a file is saved. Only changes to `_config.yml` need a restart.

## What is where

```
_config.yml          site title, sidebar profile, settings
index.md             home page
research.md          research page (pulls in publications and events)
extra.md             list of blog posts
404.md               "page not found" page
_posts/              blog posts
_data/               the lists: publications, events, teaching, education, navigation
_layouts/
  default.html       the page frame: top bar, sidebar, footer
  post.html          a blog post (title, date, tags) inside that frame
_includes/           small templates that turn the _data lists into HTML, plus the icons
assets/css/main.css  the whole stylesheet
images/              profile photo and favicon
.github/workflows/   builds and publishes the site on every push to main
```

## Credits

The look is a re-creation of [AcademicPages](https://github.com/academicpages/academicpages.github.io)
(itself based on Minimal Mistakes by Michael Rose, MIT license, see `LICENSE`).
Icons are from Font Awesome Free (CC BY 4.0) and Academicons (SIL OFL 1.1).
