# Daniel Ben David - Portfolio

A modern, single page developer portfolio built with vanilla HTML, CSS, and JavaScript. It includes animated sections, project highlights, a contact form, and live GitHub activity pulled directly from the GitHub API.

## Live Demo

Once deployed with GitHub Pages, your site will be available at:

- https://danielbd94.github.io/daniel-ben-david-portfolio/

## Features

- Smooth, animation rich UI (GSAP and ScrollTrigger)
- Particle backgrounds for hero and projects sections
- Animated resume download button
- Contact form with validation, Formspree submission, and email fallback
- GitHub activity section that shows:
  - Public repositories
  - Total stars
  - Followers
  - Recent commits (last 30 days)
  - Recent activity feed
  - Top languages

## Tech Stack

- HTML5
- CSS3
- JavaScript (vanilla)
- GSAP (ScrollTrigger)
- particles.js
- GitHub REST API

## Project Structure

```text
.
├── index.html
├── styles.css
├── script.js
└── assets/
    ├── images and icons
    └── Daniel_Ben_David_resume.pdf
```

Note: the repository includes an `assets/` directory for images and other static files referenced by the site.

## Run Locally

This project is static, so you can run it locally with any simple web server.

### Option A: VS Code Live Server
1. Open the project folder in VS Code
2. Install the Live Server extension
3. Right click `index.html` and select **Open with Live Server**

### Option B: Python (built in server)
From the project root:

```bash
python -m http.server 5500
```

Then open http://localhost:5500 in your browser.

## Deployment (GitHub Pages)

1. Push this repository to GitHub
2. Go to **Settings** -> **Pages**
3. Under **Build and deployment**, select:
   - Source: **Deploy from a branch**
   - Branch: `main` (or your default branch) and `/root`
4. Save

GitHub Pages will publish your portfolio at:

- https://danielbd94.github.io/daniel-ben-david-portfolio/

## Configuration Notes

### Contact form
The contact form currently posts to a Formspree endpoint, and falls back to a `mailto:` link if the request fails. Update both to your own details:

- Formspree endpoint: update the `fetch(...)` URL in `script.js`
- Fallback email: update the `mailto:` target in `script.js`

### GitHub username
The GitHub activity section uses a hardcoded username in `script.js`. If you ever rename your account or want to reuse this site for a different profile, update the `username` constant.

## Credits

- Icons: Font Awesome and Devicon
- Animations: GSAP
- Particles: particles.js

## License

This project is open for personal use and customization. If you fork it, a link back is appreciated.
