# Lumora Dental — Modern Dental Clinic Web Application

A responsive, high-performance multi-page web application for a modern dental clinic, featuring smooth micro-interactions, scroll-triggered typography reveals, and SEO-optimized architecture.

## 🌟 Features

- **Multi-Page Architecture**:
  - `index.html` — Homepage with Hero, About, Practice Philosophy, Services Showcase, Doctors, Testimonials, and Booking Call-To-Action.
  - `service.html` — Detailed treatment descriptions, specialized dentistry care, and pricing transparency.
  - `about.html` — Clinic background, mission, technology overview, and team profiles.
  - `blog.html` — Oral health guides, dental hygiene tips, and clinic updates.
  - `privacy.html`, `terms.html`, `cookies.html`, `licenses.html` — Complete legal and compliance pages.
  - `404.html` — Custom branded fallback page.

- **Design & Animation**:
  - Built with clean HTML5 & modular CSS3 design tokens.
  - **GSAP (GreenSock)** & **ScrollTrigger** for scroll-driven animations and viewport reveals.
  - **SplitText** for dynamic typographic headline animations.
  - Google WebFont Loader with the **Sora** typeface.

- **SEO & Social Sharing**:
  - Full OpenGraph (`og:title`, `og:description`, `og:image`) and Twitter Card integration.
  - Semantic HTML5 heading structures.
  - Mobile-responsive navigation drawer and touch optimizations.

## 🚀 Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+), jQuery
- **Libraries**: GSAP, ScrollTrigger, SplitText, WebFontLoader
- **Deployment**: Static Web Hosting / GitHub Pages (`.nojekyll` included)

## 📁 Directory Structure

```
├── 404.html
├── about.html
├── blog.html
├── cookies.html
├── index.html
├── licenses.html
├── privacy.html
├── service.html
├── terms.html
├── assets/
│   ├── css/
│   │   └── lumora.css
│   ├── img/
│   │   └── [optimized images & svg icons]
│   └── js/
│       ├── gsap.min.js
│       ├── ScrollTrigger.min.js
│       ├── SplitText.min.js
│       ├── jquery-3.5.1.min.js
│       └── webflow.*.js
└── README.md
```

## 🛠️ Getting Started

To run locally, simply serve the root directory using any local server or open `index.html` directly in your browser:

```bash
# Using Python
python -m http.server 8000

# Using Node.js (npx serve)
npx serve .
```
