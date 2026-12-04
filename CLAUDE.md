# Nunez Lab Website — Claude Code Guide

## What this is

Hugo static site (v0.88.1) using the **Wowchemy Academic v5** theme for the Nunez Lab at UBC. Deployed via GitHub Pages from the `docs/` folder.

**Do not upgrade Hugo** — v0.88.1 is pinned because Wowchemy v5 is incompatible with newer Hugo versions.

## Build & Deploy

```bash
hugo server -D          # Local preview at http://localhost:1313 (live reload)
hugo --gc --minify      # Build production output into docs/
```

After building, commit and push `docs/` to main. GitHub Pages publishes automatically.

**On celesblade-vi:** Hugo v0.88.1 (extended) is installed at `~/.local/bin/hugo` (downloaded directly from the pinned GitHub release, not a distro package) and `go` is installed system-wide via pacman — both are required since Wowchemy uses Hugo Modules with no vendored cache checked in.

**Push auth:** uses `git credential.helper=store`. If `git push` fails with "Invalid username or token", the stored/pasted PAT is the problem, not git config — verify a token directly with `curl -H "Authorization: token <t>" https://api.github.com/user` before trusting it (401 = bad token, 200 = good).

## Key Directories

| Path | Purpose |
|---|---|
| `content/` | All editable content — this is where almost all changes happen |
| `content/authors/` | Team member profiles (38+ members) |
| `content/publication/` | Research publications |
| `content/project/` | Research projects |
| `content/post/` | Blog posts |
| `content/home/` | Homepage widget sections |
| `config/_default/` | Site config (config.yaml, params.yaml, menus.yaml) |
| `assets/media/` | Images and media assets |
| `static/uploads/` | User-uploaded files |
| `docs/` | **Generated output — do not edit directly** |
| `layouts/` | Custom template overrides |

## Content Patterns

All content files use Markdown with YAML front matter. The pattern is always: create a folder, add `index.md` (or `_index.md` for authors).

### Adding/Editing a Team Member

Path: `content/authors/<slug>/_index.md` + `avatar.jpg`

```yaml
---
title: Full Name
superuser: false
role: PhD Student
organizations:
  - name: University of British Columbia
    url: https://www.ubc.ca
bio: One-sentence bio.
interests:
  - Natural Language Processing
  - Mental Health Informatics
education:
  courses:
    - course: MSc Computer Science
      institution: Some University
      year: 2022
social:
  - icon: envelope
    icon_pack: fas
    link: mailto:email@ubc.ca
  - icon: github
    icon_pack: fab
    link: https://github.com/username
  - icon: google-scholar
    icon_pack: ai
    link: https://scholar.google.com/citations?user=XXXXX
user_groups:
  - Grad Students   # see valid groups below
weight: 50          # lower = displayed earlier
highlight_name: false
---
```

**Valid `user_groups` values** (must also be listed in `content/home/people.md` to render as a section):
- `Lab Leadership`
- `Researchers`
- `Grad Students`
- `Undergrad Students`
- `Research Software Developer`
- `Team Members (Technical)`
- `Team Members (Medical)`
- `Patient Partners`
- `Visitors`
- `Alumni`

### Adding a Publication

Path: `content/publication/<slug>/index.md`

```yaml
---
title: "Publication Title"
authors:
  - First Author
  - admin        # use "admin" for Dr. Nunez, or author slug for lab members
  - Other Author
date: "2024-01-01"
doi: "10.1234/example"
publication_types: ["2"]   # 2=Journal article, 1=Conference, 3=Preprint
publication: "*Journal Name*, vol. X"
abstract: "Abstract text here."
featured: false             # true = appears in Featured section on homepage
tags:
  - NLP
  - Mental Health
url_pdf: ""
url_code: ""
url_dataset: ""
projects: []               # link to project slugs
---
```

**`publication_types` values:** 0=Uncategorized, 1=Conference paper, 2=Journal article, 3=Preprint, 4=Report, 5=Book, 6=Book chapter, 7=Thesis, 8=Patent

Add `featured.jpg` or `featured.png` for a thumbnail. Optionally add `cite.bib` for BibTeX.

### Adding a Project

Path: `content/project/<slug>/index.md`

```yaml
---
title: Project Name
summary: One-paragraph summary shown in listings.
date: "2023-01-01"
tags:
  - NLP
  - Clinical Decision Support
url_code: ""
url_pdf: ""
url_slides: ""
url_video: ""
---

Full project description in markdown here.
```

Add `featured.jpg` or `featured.png` for the project card image.

### Adding a Blog Post

Path: `content/post/<slug>/index.md`

```yaml
---
title: Post Title
date: "2024-01-01"
subtitle: ""
summary: Short description.
authors:
  - admin
tags:
  - Lab News
featured: false
draft: false
projects: []
---

Post content in markdown.
```

### Editing Homepage Sections

Files in `content/home/` control homepage layout. Key fields:
- `active: true/false` — show or hide the section
- `weight: N` — display order (lower = higher on page)

The homepage sections are: about, featured, projects, people, posts, blogs, contact, experience, accomplishments, skills, talks, tags.

## Navigation Menu

Edit `config/_default/menus.yaml` to add/remove/reorder nav links.

## Common Tasks

**Moving someone to Alumni:** Change their `user_groups` in `content/authors/<slug>/_index.md` to `- Alumni`.

