# Two Manifestos

A lightweight public website introducing *The Bridge of Meaning* and *The Agency of Architecture*.

## Personalize before sharing

- Replace `[AUTHOR NAME]` and the author biography in `index.html`.
- Replace `[ADD YOUR PREFERRED CONTACT EMAIL]` with an email address you monitor.
- Review the working book descriptions and adjust them to accurately represent the manuscripts.
- Update the page title and descriptions in the `<head>` if the site name or positioning changes.

## Publishing

The site is plain HTML and CSS; it has no build step or runtime dependencies. The GitHub Actions workflow in `.github/workflows/pages.yml` deploys the repository root on pushes to `main` and on manual runs.

On first setup, a repository administrator may need to enable Pages in **Settings → Pages** and choose **GitHub Actions** as the build and deployment source. The current session cannot change this repository setting. Once enabled, the workflow can deploy the site.
