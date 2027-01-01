# 🎨 CSS Animation Pack

Four self-contained, animated HTML pages built with plain **HTML, CSS and a little vanilla JavaScript** — three "call to action" banners for a programming studio and one multilingual "site under development" page. No build step, no framework: open a file in the browser and it runs.

![Programming CTA 1 — desktop](screenshots/animation-1-desktop.webp)

## ✨ What's inside

| File | What it is | Main effects |
|---|---|---|
| [`animation-1.html`](animation-1.html) | **Programming CTA 1** — rounded dark card, Poppins font | Drifting radial glows, 15 floating Font Awesome tech icons, scrolling binary text, particles, circuit lines, pop-in text, shine sweep on the buttons, bouncing button icons, 3D tilt that follows the mouse |
| [`animation-2.html`](animation-2.html) | **Programming CTA 2** — 200 px full-width "terminal" strip, Orbitron + Roboto Mono | Falling binary "matrix" streams (re-spawned on `animationend`), scan line, corner brackets, pulsing icons, cursor-following glow on the buttons |
| [`animation-3.html`](animation-3.html) | **Programming CTA 3** — the strip from CTA 2 with more going on | Everything from CTA 2 plus 31 floating tech icons, each with its own randomly generated `@keyframes` path, and particles spawned under the cursor on the buttons |
| [`animation-4.html`](animation-4.html) | **"Website under development" page** for iqbolshoh.uz | Fade/flip-in entrance, live countdown to the start of next month with a progress bar for the current month, animated background glows and particles, hover effects on cards and social links; English / Uzbek / Russian / Tajik switcher saved in `localStorage`; follows the system light/dark colour scheme |

Each CTA has a phone button (`tel:` link) and a Telegram "Free Consultation" button. Replace the texts and links with your own before using them.

## 📸 Screenshots

Taken in headless Chrome: desktop at 1280×800, mobile at 390×844 (2× pixel ratio). The CTA shots are cropped to the banner itself.

### Programming CTA 1

![CTA 1 desktop](screenshots/animation-1-desktop.webp)

<img src="screenshots/animation-1-mobile.webp" alt="CTA 1 mobile" width="320">

### Programming CTA 2

![CTA 2 desktop](screenshots/animation-2-desktop.webp)

<img src="screenshots/animation-2-mobile.webp" alt="CTA 2 mobile" width="390">

### Programming CTA 3

![CTA 3 desktop](screenshots/animation-3-desktop.webp)

<img src="screenshots/animation-3-mobile.webp" alt="CTA 3 mobile" width="390">

### "Website under development" page

| Light | Dark |
|---|---|
| ![Page 4 light](screenshots/animation-4-desktop.webp) | ![Page 4 dark](screenshots/animation-4-desktop-dark.webp) |

<img src="screenshots/animation-4-mobile.webp" alt="Page 4 mobile" width="320">

## 🚀 Usage

```bash
git clone https://github.com/Iqbolshoh/css-animation-pack.git
cd css-animation-pack
```

Open any `animation-*.html` file directly in a browser, or serve the folder so the fonts load the same way they will in production:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/animation-1.html
```

To reuse a banner, copy its `<style>` block, its markup and its `<script>` into your page. Every file keeps its CSS and JS inline, so there is nothing else to copy.

### External resources

All pages load two things from a CDN, so an internet connection is needed for the full look:

- [Font Awesome 6.4.0](https://fontawesome.com/) (icons) from cdnjs
- Google Fonts — Poppins (pages 1 and 4), Orbitron + Roboto Mono (pages 2 and 3)

## 🛠️ Built with

- HTML5
- CSS3 — `@keyframes`, custom properties, gradients, `backdrop-filter`, `prefers-color-scheme`
- Vanilla JavaScript — DOM generation of particles/streams, `requestAnimationFrame` countdown, `localStorage`

## 📁 Project structure

```
css-animation-pack/
├── animation-1.html   # Programming CTA 1
├── animation-2.html   # Programming CTA 2
├── animation-3.html   # Programming CTA 3
├── animation-4.html   # "Website under development" page
├── screenshots/       # README images (WebP)
├── .gitignore
├── LICENSE
└── README.md
```

## 📜 License

[MIT](LICENSE) © 2026 Iqbolshoh Ilhomjonov

## 📬 Connect with Me

💬 I love meeting new people and talking about tech, business and creative ideas. You can reach me on any of these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
