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

- **Responsive:** adapts across mobile, tablet and desktop, including the header menu, which is a real button driven by `aria-expanded` and works from the keyboard.
- **Semantic and accessible:** semantic sectioning elements, alt text on every image, and `lang`/viewport metadata.
- **Modern CSS:** custom properties, Flexbox and CSS Grid, `clamp()` for fluid typography, media queries, transitions and keyframe animations.
- **SEO basics:** meta description and keywords.

## Accessibility

Checked with axe-core, a keyboard-only pass and a screen-size pass at 375 / 768 / 1024 px.

- **Keyboard:** the mobile menu is a real `<button>` with `aria-expanded` and `aria-controls`, opens with Enter or Space and closes on Escape; `:focus-visible` mirrors the hover styling; a skip link jumps past the header.
- **Names:** the three icon-only social links have `aria-label`.
- **Contrast:** the two grey text tokens were 4.35 and 4.47 against white, both just under AA, and are `#6b6b6b` now.

Known limitations, left alone on purpose: the oversized section headings are decorative colour-on-white by design and sit below AA, and there is no RTL support (the layout uses physical left/right values).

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
