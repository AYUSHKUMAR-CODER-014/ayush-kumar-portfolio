# Ayush Kumar — Developer Portfolio

A responsive React + Vite portfolio with a cinematic dark/gold visual system, profile photo, certificate and resume sections, learning roadmap, cybersecurity learning path, mini terminal, and live public GitHub repository feed.

## Requirements
- Windows 10/11
- Node.js LTS (includes npm)
- VS Code

## Run locally
1. Extract the ZIP.
2. Open the `ayush-kumar-portfolio` folder in VS Code.
3. Open Terminal → New Terminal.
4. Run:

```bash
npm install
npm run dev
```

5. Open the local URL printed by Vite (usually `http://localhost:5173`).

## Build for production

```bash
npm run build
npm run preview
```

The production website is generated in `dist/`.

## Personal assets included
- `public/assets/ayush-kumar.webp` — supplied profile photo
- `public/assets/ayush-certificate.pdf` — supplied Academy of Skill Development certificate
- `public/assets/ayush-kumar-resume.pdf` — supplied resume

## GitHub integration
The Projects section fetches up to 100 public repositories from `AYUSHKUMAR-CODER-014` using GitHub's public REST API. It excludes forks and supports client-side filtering. GitHub rate limits or network restrictions may temporarily prevent the list from loading; the direct GitHub repositories link remains available.

## Before publishing
- Review the supplied resume PDF. It contains visible `TODO` placeholders and a CGPA entry; update those before sharing with recruiters.
- Confirm all displayed skills accurately represent your current level.
- Add a custom domain and deployment environment if desired.
- Contact links currently use the supplied email and social URLs.

## Stack
React, Vite, CSS, Lucide icons, GitHub REST API.

## Live project demos
Repository cards show a **Live demo** link when the corresponding GitHub repository has a `homepage` URL configured. To add one, open the repository on GitHub, choose **Settings → General**, and add the deployed website URL in the Website field. Repositories without a configured homepage show their source-code link only; demo URLs are never guessed.

## Visual update
- Passport-proportion portrait crop: `public/assets/ayush-passport.webp`.
- Subtle matrix-rain canvas, scanline overlay, animated hero reveal and floating cards.
- Reduced-motion accessibility preference is respected.
- Email contact: `ayushkr0214@gmail.com`.

## Professional visual refinement
The visual direction is now more restrained and enterprise-inspired: deep slate, warm champagne accents, cleaner spacing, rounded project surfaces and calmer motion. The matrix rain / scanline layer is disabled to keep the experience professional.

## Contact email
The contact form uses a `mailto:` action to compose a message to `ayushkr0214@gmail.com` in the visitor's configured email application. This does not send silently from the website; the visitor reviews and sends it from their mail app. For direct in-page delivery, connect a form service (such as Formspree) and configure its endpoint.

## V5 animation pass
- GSAP entrance choreography for hero copy and portrait.
- GSAP ScrollTrigger reveals for roadmap and credential cards.
- Lightweight gold particle field behind the hero portrait.
- Orbit, floating card, brand glint, hover lift and scroll cue motion.
- Particle canvas cleans up animation frames and resize listeners.

## V6 — immersive storytelling
- Added Apple-inspired editorial scroll storytelling with an original CSS 3D metallic orb.
- GSAP ScrollTrigger animates story copy and orb rotation in response to scroll.
- Added Experience navigation and responsive mobile layout.
- Uses original styling rather than Apple logos or proprietary assets.
