# Vision-Portfolio

My video editing portfolio website.

## Deploy with GitHub Pages

This is a static site. The workflow in `.github/workflows/pages.yml` deploys it to GitHub Pages whenever changes are pushed to `main`.

In the repository's **Settings → Pages**, set the build and deployment source to **GitHub Actions**. The first deployment will run on the next push to `main` (or by manually starting the workflow from the Actions tab).

The portfolio references video files in `Videos/`. Add those files to the repository, preserving their filenames, or update the video URLs in `index.html` to use hosted video links. Without them, the portfolio page will load but its local video previews and playback will be unavailable.
