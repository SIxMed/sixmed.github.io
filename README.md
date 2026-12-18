# SIxMed — GitHub Pages deployment

This package contains the seven static pages for SIxMed and their shared stylesheet. No installation, server, database, npm, or build command is required.

## Deploy from the GitHub website

1. Extract the ZIP on your computer.
2. Sign in to https://github.com and create a new repository. Choose the SIxMed organisation as owner and a public repository if using GitHub Free. Name the repository exactly `sixmed.github.io` for the organisation website. For your personal or organisation root website, name it exactly `USERNAME.github.io`, replacing USERNAME with the owning GitHub account or organisation name. For a separate project site, name the repository `sixmed`.
3. Open the repository, select Add file → Upload files (or the upload link on an empty repository). Upload the extracted files themselves, not the ZIP or their enclosing folder. Ensure index.html is at the repository root. Include .nojekyll if visible; this disables Jekyll processing. Commit to the main branch.
4. Open Settings → Pages. Under Build and deployment select Deploy from a branch, then main and / (root). Click Save.
5. Check the Actions tab for deployment progress and return to Settings → Pages to find the published URL.

Expected URLs:
- SIxMed organisation website: https://sixmed.github.io/
- Root website: https://USERNAME.github.io/
- Project website: https://USERNAME.github.io/sixmed/

Both hosting patterns are supported because all internal links use relative paths.

**Before publishing publicly:** review the fellow list and confirm permission to publish the fellows' names and areas. Verify the existing Google Forms application link is accessible to intended applicants. The recruitment form is not recreated, and responses continue to use your existing external form.

## Edit the website
- index.html: homepage and mission
- software.html: software and repositories
- fellow.html: fellows and areas
- projects.html: research project
- publications.html: outputs
- seminar.html: conference and seminar details
- DeSE2026_Proof_Grounded_Clinical_Explanations.pdf: DeSE 2026 author preprint (PDF)
- open-positions.html: recruitment information and application link
- style.css: shared design and responsive layout
- .nojekyll: serve as static files

Edit files directly in GitHub with the pencil icon or upload updated versions with the same names. Commit changes to main to trigger a deployment. Do not change file names without updating links. Preview locally by double-clicking index.html.

GitHub official docs:
https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
