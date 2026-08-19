# Portfolio
Shegaw Marie Bishaw - Portfolio
# Shegaw Marie Bishaw — Portfolio

Personal portfolio site for **Shegaw Marie Bishaw** — Health Informatician, Lecturer, and Digital Health Researcher at the University of Gondar, Ethiopia.

**Live site:** `https://<your-username>.github.io/` *(update once deployed)*

## About

A single-page portfolio covering:

- Professional summary and research interests
- Education (Diploma → BSc → MSc exchange → MPH)
- Professional and research experience
- Peer-reviewed publications, ongoing research, and fellowships
- Technical skills, certifications, and community engagement
- Contact details

The design is built around a health-records / data-system motif — monospace field labels, a "record card" status panel, and a timeline styled like chronological entries — to reflect a career spent working with HMIS, DHIS2, and EMR data.

## Tech

Plain HTML, CSS, and vanilla JavaScript in a single file — no build step, no dependencies.

- Fonts: [Fraunces](https://fonts.google.com/specimen/Fraunces) (display), [IBM Plex Sans](https://fonts.google.com/specimen/IBM+Plex+Sans) (body), [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono) (labels/data), loaded from Google Fonts
- Scroll-reveal animations via `IntersectionObserver`, with `prefers-reduced-motion` respected
- Fully responsive down to mobile; visible keyboard focus states throughout

## Project structure

```
.
├── index.html   # entire site — markup, styles, and script
└── README.md
```

## Running locally

No build tools required. Either:

- Open `index.html` directly in a browser, or
- Serve it locally:

  ```bash
  python3 -m http.server 8000
  ```

  then visit `http://localhost:8000`.

## Deploying with GitHub Pages

1. Push this repo to GitHub (as `<your-username>.github.io` for a root-level personal site, or any repo name for a project site).
2. Go to **Settings → Pages**.
3. Under **Source**, select the `main` branch and `/ (root)` folder.
4. Save. The site will be live at:
   - `https://<your-username>.github.io/` (if the repo is named `<your-username>.github.io`), or
   - `https://<your-username>.github.io/<repo-name>/` otherwise.

## Customizing

- **Photo:** no headshot is included yet — add an `<img>` inside the `.record-card` or hero section in `index.html`.
- **CV download:** to add a "Download CV" button, drop a PDF into the repo (e.g. `Shegaw_M_Bishaw_CV.pdf`) and link a button to it, e.g.:
  ```html
  <a class="btn" href="Shegaw_M_Bishaw_CV.pdf" target="_blank">Download CV ↓</a>
  ```
- **Colors, type, and copy** are all defined as CSS variables and plain markup at the top of `index.html` — no build tooling needed to edit.

## Contact

- Email: [shegawmarie@gmail.com](mailto:shegawmarie@gmail.com)
- LinkedIn: [@shegyemarie](https://www.linkedin.com/in/shegyemarie)

## License

© Shegaw Marie Bishaw. All rights reserved unless otherwise noted.
