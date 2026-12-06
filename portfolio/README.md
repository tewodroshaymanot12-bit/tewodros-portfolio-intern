# Tewodros Haymanot Getachew - Portfolio

Static site (HTML, CSS, JavaScript, Three.js from a CDN). No build step.

## Run locally
Open `index.html` in a browser, or run `python -m http.server` in this folder and visit http://localhost:8000

## Deploy (GitHub Pages)
Copy these files into your portfolio repo, then: git add . ; git commit -m "Update portfolio" ; git push

## Fill in
- Certificate images are already included (assets/certs/ and embedded in index.html)
- Repo links: in index.html find `const REPO={}` and add e.g. `REPO[0]='https://github.com/...'` (project numbers 0 to 5 in listed order)
- Certificate verification links and the freeCodeCamp completion date: in the `C` array in index.html
- Project details (problem, implementation, screenshots): the `nd` placeholder in the project dialog code
