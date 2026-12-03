# React-Demo

A set of simple placeholder HTML pages (header, nav, sidebar, login, footer and so on) built while
practising a team Git workflow: each page was added on its own feature branch and merged into `main`
through a pull request. Despite the repository name, **the project does not use React** — the page
names mirror the components a React app would typically have, but every page is plain static HTML.

## Features

- Seven placeholder pages, one per typical web-app section: header, nav, sidebar, login, footer, a
  contributor page and a sample page
- An `index.html` landing page that links to every page
- Shared navigation bar on every page, with the current page highlighted (`aria-current`)
- One shared, responsive stylesheet (`styles.css`)

## Tech used

- HTML5
- CSS3 (flexbox, custom properties, `clamp()`)
- Git and GitHub pull requests (branches `15190`, `prasanth` and `sample`, merged in PRs #1–#3)

## Project structure

```text
React-Demo/
├── index.html     # landing page linking to all pages
├── header.html
├── nav.html
├── sidebar.html
├── login.html
├── name.html
├── footer.html
├── sample.html
├── styles.css     # shared styles
└── README.md
```

## Run locally

No build step is needed.

```bash
git clone https://github.com/venkatesh18-bathula/React-Demo.git
cd React-Demo
# either open index.html in a browser, or serve the folder:
npx serve .
```

## What I learned

- Creating feature branches, pushing them and merging them through pull requests
- Basic HTML document structure (`<!DOCTYPE>`, `<head>` metadata, landmarks such as `<header>`,
  `<nav>` and `<main>`)
- Sharing one stylesheet across several pages

## Possible next steps

- Turn the placeholder pages into real React components (for example with Vite:
  `npm create vite@latest`) so the project matches its name
- Add real content to the login page (a labelled form) and the sidebar
- Delete the already-merged remote branches (`15190`, `prasanth`, `sample`)
