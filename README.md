# Leon — Modern Web Design & Development Agency Template

A responsive one-page landing page built with semantic HTML5 and pure CSS3, with no framework and no build step. The template is called **Leon**; this repository is named `Landing`.

**Live demo:** [elzero-landing-page.vercel.app](https://elzero-landing-page.vercel.app/)

![Leon preview](./images/Screenshot.png)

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

## Credits

Built as part of my frontend learning journey, following a design from [Elzero Web School](https://elzero.org/). The implementation and styling are my own.
