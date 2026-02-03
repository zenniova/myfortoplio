# Zenni Wildan Ova – Portfolio Website

Simple, fast personal portfolio for **Zenni Wildan Ova** (Full-Stack & Automation Developer).

Built as a static site with:

- `index.html` – root shell that dynamically includes HTML partials
- `partials/*.html` – header, hero, services, projects, experience, skills, contact, footer
- `styles.css` – global styling with a modern dark + emerald accent theme

## Structure

- `index.html` – main entry, loads partials with a small JavaScript include helper
- `partials/header.html`
- `partials/hero.html`
- `partials/services.html`
- `partials/projects.html`
- `partials/experience.html`
- `partials/skills.html`
- `partials/contact.html`
- `partials/footer.html`
- `styles.css`

## Run locally

You can just open `index.html` in a browser, or use a simple static server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Deploy ideas

- GitHub Pages
- Vercel / Netlify (as a static site)

---

© {{YEAR}} Zenni Wildan Ova

