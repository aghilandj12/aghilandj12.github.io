# Aghilan DJ · Portfolio

An interactive 3D portfolio. A Willys jeep assembles itself in a white showroom as you scroll, then drives out onto a winding Tamil Nadu village road: past paddy fields, a village street, a blockchain "ledger lane", the Himalayas and a temple town. Each stretch of road shows one part of my work: business analysis, Flutter apps, blockchain and web development.

**Live site: https://aghilandj12.github.io**

## Things to try

- Scroll to assemble the jeep and travel through each location.
- Press **Start driving** (or any arrow key) to take the wheel. Every item on my resume is a stop along the road: press **E** to pull over and read it, or **J** to open the full logbook.
- Try the Flutter hot-reload demo, mine a real SHA-256 block in the browser, or explore the sample sales dashboard at the tea stall.
- Horn, sound, rain, time of day and paint colours are in the controls at the bottom.

## Built with

- [three.js](https://threejs.org) 0.160 for the 3D scene
- [GSAP](https://gsap.com) 3.12 with ScrollTrigger, and [Lenis](https://lenis.darkroom.engineering) for scroll animation and smooth scrolling
- [Chart.js](https://www.chartjs.org) 4.4 for the dashboard
- Plain HTML, CSS and JavaScript in a single file, with no build step

## Run it locally

Open `index.html` in a browser. Opened as a local file, the page streams its textures and models from Poly Haven; served from a web server, it uses the copies in `assets/`.

## Credits

Textures and the shrub and rock models are from [Poly Haven](https://polyhaven.com) (CC0). The jeep, the village scenery and all animations are built in code.
