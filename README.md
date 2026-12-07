# Mason Clay portfolio

A single-page portfolio presenting Mason Clay’s software development experience and demo work for small business owners. It uses HTML, CSS and JavaScript. It has no build step or runtime dependencies.

## Local preview

From the repository root, copy the public site files to the ignored preview directory and bind the server to loopback.

```sh
mkdir -p .review/preview
cp index.html .review/preview/
cp -R assets .review/preview/
python3 -m http.server 4173 --bind 127.0.0.1 --directory .review/preview
```

Open http://127.0.0.1:4173/. Repeat the copy commands after editing. The Fairway Exchange images are captures of the protected demo’s desktop category grid and mobile equipment section. Both are static images of fictional inventory. Review the exact files before publication. Keep original captures and any private test evidence local.

## Publish after owner approval

1. Review the homepage text, the cropped demonstration screenshots and all files in the proposed commit. Check for private project files, credentials, unsupported claims and unapproved images.
2. Check `git remote -v` and `git ls-remote origin` to confirm repository identity and remote state. Use the free Pages plan for a public repository.
3. Stage the public files by name and review the staged changes.

   ```sh
   git add .gitignore .nojekyll AGENTS.md README.md index.html assets/favicon.svg assets/site.css assets/site.js assets/fairway-equipment-desktop.webp assets/fairway-equipment-mobile.webp
   git add -u -- assets/
   git diff --cached --check
   git diff --cached
   ```

4. With owner approval, commit and push.

   ```sh
   git commit -m "Build Mason Clay portfolio"
   git push origin main
   ```

5. Confirm **Settings → Pages** still uses **Deploy from a branch** with **main**, **/(root)** and **Enforce HTTPS**. The push triggers deployment with the existing configuration. [GitHub Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
6. Confirm the Pages deployment succeeds. Open https://mclay0.github.io/ in a signed-out browser and verify the homepage, styling, favicon and navigation over HTTPS.
7. Enter the verified public URL in HubSpot and check acceptance there.
