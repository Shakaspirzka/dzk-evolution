# DZK — multzu.com

Static English website, no database, build step, environment variables or server-side authentication.

- `index.html`: landing page with theatrical entrance riddle.
- `chapter-6/index.html`: existing Chapter 6 English edition, all 18 descriptions and 17 YouTube links preserved; finale served as local MP4.
- `assets/`: banner, finale cover and video.

Chapter 1 is listed but unavailable until original material is supplied. Other chapter titles were not available in the provided files, so they are not invented or published.

The entrance riddle is **not** a security mechanism: content is public and chapter URLs can be accessed directly. All case variants of `neo` and `ne0` are accepted, with surrounding spaces ignored. A successful answer is remembered only for the current browser session; the Entrance button resets it.

## Deploy on Vercel

Upload the **contents** of this folder to the root of the `dzk-evolution` GitHub repository (not the ZIP itself). Import this repository into Vercel as framework Other, no build or install command, output directory `.`. Test the preview deployment before reassigning `multzu.com` and `www.multzu.com`. Keep the Marketplace project unchanged; disable deployment protection on the new project if needed for public access. The riddle runs entirely in the browser.
