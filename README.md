# toasterdoodle.github.io

Redirect site forwarding `https://toasterdoodle.github.io/` to [https://toasterdoodle.github.io/personal-website/](https://toasterdoodle.github.io/personal-website/).

The portfolio source lives in [Toasterdoodle/personal-website](https://github.com/Toasterdoodle/personal-website).

- `index.html` redirects the root URL (preserving query parameters and hashes).
- `404.html` forwards unmatched subpaths (such as `/michael-chen-resume.pdf`) to the same path under `/personal-website/` in browsers. Existing project sites (like `/riftbound-card-tracker/`) continue to be served directly by GitHub Pages.
