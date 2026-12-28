# Robotic Sea Bass Website Source

This is the source code for my personal website, built with [Hugo](https://gohugo.io/) and the [Clarity](https://github.com/chipzoller/hugo-clarity) theme.

## Rendering the site locally

1. Install the **extended** edition of [Hugo](https://gohugo.io/installation/) and [Dart Sass](https://gohugo.io/functions/css/sass/#dart-sass) (the theme compiles its styles with it, so `sass` must be on your `PATH`). The deployed site is built with the versions pinned as `HUGO_VERSION` and `DART_SASS_VERSION` in [`.github/workflows/hugo.yaml`](.github/workflows/hugo.yaml).

2. Clone the repository with its theme submodule:

   ```bash
   git clone --recursive https://github.com/sea-bass/roboticseabass.com.git
   cd roboticseabass.com
   ```

   If you already cloned without `--recursive`, fetch the theme with:

   ```bash
   git submodule update --init --recursive
   ```

3. Start the development server:

   ```bash
   hugo server
   ```

   Then open <http://localhost:1313/>. The site rebuilds and the browser reloads whenever a file changes.
   Add `--buildDrafts` to include posts marked `draft = true`, and `--buildFuture` to include posts marked for publish at a future date.

To produce the static site exactly as it is deployed, run `hugo --gc --minify`; the output goes to `public/`.

## Deployment

Every push to `main` builds the site and deploys it to GitHub Pages through the [`hugo.yaml`](.github/workflows/hugo.yaml) workflow.

## Repository layout

| Path | Contents |
| --- | --- |
| `content/posts/<date>-<slug>/index.md` | One folder per post, with its images and videos alongside. |
| `content/about/`, `content/blog/` | The About page and the categorized post archive. |
| `config/_default/` | Site, theme, menu, and Markdown settings. |
| `layouts/shortcodes/` | Custom shortcodes used by the posts (see below). |
| `assets/sass/_custom.sass` | Style overrides on top of the theme. |
| `themes/clarity/` | The theme, as a Git submodule. |

## Writing a post

Create a folder under `content/posts/` containing an `index.md` and any media files. The front matter of an existing post is a good template; `url` sets the permalink (`YYYY/MM/DD/slug`), `thumbnail` the image shown in post lists, and `featureImage` the banner at the top of the post.

Shortcodes available in addition to [Hugo's built-in ones](https://gohugo.io/shortcodes/):

```text
{{</* image src="diagram.png" alt="Alt text" width="400" */>}}
Optional caption, written in *Markdown*.
{{</* /image */>}}

{{</* localvideo src="demo.mp4" */>}}
Optional caption.
{{</* /localvideo */>}}

{{</* youtube VIDEO_ID */>}}

{{</* caption */>}}
Caption for the embed above.
{{</* /caption */>}}
```

Math is rendered with KaTeX, using `\( ... \)` for inline and `$$ ... $$` for display equations.
