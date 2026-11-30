# Brian Levin — Portfolio

Static portfolio site. No build step: plain HTML, CSS, and a little JS.

## Structure

```
index.html                  Home: hero, projects, experience, skills, contact
work/on-track-fitness.html  On Track Fitness case study (website + iOS/Android app)
assets/css/style.css        All styles
assets/js/main.js           Header scroll state, scroll reveal, footer year
assets/img/otf/             On Track Fitness website + app screenshots, app icon
assets/img/work/            Home page screenshots of other sites (Main Light)
```

## Run locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Add a project

1. Put screenshots in `assets/img/<project>/`.
2. Add a `.card` to the `.work-grid` in `index.html` (copy an existing one).
3. For a full write-up, copy `work/on-track-fitness.html` to `work/<project>.html` and point the card at it.

## Deploy

Any static host works: GitHub Pages (Settings → Pages → deploy from `main`, root), Netlify, or Vercel.
