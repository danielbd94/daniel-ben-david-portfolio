# Portfolio Website

A modern, animated single-page portfolio built with **HTML**, **CSS**, and **JavaScript**. Styled with **Tailwind (CDN)** and enhanced with **GSAP animations** plus **particles.js** effects. Includes a **GitHub Activity** section (stats + recent events) and a **contact form** powered by **Formspree**.

## Live Demo
- GitHub Pages: https://danielbd94.github.io/daniel-ben-david-portfolio/

## Features
- Smooth UI animations (GSAP + ScrollTrigger)
- Particle backgrounds (hero + projects sections)
- Scroll progress indicator
- GitHub Activity section
  - Public repo count, total stars, followers, and recent commits (with fallback values if the API fails)
  - Recent activity feed with links to repositories
- Contact form
  - Basic validation and spam/gibberish checks
  - Sends messages via Formspree
  - Falls back to `mailto:` if submission fails
- Performance touches
  - Lazy-loading for images
  - Preloading of key images

## Tech Stack
- HTML5
- CSS3
- JavaScript (vanilla)
- Tailwind CSS (CDN)
- GSAP + ScrollTrigger (CDN)
- particles.js (CDN)

## Project Structure
```txt
.
├─ index.html
├─ styles.css
├─ script.js
└─ assets/
   ├─ (images used by the site)
   └─ ...
```

## Run Locally
### Option A: Open directly
Open `index.html` in your browser.

### Option B: Use a local server (recommended)
**VS Code (Live Server extension)**
1. Install "Live Server"
2. Right-click `index.html` -> "Open with Live Server"

**Python**
```bash
python -m http.server 5500
```
Then open: `http://localhost:5500`

## Deploy to GitHub Pages
1. Push this repo to GitHub.
2. Go to **Settings -> Pages**.
3. Under **Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: `main` (or your default branch) and `/root`
4. Save.

Your site will publish to:
https://danielbd94.github.io/daniel-ben-david-portfolio/

## Customize (quick checklist)
- Verify all GitHub references point to: **danielbd94**
- Confirm the `assets/` folder includes your images and the file paths match your code
- Update the contact form settings (Formspree endpoint + fallback email) if needed

## License
MIT
