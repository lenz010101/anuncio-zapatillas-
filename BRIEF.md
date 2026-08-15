---
workflow: general-video
flow: automation
storyboard: no
message: "El asfalto no perdona, pero tú tampoco te detienes"
destination: instagram-feed
aspect: 1080x1920
language: es
length: 24.5s
---

## Intent

Spot publicitario de zapatillas. El footage base (1.mp4, 24.47s, 1080x1920 vertical) ya trae su audio (música/mezcla) y se conserva tal cual. Se le añade motion graphics a nivel de After Effects: una zapatilla vectorial animada de apertura, kinetic type de impacto con el slogan, hits con shake/flash/speed lines, y cierre con lockup del slogan.

## Assets

- assets/video.mp4 — footage base vertical 1080x1920 (origen: capcut cache MotionBlurCache/1.mp4). Se reproduce a pantalla completa con su audio original durante toda la pieza.

## Customizations

- Zapatilla de apertura dibujada en código (SVG vectorial), con entrada drop+landing, squash y stretch, anillos de impacto y speed lines.
- Kinetic type del slogan: intro "EL ASFALTO / NO PERDONA", hits en el cuerpo "PERO TÚ / TAMPOCO / TE DETIENES." y lockup final de 4 líneas.
- HUD mono en las esquinas superiores durante el cuerpo.
- Flashes y shakes en los hits de impacto.
- Paleta: #0a0d12 fondo, #f2efe6 hueso, #d6ff3f volt, #ff3d6e hot pink. Fuentes: Archivo Black (display) + JetBrains Mono (labels).

## Notes

- Render exclusivamente en la nube (GitHub Actions); nunca render local.
- El audio del video original se mantiene; no se reemplaza por el mp3 del slogan.
- No se pueden transcribir los timings de voz (whisper no instalado); los beats del kinetic type se distribuyen por la estructura del slogan sobre la duración total.
