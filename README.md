# CSS Embossed Loader Animations

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/css-embossed-loader-animations/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

A responsive, standalone recreation of the uploaded 19.53-second screen recording.

## Five loaders in the video

1. **Rotating Ring** — 82px circular ring, 9px border, cyan/blue highlights, inset embossed shadows, 1-second linear spin.
2. **Pulsing Dot / Pulsing Dots** — five 17px blue dots with staggered delays of `.12s`, `.24s`, `.36s`, `.48s`; scale pulses from `.72` to `1.55`.
3. **Square Spinner** — 67px rounded gradient square, embossed inset shadows, 1.6-second `squareSpin` animation between rotated/scaled states.
4. **Dots Wave / Wave Bars** — seven blue gradient bars, staggered by `.1s`; scaleY changes from `.45` to `1.65`.
5. **Circular Segments** — four rounded gradient segments positioned around an 82px square and rotated with a 1.4-second linear spin.

## CSS source visible in the recording

The page includes the CSS for all five loaders, including the visible selectors, dimensions, gradient colors, embossed shadows, animation delays, and keyframes. A few tiny color-stop characters in the screen recording are difficult to distinguish at the recording's resolution; those gradient tail colors are reconstructed to match the visible blue/cyan/purple appearance. The main legible values and animation timings have been retained.

## Run locally

1. Extract the ZIP.
2. Open `index.html` in Chrome, Firefox, Safari, or Edge.
3. All five CSS loaders start automatically.

No JavaScript library, npm installation, external asset, or server is required.

## Files

- `index.html` — five loader previews and their CSS snippets
- `style.css` — full dark/neumorphic styling and keyframe animations
- `README.md` — extracted values and run instructions

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
