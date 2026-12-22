# Manthravarthini — Personal Portfolio

A clean, responsive personal portfolio website built with semantic HTML5 and CSS3 (no frameworks).

## Project Structure

- `index.html` — Semantic HTML5 page containing the header, Flexbox navigation, `about`, `skills`, `projects`, and `contact` sections, and footer.
- `style.css` — Responsive stylesheet using a strict three-colour palette (`#f7f5f0`, `#14213d`, `#9c3d28`), Flexbox navigation, CSS Grid card layouts, smooth scrolling, visible keyboard focus states, large tap targets, and a media query for screens below `700px`.
- `images/` — Compressed illustrations matching the site palette, each with descriptive `alt` text:
  - `hero-workspace.jpg`
  - `project-bookstore.jpg`
  - `project-notebook.jpg`
- `README.md` — Project overview and local viewing instructions.

## Featured Projects

Selected from the public GitHub profile [`manthra1325-collab`](https://github.com/manthra1325-collab):

1. **[Online Book Store (`myapp`)](https://github.com/manthra1325-collab/myapp)** — Multi-page React Online Book Store using React Router with dedicated pages for books, authors, and an About view.
2. **[Notebook & Web Practice (`411624149021`)](https://github.com/manthra1325-collab/411624149021)** — Browser-based Notebook app for adding, editing, and deleting notes, alongside HTML, CSS, and JavaScript exercises including a calculator layout.

## Design & Accessibility Highlights

- **Three-colour palette with verified WCAG contrast:**
  - Deep slate navy `#14213d` on warm paper `#f7f5f0` (**14.66:1**)
  - Terracotta accent `#9c3d28` on warm paper `#f7f5f0` (**6.19:1**)
- **Semantic HTML5:** `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`, single `<h1>`, ordered `<h2>` headings, and a skip-to-content link.
- **Responsive layout:** Flexbox navigation, CSS Grid for skills and projects, relative units, and a single breakpoint below `700px`.
- **Keyboard & touch friendly:** Clear `:focus-visible` outlines, smooth scrolling (respecting `prefers-reduced-motion`), and `44px+` minimum tap targets.

## Viewing Locally

Open `index.html` directly in your browser, or run a local server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.
