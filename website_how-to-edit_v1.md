# How to edit your website

v1 · 2026-12-06 · This file stays in your folder and is never shown on the site.

## Where everything lives

| To change… | Edit this file |
|---|---|
| Name, job title, bio, email, profile links | `_data/profile.yml` |
| Papers (Publications page and CV) | `_data/publications.yml` |
| About page timeline (education, research and awards on one line) | `_data/timeline.yml` |
| Everything else on the CV page | `_data/cv.yml` |
| Menu in the header | `_data/navigation.yml` |
| Photo | replace `assets/img/profile.jpg` (keep the same name) |
| Downloadable CV | put the new PDF in `assets/pdf/`, then update `cv_pdf:` in `_data/profile.yml` |
| Colors and fonts | the `:root` block at the top of `assets/css/style.css` |

You should never need to touch `_layouts/`, `_includes/`, `index.html`, `publications.html` or `cv.html`.

## The four rules of these `.yml` files

1. **Indentation matters.** Use spaces, never tabs. Line new things up with the lines above them.
2. **A line starting with `- ` begins a new item** (a new paper, a new timeline entry, a new bullet).
3. **Put text in double quotes** `"like this"`. That way colons and other symbols inside the text are safe. Don't put a regular double quote inside quoted text; use curly quotes “ ” instead.
4. **Lines starting with `#` are notes to yourself.** The website ignores them.

The easiest way to add anything: **copy an existing block, paste it, and change the text.**

### Example: add a new paper

Paste this at the top of the `published:` list in `_data/publications.yml`:

```yaml
  - title: "Your paper title"
    authors: "Cassidy RN, Coauthor A, Fondufe-Mittendorf YN"
    journal: "Journal Name"
    year: 2027
    doi: "10.xxxx/xxxxx"
    summary: "One plain-language sentence about the finding."
```

Add a `summary:` line if you want the “In one sentence” box. Then delete the paper from `in_progress:` if it was listed there (that list is never shown on the site).

### Example: add a timeline entry

In `_data/timeline.yml`, at the point in time where it belongs. `type` sets the color: `education`, `research` or `award`.

```yaml
- type: research
  title: "Postdoctoral Fellow"
  org: "Institution name"
  location: "City, ST"
  dates: "2027 – present"
```

## Publish your changes

1. Save the file in VS Code.
2. Open **Source Control** (the branch icon on the left), type a short message such as "Add new paper", click **Commit**, then **Sync Changes** (or **Push**).
3. Wait 1–2 minutes and refresh https://richard-n-cassidy.github.io

**If the site doesn't update:** go to your repository on GitHub and click the **Actions** tab. A red ✗ means the build failed. Click it to see the error. It is almost always a `.yml` indentation problem or a missing closing quote on the line it names.

## Turn on the Resources page (later)

1. In `resources.md`, change `published: false` to `published: true` and write your content.
2. In `_data/navigation.yml`, delete the `# ` at the start of the two Resources lines.
3. Commit and push.
