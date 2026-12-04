# sc-Shen.github.io

Personal homepage for OpenReview and academic profiles: <https://sc-Shen.github.io/>

## Local preview

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Publish

This repository is served directly by GitHub Pages from the `main` branch root.
Pushing `index.html` to `main` is enough; no build step is required.

```bash
git init
git add index.html README.md
git commit -m "Add personal homepage"
git branch -M main
git remote add origin https://github.com/sc-Shen/sc-Shen.github.io.git
git push -u origin main
```
