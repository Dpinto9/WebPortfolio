# Web Portfolio

My personal website, with my experience, projects and CV. Made with HTML, CSS and JavaScript, with no framework and nothing to build.

![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?logo=githubpages&logoColor=white)

**[Open the website](https://dpinto9.github.io/WebPortfolio/)**

![Home](docs/home.jpg)

## Features

- Projects in a list that opens in place, with filters by area, links and technologies.
- CV shown on the page, with options to download and print.
- Contact form that opens the visitor's email with the message ready to send.
- A small character that walks around the first screen.
- Layouts for computer and phone.

![Projects, with one open](docs/projects.jpg)

## Design decisions

**No framework.** It is one page that changes a few times a year. Without dependencies there is nothing to update and nothing to build, and GitHub Pages serves the files as they are.

**Projects are data.** They live in `data/projects.json` and the page draws them. Adding a project doesn't touch the HTML, and another program can update the list. The page shows the newest first.

**No server for the contact form.** It writes an email instead of storing messages, so the site keeps no personal data.

## Add a project

Add an entry to `data/projects.json`:

```json
{
  "id": 13,
  "title": "Project name",
  "description": "What it does and who it is for.",
  "category": "fullstack",
  "image": "assets/images/projects/name.jpg",
  "date": "2026",
  "technologies": ["TypeScript", "Next.js"],
  "links": { "demo": "https://example.com", "github": "#" }
}
```

`category` can be `frontend`, `backend`, `fullstack` or `iot`. Use `#` when there is no link, and the button appears disabled.

Technologies get a badge by themselves. To choose its colour and logo, add it to `techBadges` in `script.js`. The moving strip and the language bar come from `skills` and `languages`, in the same file.

## Run it locally

The projects are loaded with `fetch`, so the page needs a local server:

```bash
git clone https://github.com/Dpinto9/WebPortfolio.git
cd WebPortfolio
npx serve
```

Each push to `main` is published by GitHub Pages.

## Project structure

```
├── index.html            The page
├── script.js             Projects, filters, windows and the walking character
├── data/projects.json    Projects
├── styles/               Base, fonts, animations and phone layout
└── assets/               Images, fonts and CV
```

## Next steps

- Move the work experience to a data file, like the projects.
- Make the project list work with the keyboard.
- Send smaller images to phones.
