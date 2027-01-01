# SVC Calendar ### ▶ [Check out the page!](https://lironaytek.github.io/svc-calendar//)

![SVC Calendar preview](assets/final.png)

A responsive Stardew Valley seasonal calendar built with HTML and CSS. Choose spring, summer, fall, or winter to view that season's birthdays, festivals, and events.

SVC Calendar was originally created in 2021 as one of my first web projects. It was later restored with local artwork, semantic HTML, and a modern responsive layout that works across phones, tablets, and desktop screens.

## Features

- Four seasonal calendar pages
- Original page artwork stored locally in `assets/`
- Responsive 2×2 season selection grid
- Flexible calendar pages with seasonal backgrounds
- Keyboard focus states and reduced-motion support
- No JavaScript, framework, or build step required

## Built with

- HTML5
- CSS3, including Grid, Flexbox, `clamp()`, aspect ratios, and media queries

## Run locally

Open `index.html` in a browser, or start a small local server from the project folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project structure

```text
.
├── assets/          # Buttons, wallpapers, calendars, and favicon
├── index.html       # Season selection page
├── springcal.html   # Spring calendar
├── summercal.html   # Summer calendar
├── fallcal.html     # Fall calendar
├── wintercal.html   # Winter calendar
└── style.css        # Shared responsive styles
```

Unofficial fan project. Stardew Valley and its artwork belong to their respective owners.