**Featuring a publication on homepage:** Set `featured: true` in the publication's `index.md`.

**Hiding a homepage section:** Set `active: false` in the relevant `content/home/*.md` file.

**Reordering team members:** Adjust `weight:` — lower numbers appear first.

**Reordering homepage sections:** Adjust `weight:` in `content/home/*.md` files.

## Conventions

**PI dual-profile (`nunez/` + `nunez2/`)** — This is intentional, not a duplicate bug. `nunez/` is the `superuser: true` profile that drives the About widget (has full bio and organizations). `nunez2/` is a lightweight profile with empty organizations that renders cleanly in the Lab Leadership card on the People widget. Keep both in sync when changing headshot/role. If you edit one profile, consider whether the other needs the same change.

**Preferred-name format** — When a member's preferred name differs from their formal/legal name (often the name in their UBC email), display as `Preferred (Formal) LastName`. Examples: `Tom (Jincheng) Chen`, `Jenny (Yuci) Zhang`, `Soghomon (Saughmon) Boujkian`. Helps people connect the display name to the email address.

**Email icon policy** — Only show email social icons for **professional lab members** (Lab Leadership + staff: currently Louisa, Emrul, Olivia, Devon, Jenny, Jiao, Tom Chen, Joy, and Dr. Nunez; Kal and Komalpreet pending a UBC address) using their `@ubc.ca` addresses. Remove the envelope social block entirely for students, residents, medical students, alumni, and patient partners.

**Publication inclusion rule (JJ, 2026-11-11):** list lab-led papers (a lab member first or last author) plus co-authored papers on the lab's themes (AI in mental health or cancer care). Skip large-consortium papers outside those themes. Source of truth is JJ's CV (`~/GoogleDrive/Work/CV/_jjn-base-cv/base_CV.tex`); pull metadata/abstracts from Crossref and strip CJP's bilingual French subtitle.

**Scheduled roster changes:** Olivia Cook moves to Alumni after December 2026.

**News posts without event photos:** use a 1600x900 white collage of the venue/funder logos or journal covers as `featured.jpg` (2026-11 posts are examples). Space post dates apart; Hugo will not build future-dated posts.

**Degrees (JJ, 2026-12-04):** shown only as `postnominals: "PhD"` in front matter, rendered after the name on the People page and profile (custom `people.html` and `about.html` overrides). Highest degree only (`MD, PhD` where both); students list their highest completed prior degree. The `education:` block is a background record (degree + institution) and is NOT displayed, except for the PI (`superuser`) home bio. Sources: LinkedIn via work-brave (recipe in the vault's `browser-cdp-guide.md`), email signatures, paper bylines.

**Weight ordering within user groups:**
- `Team Members (Technical)`: professionals → PhD → MSc → BSc
- `Team Members (Medical)`: residents → medical students
- `Patient Partners`: alphabetical by last name

## Gotchas

- **`assets/jsconfig.json`** is rewritten with a machine-local Hugo cache path on every build/serve. `git checkout -- assets/jsconfig.json` before committing.
- **Avatar format:** if both `avatar.jpg` and `avatar.png` exist in a profile folder, Hugo uses `.jpg`. Delete the unwanted one rather than just adding the other.
- **Placeholder avatar (required):** a profile with NO avatar file renders squished on the People page (Maryam, Daniel Kua, 2026-11-11). For new members without a photo yet, copy `_vendor/github.com/wowchemy/wowchemy-hugo-modules/wowchemy/v5/archetypes/authors/avatar.jpg` as `avatar.jpg` into the profile folder.
- **`pics_to_sort/`** holds raw unsorted photos (often with Windows `:Zone.Identifier` files). Copy into the target profile folder as `avatar.jpg` — don't move or commit the originals.

## External references

- **Lab contacts & groups (source of truth for emails and member groupings):** `~/GoogleDrive/Work/Contacts and Groups.md` (Groups section + `## Lab Members`). The weekly lab agenda Google Doc (`1-ozQD0-495eiIAM9K8lGGs-VmeTvIqvxrZ1uBP8Y1_g`, one tab per week) is the best check for who's current; the roster lags it.
- **Deliberately not on the site (JJ, 2026-10-13):** MDS capstone students (short placements), Kelcey Bland (Kristin's postdoc), unrecognized FLEX students on the roster.

## Memory Setup (new machine)

Memories live in `.claude/memory/` (committed to this repo, travel with git). On each machine, create a symlink so the Claude Code harness finds them:

```bash
# Find the escaped path first:
ls ~/.claude/projects/ | grep nunez

# Then create the symlink (adjust escaped path as needed):
mkdir -p ~/.claude/projects/-home-<user>-<path>-nunez-comp-mental-health-cancer-care.github.io
ln -s /path/to/nunez-comp-mental-health-cancer-care.github.io/.claude/memory \
      ~/.claude/projects/-home-<user>-<path>-nunez-comp-mental-health-cancer-care.github.io/memory
```

On **celesblade-vi**: harness path is `-home-j2-src-nunez-comp-mental-health-cancer-care.github.io`, repo at `~/src/nunez-comp-mental-health-cancer-care.github.io`.

## Notes

- The `admin` author slug refers to Dr. Nunez (the lab director, `superuser: true`)
- `docs/` is the publish directory (not the default `public/`) — this is set in `config.yaml` for GitHub Pages
- Images should be placed in the same folder as the content file, or in `assets/media/`
