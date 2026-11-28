---
layout: post
title: "Building a GitHub Pages site with Jekyll, from scratch"
subtitle: "Ruby, Jekyll, layouts, posts, running it locally and publishing it, on Windows."
description: "A step-by-step guide to creating a username.github.io site with Jekyll on Windows, serving it locally and publishing it with Git."
date: 2026-11-28
category: Tooling
---

{% raw %}
How to create a `username.github.io` site with Jekyll, run it on your own PC, and publish it. Written for Windows using cmd. Replace `ikmcn` with your own GitHub username throughout.

---

## 1. What you're building

GitHub Pages hosts a website straight from a GitHub repository. If the repository is called `ikmcn.github.io`, the site appears at `https://ikmcn.github.io`.

Jekyll is the tool that turns Markdown files into web pages. You write posts in Markdown, Jekyll wraps them in your HTML layouts, and GitHub runs Jekyll for you every time you push.

```
You write .md files  →  Jekyll applies layouts  →  HTML pages  →  GitHub Pages serves them
```

---

## 2. Install the tools (once per PC)

### Ruby

Jekyll is written in Ruby.

1. Download **Ruby+Devkit** from [rubyinstaller.org](https://rubyinstaller.org/downloads/). Pick the version the site recommends (the one in bold).
2. Run the installer with the default options. On the last screen, leave **"Run 'ridk install'"** ticked.
3. A black window opens asking which components to install. Press **Enter** to accept the default, which installs the MSYS2 and MINGW toolchain. Press Enter again when it finishes.

### Jekyll and Bundler

Open a **new** cmd window, so it picks up Ruby, and run:

```
gem install jekyll bundler
```

Check both installed:

```
ruby -v
jekyll -v
bundle -v
```

### Git

If `git --version` doesn't work, install Git from [git-scm.com](https://git-scm.com/download/win).

---

## 3. Create the repository on GitHub

1. On GitHub, click **New repository**.
2. Name it exactly `ikmcn.github.io` (your username, then `.github.io`).
3. Make it **Public**, tick **Add a README**, and click **Create repository**.
4. Clone it to your PC:

```
cd C:\
git clone https://github.com/ikmcn/ikmcn.github.io.git
cd ikmcn.github.io
```

---

## 4. The folder structure

A minimal hand-built Jekyll site looks like this:

```
ikmcn.github.io/
  _config.yml          site settings
  Gemfile              which Ruby gems the site needs
  .gitignore           files Git should ignore
  _layouts/
    default.html       outer frame: head, nav, footer
    page.html          normal pages
    post.html          write-ups
  _posts/              write-ups, named YYYY-MM-DD-title.md
  _drafts/             unpublished posts
  assets/css/main.css  styling
  index.html           home page
  writing.md           list of all posts
  about.md             about page
```

**Rule worth knowing:** Jekyll skips any folder that starts with an underscore, except its own special ones (`_layouts`, `_posts`, `_includes` and so on). That makes a folder like `_archive/` a handy place to keep old posts without publishing them.

Create the folders:

```
mkdir _layouts _posts _drafts assets\css
```

---

## 5. The settings files

### `Gemfile`

```ruby
source "https://rubygems.org"

gem "jekyll", "~> 4.3"

group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.12"
end

# Needed on Windows
gem "tzinfo-data", platforms: [:windows, :jruby]
```

List each gem **once only**. Bundler stops with "You cannot specify the same gem twice" if a gem appears both at the top and inside the group.

If your Bundler is older and complains about `:windows`, use `platforms: [:mingw, :x64_mingw, :mswin, :jruby]` instead.

### `_config.yml`

```yaml
title: Ian McNerlin
description: Platform & IoT Engineering
url: "https://ikmcn.github.io"
baseurl: ""
author: Ian McNerlin
github_username: ikmcn

permalink: /:title/

markdown: kramdown
highlighter: rouge

plugins:
  - jekyll-feed

exclude:
  - Gemfile
  - Gemfile.lock
  - vendor
```

`permalink: /:title/` sets each post's address. A post called `2026-11-28-videostore-overview.md` ends up at `/videostore-overview/`, with the date dropped. Any links between posts have to use that form.

Jekyll only reads `_config.yml` when it starts. If you change it, stop the server and start it again.

### `.gitignore`

```
_site
.sass-cache
.jekyll-cache
.jekyll-metadata
vendor
```

`_site` is the built website. Jekyll rebuilds it every time, so it never goes into Git.

---

## 6. Layouts

A layout is an HTML template. `{{ content }}` marks where the page's own content gets placed.

### `_layouts/default.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>{% if page.title %}{{ page.title }} — {{ site.title }}{% else %}{{ site.title }}{% endif %}</title>
  <link rel="stylesheet" href="/assets/css/main.css" />
</head>
<body>
  <nav>
    <a href="/">{{ site.title }}</a>
    <a href="/writing/">writing</a>
    <a href="/about/">about</a>
  </nav>

  {{ content }}

  <footer>Built with Jekyll &amp; GitHub Pages</footer>
</body>
</html>
```

### `_layouts/page.html`

A layout can sit inside another one. This one just puts the page inside `default`:

```html
---
layout: default
---

{{ content }}
```

Every `layout:` a page asks for must exist as a file in `_layouts`. If it doesn't, Jekyll gives a warning and shows the page with no nav and no styling.

### `_layouts/post.html`

```html
---
layout: default
---

<article>
  <a href="/writing/">← writing</a>
  <p>{{ page.category }} · {{ page.date | date: "%B %Y" }}</p>
  <h1>{{ page.title }}</h1>
  {% if page.subtitle %}<p>{{ page.subtitle }}</p>{% endif %}

  {{ content }}

  {% if page.next_title %}
  <p>Next: <a href="{{ page.next_url }}">{{ page.next_title }} →</a></p>
  {% endif %}
</article>
```

`page.something` reads a value from the post's front matter (see the next section). That's how one layout shows a different title, date and "Next" link on every post.

---

## 7. Pages and posts

### Front matter

Every page and post starts with a block between two `---` lines. This is called front matter:

```yaml
---
layout: post
title: "VideoStore — Part 1: The Plan"
description: "Shown on the writing list."
date: 2026-11-28
category: Overview
---
```

A file **without** front matter isn't processed by Jekyll. It gets copied as it is, and if it's in `_posts`, it won't appear in your post lists.

### A post

Save it as `_posts/2026-11-28-hello-world.md`. The filename **must** start with the date in `YYYY-MM-DD-` form.

```markdown
---
layout: post
title: "Hello world"
description: "My first post."
date: 2026-11-28
category: General
---

This is my first post. **Markdown** works here.

A single newline does not break a line in Markdown.
Leave a blank line to start a new paragraph.
```

### The writing list: `writing.md`

```markdown
---
layout: page
title: Writing
permalink: /writing/
---

# Writing

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url }}) — {{ post.date | date: "%d %b %Y" }}
{% endfor %}
```

`site.posts` is every post, newest first. Jekyll builds this list for you, so a new post shows up without you touching this page.

### Listing a series in order

Give each post in a series `series: VideoStore` and `series_part: 1`, `2`, `3`… in its front matter, then:

```liquid
{% assign parts = site.posts | where: "series", "VideoStore" | sort: "series_part" %}
{% for post in parts %}
- [{{ post.title }}]({{ post.url }})
{% endfor %}
```

### Home page: `index.html`

```html
---
layout: default
---

