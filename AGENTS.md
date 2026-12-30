# lplvlql.github.io

## Map

- `index.html`: the hub, one link per project.
- `<project>/index.html`: one folder per project, named like its repo.
- `page.css` all styles, `page.js` the section numbers and link row,
  `engine.js` the dotted backgrounds. Plain static files, no build step.

## Commands

- Check: `python3 -m http.server 8000`, then open each changed page.
- Final test, walk through: the check above is it. After the push, open the changed pages on the live site.
- Deploy: pushing to `main` publishes the site on GitHub Pages.

## Rules

- Push only what the owner asked for: a push is a deploy.
- A new or renamed project gets a folder here and a link on `index.html`.
- Each page shows its project's current status; read the project's repo,
  never edit it from here.
