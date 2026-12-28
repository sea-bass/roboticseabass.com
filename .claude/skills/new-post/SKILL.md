---
name: new-post
description: Scaffold a new blog post for roboticseabass.com dated today, with complete front matter and placeholder subheadings. Use when the user wants to start, create, or draft a new post or article on this site.
argument-hint: "<post title> [-- notes on what the post is about]"
---

# New blog post

Create a new post folder under `content/posts/` with an `index.md` that is ready to write in.

Input: `$ARGUMENTS`

The input is the post title, optionally followed by notes about the topic.
If no title was given, ask for one before doing anything else.
Everything else below should be inferred, not asked.

## 1. Work out the names

Get the date from the system clock, never from memory:

```bash
date +%Y-%m-%d            # folder name
date +%Y/%m/%d            # url
date +%Y-%m-%dT%H:%M:%S%:z  # date field
```

Build the slug from the title: lowercase, drop apostrophes and other punctuation, turn each run of spaces or remaining non-alphanumeric characters into one hyphen, and trim hyphens from the ends.
For example, "ROSCon 2024: Highlights from Odense" becomes `roscon-2024-highlights-from-odense`.

- Folder: `content/posts/<YYYY-MM-DD>-<slug>/`
- File: `index.md` inside it
- `url`: `<YYYY/MM/DD>/<slug>` (no leading or trailing slash)

If the folder already exists, stop and say so instead of overwriting it.

## 2. Write the front matter

TOML front matter, with the fields in exactly this order:

```toml
+++
title = "<Title as given>"
date = "<timestamp from the date command>"
draft = true
author = "Sebastian Castro"
description = "<one or two sentences>"
summary = "<identical to description>"
categories = ["..."]
tags = ["..."]
thumbnail = "banner.png"
featureImage = "banner.png"
url = "<YYYY/MM/DD>/<slug>"
+++
```

- `draft = true` always. Every push to `main` deploys the site, so a new post must stay a draft until the user flips it.
- `description` and `summary` hold the same text: a short pitch written in the third person, in the style of the existing posts ("Read about Sebastian's experiences at ...", "Sebastian summarizes ..."). If the input gives too little to write one, use `"TODO: One or two sentence summary of the post."` for both.
- `categories`: pick 1 to 4 from the existing set, spelled exactly like this. Do not invent a category without asking.
  `Artificial Intelligence`, `C++`, `Career`, `Computer Vision`, `Machine Learning`, `Manipulation`, `Navigation`, `Python`, `Reinforcement Learning`, `Robotics`, `ROS`, `Software Development`, `Task and Motion Planning`
- `tags`: 3 to 6, free-form. Reuse the spelling of an existing tag when one fits; check with
  `grep -h '^tags' content/posts/*/index.md | grep -oE '"[^"]+"' | sort | uniq -c | sort -rn`.
  New tags are lowercase, apart from proper nouns and the tags that double as categories (`Robotics`, `ROS`, `Manipulation`, ...).
- `thumbnail` and `featureImage` name the same image file in the post folder. If the user named or supplied an image, use it; otherwise leave the `banner.png` placeholder (the site builds without the file) and mention it in the report.

## 3. Write the body

Under the front matter, lay out the post as placeholders only.
Do not write the post itself: the prose is the user's.

- An intro placeholder with no heading (posts open directly with text).
- Two to four `##` sections with headings that fit the title and notes, each holding a one-line `TODO` describing what belongs there.
- A horizontal rule, then a final `## Conclusion` section.

Match the shape to the kind of post when it is recognizable:

| Kind of post | Sections |
| --- | --- |
| Year in review ("20XX in Review: ...") | Intro, then `## Summary` with `### Presentations`, `### Open-Source and Community Contributions`, `### Personal Projects`; a section for the year's theme; `## Conclusion` looking ahead to next year |
| Conference recap | Intro with background, one `##` section per conference or theme, `## Conclusion` |
| Technical tutorial or guide | Intro and motivation, background or concepts, the main walkthrough sections, a demo or examples section, `## Conclusion` with further resources |
| Anything else | Sections inferred from the title and notes |

Formatting rules for everything written into the file:

- One sentence per line, including in placeholders.
- Write placeholders as HTML comments, `<!-- TODO: ... -->`, so nothing shows on a rendered page.
- Do not put shortcodes in the scaffold, not even inside an HTML comment: Hugo still runs them there, and an `image` shortcode pointing at a file that does not exist yet logs a build warning.
  Where a figure clearly belongs, leave `<!-- TODO: Figure: what it shows -->` instead.
  The shortcodes (`image`, `localvideo`, `youtube`, `caption`) and the KaTeX math syntax are described in `README.md`.

## 4. Check and report

Run `hugo --buildDrafts --quiet --destination "$(mktemp -d)"` to confirm the site still builds with the new post, and fix anything it reports.

Then report, briefly:

- the path of the new `index.md`;
- the categories and tags chosen;
- what is still to do: write the content, add the banner image, and set `draft = false` to publish;
- that `hugo server --buildDrafts` previews it at `http://localhost:1313/<url>/`.

Do not commit or push.