<h1>Hi, I'm Ian</h1>
<p>Latest writing:</p>
<ul>
{% for post in site.posts limit:4 %}
  <li><a href="{{ post.url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>
```

Have **one** home page only: either `index.html` or `index.md`, never both.

### Styling: `assets/css/main.css`

Any CSS you like. Here's a starting point:

```css
body { max-width: 720px; margin: 0 auto; padding: 16px; font-family: sans-serif; line-height: 1.7; }
nav a { margin-right: 16px; }
pre { overflow-x: auto; background: #f4f4f4; padding: 12px; }
```

---

## 8. Run it on your PC

From the site folder, run these one at a time:

```
cd C:\ikmcn.github.io
bundle install
bundle exec jekyll serve
```

`bundle install` is only needed the first time, or after changing the `Gemfile`. When you see `Server address: http://127.0.0.1:4000/`, open **http://localhost:4000** in your browser.

| You want to | Do this |
|---|---|
| See changes | Save the file and refresh the browser (it rebuilds on save) |
| Auto-refresh the browser | `bundle exec jekyll serve --livereload` |
| Preview drafts too | `bundle exec jekyll serve --drafts` |
| See it on your phone (same Wi-Fi) | `bundle exec jekyll serve --host 0.0.0.0`, then browse to `http://<PC's IP>:4000` (find the IP with `ipconfig`) |
| Stop the server | **Ctrl+C** |

### Common errors

| Error | Fix |
|---|---|
| `You cannot specify the same gem twice` | A gem appears twice in the `Gemfile`. Remove the duplicate, `del Gemfile.lock`, then `bundle install` |
| `Could not find gem…` / `run bundle install` | Run `bundle install` |
| Errors mentioning `tzinfo` | Add the `tzinfo-data` line to the `Gemfile` (section 5) and `bundle install` |
| `Address already in use` | An old server is still running. Close it, or add `--port 4001` |
| Page shows with no nav or styling | Its `layout:` names a layout that doesn't exist in `_layouts` |
| Post missing from the lists | No front matter, or the filename doesn't start with `YYYY-MM-DD-` |
| Link between posts goes to 404 | The link doesn't match the `permalink` pattern. With `/:title/` it's `/hello-world/`, not `/2026-11-28-hello-world` |
| `_config.yml` change not showing | Stop and restart the server |

---

## 9. Publish to GitHub

Run these one at a time. Pasting several lines in together can merge them into one broken command, like `git pushbundle`.

```
git status
git add -A
git commit -m "Describe what changed"
git push
```

Then, the first time only, on GitHub:

1. Open the repository and go to **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**, the branch to **main**, the folder to **/ (root)**, and click **Save**.
3. Watch the build in the **Actions** tab. After a minute or two, the site is live at `https://ikmcn.github.io`.

From then on, every `git push` rebuilds the site automatically.

**One thing to know:** "Deploy from a branch" builds your site with GitHub's own fixed Jekyll setup (the `github-pages` gem). That's an older Jekyll than the one on your PC, and it only allows plugins from GitHub's approved list. `jekyll-feed` is on that list, and a simple hand-built site like this one works the same either way. If you ever need the exact same Jekyll version as your PC, or a plugin GitHub doesn't allow, switch **Source** to **GitHub Actions** and use the Jekyll workflow GitHub offers.

---

## 10. Everyday routine

1. `bundle exec jekyll serve` and open http://localhost:4000.
2. Write or edit a post in `_posts`, or start one in `_drafts` and move it across when it's ready.
3. Check it in the browser.
4. `git add -A`, then `git commit -m "..."`, then `git push`.
5. Check the live site a couple of minutes later.

To undo uncommitted changes and put the folder back to the last commit:

```
git checkout .
git clean -fd
```
{% endraw %}
