# Frontend Mentor - Grid landing page solution

This is my solution to the [Grid landing page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges). It's my next step after the QR code component—moving from a single centered card to a full landing page hero layout built with CSS Grid.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Build a landing page hero section for a fictional education nonprofit featuring a headline and description on the left, a 2×2 grid of impact stats with hairline dividers on the right, a thin top navigation bar, and a footer strip below.

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for all interactive elements
- Open and close the navigation menu at any screen size (optional JavaScript)

### Links

- Solution URL: `https://www.frontendmentor.io/solutions/<your-solution-slug>`
- Live Site URL: `https://<your-github-username>.github.io/<your-repo-name>/`

## My process

### Built with

- Semantic HTML5 markup (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`)
- CSS custom properties (`:root` design tokens)
- CSS Grid (page shell, hero split, and 2×2 stats layout with hairline borders)
- Flexbox (header alignment, action buttons, and footer strip)
- Mobile-first workflow with `prefers-reduced-motion` support

### What I learned

- **Locking down file paths before coding:** Mapping out `index.html`, `style.css`, `script.js`, and `./assets/` up front prevents the broken asset and filename mismatch bugs I ran into on earlier GitHub Pages deployments.
- **Hairline dividers with CSS Grid:** Setting `border-top` and `border-left` on the grid container with `border-right` and `border-bottom` on each `.stat-card` creates crisp single-pixel dividers without double borders.
- **Fluid sizing without clutter:** Using `clamp()` for gutters, padding, and heading scales keeps the layout balanced across breakpoints before media queries even kick in.

### Continued development

- Add the optional `script.js` to toggle the mobile navigation menu cleanly, close it on `Escape`, and trap keyboard focus while open.
- Replace placeholder design tokens and logo paths with the exact values from `style-guide.md` and `/assets`.
- Explore optional extensions like counting the stats up from zero or loading them from a JSON file.

### AI Collaboration

- **Tools used:** Gemini.
- **How I used it:** Planned the repository file map, generated the initial semantic `index.html` and modular `style.css`, and rewrote this `README.md` from my perspective.
- **Takeaway:** Treating AI as a collaborator works best when I supply the exact folder structure and verify filenames, paths, and links before pushing to GitHub.

## Author

- Frontend Mentor - [@sib4498](https://www.frontendmentor.io/profile/sib4498)
- GitHub - [@sib4498](https://github.com/sib4498)
