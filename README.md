# Shrividya Subramanya — Portfolio

Personal portfolio site: [shrividya-hub.github.io/shrividya-portfolio](https://shrividya-hub.github.io/shrividya-portfolio/)

A single-page site covering experience, projects, certifications, and education — focused on AI security and cybersecurity (cloud security, application security, VAPT, SOC).

## Stack

- Plain HTML, CSS, and vanilla JS — no build step, no dependencies
- Fonts: [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) (labels/structure) + [IBM Plex Sans](https://fonts.google.com/specimen/IBM+Plex+Sans) (body), loaded via Google Fonts
- Hosted on [GitHub Pages](https://pages.github.com/)

## Structure

```
.
├── index.html       # entire site — markup, styles, and scripts in one file
├── myphoto.jpeg      # portrait, used in the About section
├── nccphoto.jpeg      # NCC photo, used in Achievements section
└── README.md
```

## Sections

`Hero` · `About` · `Experience` · `Skills` · `Projects` · `Certifications` · `Education` · `Achievements & Extracurriculars` · `Contact`

## Running locally

No build tools needed — just open the file, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying

Push to the `main` branch of this repo. GitHub Pages (Settings → Pages → Source: `main` branch, root) serves `index.html` automatically at:

```
https://shrividya-hub.github.io/shrividya-portfolio/
```

## Updating content

Everything lives in `index.html`:

- **Experience** — `#experience` section, one `.feed-item` per role
- **Projects** — `#projects` section, one `.proj-card` per project; update the `href` links to the real GitHub repos
- **Skills** — `#skills` section, grouped into `.skill-card` blocks
- **Certifications / Education** — their respective `#certifications` / `#education` sections

No CSS framework — styles are in the `<style>` block at the top of `index.html`, using CSS custom properties (`:root` block) for the color palette and fonts, so a palette or font swap only needs edits in one place.

## Contact

- Email: [shrisvidya28@gmail.com](mailto:shrisvidya28@gmail.com)
- LinkedIn: [linkedin.com/in/shrividya-s-7a5aba277](https://www.linkedin.com/in/shrividya-s-7a5aba277)
- GitHub: [github.com/Shrividya-hub](https://github.com/Shrividya-hub)
