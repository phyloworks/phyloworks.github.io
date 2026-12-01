# Heath Lab website (Jekyll prototype, version 2)

A Jekyll version of [phyloworks.org](http://phyloworks.org). Same pages and the same URLs,
but you edit text files and short lists instead of HTML.

## Where things live

| To change…                          | Edit this file                         |
|-------------------------------------|----------------------------------------|
| Home page: intro, PI box, the four link boxes, number of recent papers, lab photo | `index.md` |
| Lab members and alumni              | `_data/people.yml`                     |
| Publications                        | `_data/publications.yml`               |
| The menu bar                        | `_data/navigation.yml`                 |
| Research / Software / other pages   | `research.md`, `software.md`, `resources/join.md` |
| Colors and fonts                    | `assets/css/style.css` (top of file)   |
| Footer (EEOB/ISU links come from `navigation.yml`) | `_includes/footer.html` |
| Site-wide settings                  | `_config.yml`                          |

Every data file has instructions at the top. You can edit any of them right on github.com:
open the file, click the pencil icon, and commit. The site rebuilds in a minute or two.

### Common tasks

**Add a paper.** In `_data/publications.yml`, copy an entry, paste it at the top of the list, and edit it.
Bold lab members with `**Name**`. Papers appear in the order they are listed, so keep the newest at the top.

**Add a lab member.** Put a square photo in `images/`, then copy an entry in `_data/people.yml`.

**Move someone to alumni.** Delete their entry under `current:` and add a line under the right group in `alumni:`.

**Add a page.** Create `something.md` beginning with

```
---
title: Something
---
```

and write Markdown below it. The title (and an optional `subtitle:` line) appear in the colored band at the top, so don't repeat the title as a `#` heading. It appears at `/something.html`. Add it to `_data/navigation.yml` to put it in the menu.

## Previewing on your computer

```
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000. The `Gemfile` pins the same Jekyll version GitHub Pages uses.

## Publishing

**As a prototype in its own repo:** push this folder to a new repo (e.g. `phyloworks/lab-site-prototype`),
set `baseurl: "/lab-site-prototype"` in `_config.yml`, then in the repo's
Settings → Pages choose "Deploy from a branch", `main`, `/ (root)`.
It will be at `https://phyloworks.github.io/lab-site-prototype/`.

**To replace phyloworks.org:** set `baseurl: ""`, add a `CNAME` file containing `phyloworks.org`,
and replace the contents of `phyloworks.github.io` with this repo.
Turn on "Enforce HTTPS" in Settings → Pages.

## How it's built

- `_layouts/default.html`: the page shell (menu, footer). `_layouts/home.html`: the home page.
- `_includes/`: reusable pieces (menu, footer, person card, publication entry).
- No Bootstrap or jQuery. One stylesheet (`assets/css/style.css`) and a few lines of JavaScript for the mobile menu.
