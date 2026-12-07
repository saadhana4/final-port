# Saadhana Karthikeyan — Portfolio

A responsive, single-page portfolio site. It uses plain HTML, CSS, and JavaScript, so it has no build step or package installation.

## Run locally

Open `index.html` in a browser. For a local web server, open a terminal in this folder and run:

```sh
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Customize

Edit `index.html`:

- Update the biography, project summaries, skills, education, and experience with verified details.
- Replace `YOUR_EMAIL@example.com` with the preferred public contact address.
- Replace the LinkedIn and GitHub links with personal profile URLs. They currently point to the service homepages.
- Add verified certification names and dates where indicated.
- Adjust the colors and layout in the `<style>` section near the top of the file.

The page honors `prefers-reduced-motion` and uses an observer to reveal sections as they enter the viewport.

The GitHub contribution calendar fetches the current calendar year for the public profile `saadhana4` when the page loads. It uses the community-run GitHub Contributions API, which scrapes public profile data and caches results for about one hour. The calendar shows GitHub contributions (which can include commits, issues, pull requests, and reviews), not a commits-only total. If the provider is unavailable, the graph shows a status message instead of fabricated data.

## Deploy

This is a static site. Upload `index.html` to any static hosting provider, or connect this folder to a static-site service such as GitHub Pages, Netlify, or Cloudflare Pages. No build command is required; use the site root as the publish directory.
