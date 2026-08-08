Happy Birthday page — deployment guide

This folder contains a single-page static site (index.html) for a birthday landing page.

Quick local preview

- Run a simple static server from the project folder:

```bash
# Python 3
python -m http.server 8000
# Then open http://localhost:8000 in your browser
```

Deploy options

1) GitHub Pages (recommended for simple sites)

- Create a Git repository and push to GitHub:

```bash
git init
git add .
git commit -m "Initial site"
git branch -M main
# replace <URL> with your repository URL
git remote add origin <URL>
git push -u origin main
```

- This repository includes a GitHub Actions workflow (.github/workflows/deploy-pages.yml) which will package the repository and deploy to GitHub Pages automatically on push to `main`.
- If Pages is not enabled, go to your repository Settings → Pages and confirm the site is published.

2) Netlify (easy drag & drop or CLI)

- Drag-and-drop the `index.html` (and assets) to the Netlify deploy page: https://app.netlify.com/drop

- Or use the Netlify CLI:

```bash
npm i -g netlify-cli
netlify login
netlify init # follow prompts (link to your site)
netlify deploy --prod --dir=.
```

3) Vercel (connect repo or use CLI)

- Install Vercel CLI and run deploy:

```bash
npm i -g vercel
vercel login
vercel --prod
```

Custom domain and HTTPS

- GitHub Pages, Netlify, and Vercel all support adding a custom domain and provide automatic HTTPS.

Notes and next steps

- If you want me to push this repository to GitHub and enable a Pages site for you, I can prepare the repo locally; you'll need to create the remote repository and provide the URL or give me push access.
- I added a GitHub Actions workflow file so that after you push to `main`, GitHub Pages will build and publish the site automatically.

Contact me which hosting you prefer and I can proceed to set up the repo and CI/CD files further.
