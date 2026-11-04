<div align="center">

# Calculate Me

### A small calculator in plain HTML, CSS and JavaScript

A practice project: a calculator with parentheses, backspace and a dark / light theme toggle, set on an animated SVG background.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Live on GitHub Pages](https://img.shields.io/badge/Live_on-GitHub_Pages-222222?logo=githubpages&logoColor=white)](https://eslamraafat1.github.io/Calculator/)

**[Live demo](https://eslamraafat1.github.io/Calculator/)** ·
**[Portfolio](https://new-portfolio-ashy-xi.vercel.app/)** ·
**[LinkedIn](https://www.linkedin.com/in/eslamraafat-dev/)** ·
**[Email](mailto:eslamraafat736@gmail.com)**

<br>

<img src="docs/screenshots/desktop.jpg" alt="Calculator in the dark theme on a desktop screen" width="100%">

</div>

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/mobile.jpg" alt="Calculator on an iPhone 13 viewport"></td>
    <td width="67%"><img src="docs/screenshots/desktop-light.jpg" alt="Calculator in the light theme with the expression (12+8)*3"></td>
  </tr>
  <tr>
    <td align="center"><sub>Mobile (iPhone 13)</sub></td>
    <td align="center"><sub>Light theme with an expression typed in</sub></td>
  </tr>
</table>

---

## Overview

A practice project from my 2023 front-end training. I built it to practise DOM events, simple state in vanilla JavaScript and CSS theming. The whole app is three files: `index.html`, `style.css` and `main.js`.

## Features

- **Basic arithmetic:** add, subtract, multiply and divide, with `(` and `)` for grouping.
- **Clear (`C`) and backspace (`<`).**
- **Empty check:** pressing `=` on an empty display shows "Empty!" for two seconds.
- **Dark / light theme:** the round toggle in the corner switches the calculator theme.
- **Animated background:** an inline SVG with floating shapes, animated with CSS keyframes.
- **Responsive:** the calculator scales to fill a phone screen.

> **Note:** the result is computed with JavaScript's `eval()` on the display text. That's fine for a learning project, but a real app should use a proper expression parser.

## Tech stack

| Area | Tools |
| --- | --- |
| Markup | HTML5 (button grid in a `<table>`) |
| Styling | CSS3, Google Fonts (Roboto, Ubuntu), keyframe animations |
| Logic | Vanilla JavaScript (ES6) |
| Hosting | GitHub Pages |

## Project structure

```
Calculator/
├── index.html   # layout, SVG background, button grid
├── style.css    # dark/light themes, layout, responsive rules
├── main.js      # button handling, evaluation, theme toggle
└── docs/screenshots/
```

## Getting started

There's no build step. Clone the repo and open `index.html`, or serve the folder:

```bash
git clone https://github.com/Eslamraafat1/Calculator.git
cd Calculator
npx serve .        # or just open index.html in a browser
```

## Deployment

Hosted on **GitHub Pages** from the `master` branch: <https://eslamraafat1.github.io/Calculator/>

---

## Author

**Eslam Raafat**, Front-End Developer (React · Next.js · TypeScript)

**[Portfolio](https://new-portfolio-ashy-xi.vercel.app/)** ·
**[LinkedIn](https://www.linkedin.com/in/eslamraafat-dev/)** ·
**[GitHub](https://github.com/Eslamraafat1)** ·
**[Email](mailto:eslamraafat736@gmail.com)**
