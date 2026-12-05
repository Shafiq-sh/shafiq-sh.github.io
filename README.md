# Shafiq Kaja Mohideen — Portfolio Website

A responsive, single-page personal portfolio, designed for free hosting with GitHub Pages. No build process, npm, framework, or paid hosting needed.

## Files
- `index.html` — entire website, including its CSS
- `resume.pdf` — downloadable resume linked from the website

## How to publish (browser-only)
1. Sign into your GitHub account `shafiq-sh`.
2. Open https://github.com/new and create a **public** repository named exactly `shafiq-sh.github.io`.
3. Open the repository, click **Add file → Upload files**.
4. Upload `index.html` and `resume.pdf` from this folder (they must be in the repository's top level, not inside a nested folder). You may also upload this README.
5. Commit the files to the `main` branch.
6. Navigate to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main`, choose `/(root)`, then click **Save**.
7. After the Pages deployment completes, open https://shafiq-sh.github.io/ . If it initially returns 404, check **Actions** for build status and confirm `index.html` is at the root.

## Update the website
Edit `index.html` on GitHub with the pencil icon, or upload a new `index.html` and commit the replacement. Changes publish after the next Pages build.

## Customize
- Name, summary, projects, experience, and skills are written directly in `index.html`.
- All links are ordinary `href` URLs and can be replaced.
- Colors are defined near the top of the CSS block under `:root`.

## Privacy note
GitHub Pages is publicly accessible. The website displays an email address; the included resume PDF contains a personal phone number and email address. Review these before publishing.
