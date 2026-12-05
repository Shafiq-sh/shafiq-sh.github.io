# Shafiq Kaja Mohideen — Portfolio Website

A simple, responsive personal portfolio based on the approved design mockup. No frameworks, package manager, or paid hosting required.

## Pages

- `index.html` — home / landing page
- `work.html` — professional experience
- `projects.html` — selected projects
- `books.html` — books read (46 titles)
- `about.html` — bio and education
- `styles.css` — shared responsive design
- `assets/shafiq-photo.webp` — portrait supplied by Shafiq
- `assets/mountain-art.webp` — illustration cropped from the approved generated mockup
- `resume.pdf` — latest i360 Data Engineer resume with portfolio hyperlinks

## Deploy on your existing GitHub Pages repository

1. Download and unzip the `Shafiq_Portfolio_GitHub_Pages_Final.zip` file.
2. Open your GitHub repository that powers your existing site (likely `shafiq-sh.github.io`).
3. In the repository, upload **the contents of the extracted folder** directly to the repository root, not the folder itself.
4. Select **Commit changes**, replacing your old `index.html` and `resume.pdf` when prompted.
5. Verify **Settings → Pages** has Source: Deploy from a branch; Branch: `main`; Folder: `/(root)`.
6. Visit `https://shafiq-sh.github.io/` after the Pages deployment finishes. Hard-refresh if an old version is cached.

### Notes

- Relative paths work both on a username website and on a project-subpath website.
- All links use standard HTML; there are no JavaScript dependencies.
- Contact information and your resume PDF are publicly visible when deployed.
- To edit book titles, open `books.html`. To change styles, edit `styles.css`.
- For the original mockup artwork, the landscape was extracted from your previously approved generated image.
