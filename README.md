# Vignesh M Shet — Professional Portfolio

Static HTML/CSS/JavaScript portfolio designed around the supplied CIE-3 assignment. Hosted on GitHub Pages.

## Files
- `index.html`, `styles.css`, `app.js`: website
- `content.json`: editable portfolio content
- `admin/index.html`, `admin/cms.js`: browser-based GitHub content editor

## Deploy to GitHub Pages
1. Create a public GitHub repository, e.g. `vignesh-portfolio`.
2. Upload all files and folders in this project to the repository root (not the ZIP itself).
3. In GitHub, open Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch, branch `main`, folder `/ (root)`, then Save.
5. Wait for deployment. The URL will be `https://YOUR-USERNAME.github.io/vignesh-portfolio/`.
6. Open the live website and test every section.

## Built-in CMS setup
This static site has a lightweight browser-based CMS at `/admin/`. It edits `content.json` using GitHub's Contents API.
1. Create a GitHub fine-grained personal access token restricted to this repository only.
2. Grant repository permission **Contents: Read and write**. No other permissions are needed.
3. Open the live site's `/admin/` page, enter GitHub owner, repository and token.
4. Click Load current content, edit the JSON, then Save changes.
5. GitHub Pages will redeploy. The token is held only in the open browser page's JavaScript memory; it is not written to local storage or committed to the repository. Close the tab to discard it.
6. Revoke the token when no longer needed. Do not share it, paste it into chat, or place it in website source files.

**Security note:** Anyone who obtains the token can modify the repository within its granted permissions. Use a repository-specific fine-grained token, keep it private, and do not use this CMS from a shared/public computer. For stronger multi-user editing, use a proper OAuth-backed CMS with a trusted server/auth provider.

## Content still required from Vignesh
This project intentionally does not invent personal details, achievements, job history, project outcomes, class materials or reflection content. Replace all prompts/placeholders in `content.json` with verified information:
- Confirm exact specialisation wording and MBA batch.
- Add professional headshot, résumé URL, LinkedIn, professional Instagram and college email.
- Add actual experience and projects, with evidence and quantified outcomes where available.
- Add all Business Communication notes/PDFs, CIE submissions including CIE-4 products, class videos, Masters Video Series speakers and one-line takeaways, and class activity photos/write-ups.
- Add at least one original blog post.
- Add the actual 3-minute (±15 seconds), landscape, 1080p-or-better YouTube Unlisted video.
- Replace the reflection prompt with Vignesh's own 500–700 words answering all four required questions; add the downloadable PDF.
- Verify the professor's name and personalise the acknowledgement.

## Important
- Google Fonts are loaded from Google Fonts when online; the site remains readable with system sans-serif fallbacks.
- Keep an offline backup of this entire folder and all media.
- GitHub Pages availability and URL persistence cannot be guaranteed for 15 years. Maintain the repository and GitHub account, keep backups, and review hosting periodically.
