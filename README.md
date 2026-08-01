# Saravana Kumar — Developer Portfolio

A premium, dark-themed glassmorphism portfolio built with plain HTML, CSS and JavaScript — no build step, no frameworks, deploys straight to GitHub Pages.

**Live preview:** _add your GitHub Pages URL here after deploying_

## ✨ Features

- Dark theme with glassmorphism panels, ambient glow, and a subtle grid backdrop
- Dashboard-style hero panel with animated KPI counters (a nod to the Power BI work in the Projects section)
- Scroll-triggered reveal animations, respecting `prefers-reduced-motion`
- Fully responsive layout with an accessible mobile nav
- Semantic HTML5 landmarks (`header`, `nav`, `main`, `section`, `footer`) for accessibility and SEO
- Sections: Home · About · Education · Skills · Projects · Certifications · Contact · Résumé download
- Zero dependencies — just static files, so it's a perfect fit for GitHub Pages

## 🗂 Project structure

```
portfolio/
├── index.html          # Page markup and content
├── style.css            # Design tokens, layout, animations, responsive rules
├── script.js             # Nav toggle, scroll reveal, KPI counters, contact form
├── README.md            # You are here
└── assets/
    ├── favicon.svg               # Site favicon
    └── Saravana_Kumar_Resume.docx # Downloadable résumé
```

## 🎨 Design tokens

| Role            | Value                                   |
|------------------|------------------------------------------|
| Background       | `#0a0e17` / `#0d1424`                    |
| Glass surface     | `rgba(255,255,255,.055)` + blur(18px)    |
| Accent — cyan     | `#00d9ff`                                |
| Accent — violet   | `#7c5cff`                                |
| Accent — mint     | `#34e0a1`                                |
| Display font      | Space Grotesk                            |
| Body font         | Inter                                    |
| Data / mono font  | JetBrains Mono                           |

## 🚀 Running locally

No build tools required. Either:

```bash
# open directly
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## 📦 Deploying to GitHub Pages

1. Push this project to a GitHub repository (e.g. `saravana-portfolio`).
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Pick the `main` branch and the `/ (root)` folder, then **Save**.
5. GitHub will publish the site at:
   `https://<your-username>.github.io/<repository-name>/`

No configuration files are needed — the site is plain static HTML/CSS/JS.

## ✏️ Customizing

- **Content:** edit the copy directly inside `index.html`; each section is clearly commented.
- **Colors/type:** everything is driven by the CSS custom properties at the top of `style.css` under `:root`.
- **Résumé file:** replace `assets/Saravana_Kumar_Resume.docx` with an updated version and keep the same filename, or update the `href` in the "Résumé" links in `index.html`.

## 🧩 Tech

HTML5 · CSS3 (custom properties, grid, flexbox) · Vanilla JavaScript (IntersectionObserver) · Google Fonts (Space Grotesk, Inter, JetBrains Mono)

---

Built by Saravana Kumar — BCA graduate, software developer & data analytics aspirant.
