# Leon — Modern Web Design & Development Agency Template

A responsive one-page landing page built with semantic HTML5 and pure CSS3, with no framework and no build step. The template is called **Leon**; this repository is named `Landing`.

**Live demo:** [elzero-landing-page.vercel.app](https://elzero-landing-page.vercel.app/)

![Leon preview](./images/Screenshot.png)

## Project Background

This project is based on the original HTML/CSS project provided by Elzero Web School as part of the course. I used the instructor's project as the starting point and independently modified the visual design and styling. This repository is presented as a course-based adaptation, not as an original project.

### What I practiced

- Semantic HTML5 page structure
- A CSS-only header mega menu
- Flexbox and CSS Grid layouts
- Fluid typography with `clamp()` and responsive media queries
- CSS transitions and keyframe animations

## Sections

Header with a CSS mega menu, Features, Services, Portfolio, About, Contact and footer.

## Features

- **Responsive:** adapts across mobile, tablet and desktop, including the header mega menu built with CSS only.
- **Semantic and accessible:** semantic sectioning elements, alt text on every image, and `lang`/viewport metadata.
- **Modern CSS:** custom properties, Flexbox and CSS Grid, `clamp()` for fluid typography, media queries, transitions and keyframe animations.
- **SEO basics:** meta description and keywords.

## Tech stack

HTML5 · CSS3 (custom properties, Flexbox, Grid, `clamp()`) · Font Awesome · Google Fonts (Work Sans)

## Run locally

No build step and no dependencies. Clone the repository and open `index.html`, or serve the folder:

```bash
git clone https://github.com/Sameh-Gad/Landing.git
cd Landing
python3 -m http.server 5500
```

Then open http://localhost:5500.

## Project structure

```text
Landing/
├── index.html
├── css/
│   ├── normalize.css   # reset
│   ├── all.min.css     # Font Awesome icons
│   └── leo.css         # main stylesheet
├── images/             # WebP imagery and preview screenshot
└── webfonts/           # Font Awesome font files
```
