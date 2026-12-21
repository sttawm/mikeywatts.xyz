# mikeywatts.xyz

Personal site — plain static HTML/CSS, hosted free on GitHub Pages at
[mikeywatts.xyz](https://mikeywatts.xyz).

## Structure

```
index.html          Home: photo, links, and the full bio (About Me lives here)
about.html          Redirect to / (kept so old links still work)
research.html       ML Projects & Research
presentations.html  Paper Presentations
projects.html       Non-ML Work
writing.html        Writing index
writing/            Individual writing pages
cv/                 One-page CV (self-contained page; prints to one letter page)
resume/             Redirect to /cv/ (kept so old links still work)
style.css           All styling (light + dark)
assets/             photo.jpg, favicon.svg
CNAME               Custom domain for GitHub Pages
404.html            Not-found page
```

The CV is the page at `/cv/`, linked from the homepage links row.

## Editing

- **Text/links:** edit the relevant `.html` file and push. No build step.
- **Photo:** replace `assets/photo.jpg` (keep the same filename, or update the
  `src` in `index.html`).
- **CV:** edit the Google Doc URL in `cv/index.html` and in the links row of
  `index.html`.

## Preview locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

Pushing to `main` auto-deploys via GitHub Pages (Settings → Pages → Source:
`main` / root).

## Custom domain (mikeywatts.xyz)

At your DNS provider (Squarespace), set:

| Type  | Host | Value                  |
|-------|------|------------------------|
| A     | @    | 185.199.108.153        |
| A     | @    | 185.199.109.153        |
| A     | @    | 185.199.110.153        |
| A     | @    | 185.199.111.153        |
| CNAME | www  | sttawm.github.io.      |

Then in GitHub → Settings → Pages, set the custom domain to `mikeywatts.xyz`
and enable "Enforce HTTPS".
