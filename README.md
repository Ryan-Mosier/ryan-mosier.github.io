# Ryan Mosier’s engineering portfolio

Static HTML and CSS for GitHub Pages. The homepage is `index.html`, the project index and six project write-ups are in `projects/`, and all pages use `assets/css/site.css`. The site runs without a build step or JavaScript.

## Continue on another machine

Run `git clone https://github.com/Ryan-Mosier/ryan-mosier.github.io.git` and open the clone on the `main` branch. The site and its current images and PDFs are all in the repository. Git and a local static server are enough to work on it. There are no environment variables, package installs, or build commands.

Start with [PLACEHOLDERS.md](PLACEHOLDERS.md) for unfinished content, requested assets, and where each replacement belongs. The Golden Arduino download still needs two figures on page 2. Use the preview steps below to check links, downloads, and the layout at narrow and wide widths before pushing.

## Edit the site

- Update the project page and its summaries on the homepage and project index when dates, status or results change.
- Store approved figures under `assets/images/<project>/` and reviewed reports under `assets/documents/reports/`. Replace each matching figure slot with an image, descriptive alt text and a caption. See [PLACEHOLDERS.md](PLACEHOLDERS.md) for the open items and their markers.
- Replace `assets/documents/resume.pdf` in place when the résumé changes. Test a download from both the homepage and a project page.
- Keep the shared header and footer consistent across the HTML files. Navigation uses page-relative paths. The custom 404 page uses site-root paths so GitHub Pages can serve it at missing URLs of any depth on this user site.

## Preview locally

From the repository root, run `python -m http.server 8000 --bind 127.0.0.1` (`py -m http.server 8000 --bind 127.0.0.1` on Windows if Python uses the launcher). Open `http://127.0.0.1:8000/`. Open `http://127.0.0.1:8000/404.html` to inspect the custom error page.

## Publish after review

1. Review the résumé PDF for public contact details, clear capstone content with the team and sponsor, and confirm which files should be public. Stage only the site files and approved assets. Keep the implementation brief and unrelated local files out of the public commit.
2. Commit and push the approved site to the intended publishing branch. In the GitHub repository’s **Settings → Pages**, verify that **Deploy from a branch** uses that branch and **/(root)**, or select those values if Pages is still unconfigured. [GitHub Pages publishing documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
3. Once the Pages workflow succeeds, open the portfolio in a signed-out browser. Confirm the homepage, project links and résumé download work before submitting the URL. [Expected portfolio URL](https://ryan-mosier.github.io/)
