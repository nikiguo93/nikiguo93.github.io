# Manshan Guo — Academic Website

This is a minimal, responsive academic website built with plain HTML and CSS.

## Files
- `index.html` — website content and structure
- `style.css` — visual styling
- `assets/` — portrait and downloadable CV

## Publish with GitHub Pages
1. Open your repository: https://github.com/nikiguo93/nikiguo93.github.io
2. Upload `index.html`, `style.css`, and the `assets` folder to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. Wait a few minutes and visit https://nikiguo93.github.io

## Before publishing: important edits
Search `index.html` for:
- `[Add the exact title ...]` — replace with the exact ECCV HCV paper title.
- `[add co-authors ...]` — add authors in the published order.
- `YOUR_EMAIL_ADDRESS` — replace with the public contact email you want to use.
- Google Scholar and LinkedIn links — replace with your actual profile URLs.
- Check the biography, position, dates, thesis title, and degree wording.
- Add a PDF named `CV_Manshan_Guo.pdf` to `assets/` if you want the CV link to work.
- Add a portrait named `profile.jpg` to `assets/`. To display it, replace the `portrait-placeholder` div in `index.html` with:
  `<img class="portrait" src="assets/profile.jpg" alt="Manshan Guo">`
  and add `.portrait { width: 220px; aspect-ratio: 4 / 5; object-fit: cover; }` to `style.css`.

## Updating the website
Edit the files locally or directly on GitHub. Commit the changes to the `main` branch; GitHub Pages will rebuild the site automatically.
