# Sandeepa Lakshan — Portfolio

Personal portfolio website of **Sandeepa Lakshan**, live at
[sandeepal513.github.io](https://sandeepal513.github.io/).

## Features

- Dark gradient design with featured projects and contact links
- **Automatic project list** — every new public repository on
  [@sandeepal513](https://github.com/sandeepal513) appears on the page by
  itself, with an automatically generated cover image, description,
  language and star count
- Language filter buttons generated from the repositories themselves
- Fully responsive — works on phone, tablet and desktop

## How it works

A single `index.html` file. The project section loads live data from the
GitHub API (`api.github.com/users/sandeepal513/repos`), so no manual
editing is needed when a new repository is created. Cover images come
from GitHub's automatic repository preview images.

## Run locally

Open `index.html` in a browser, or serve it:

```bash
python -m http.server 8000
```
