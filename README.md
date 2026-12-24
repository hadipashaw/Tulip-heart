# 🌷 Tulip Point-Lines — Heart Nebula Background

A fully self-contained, single-file interactive scene: three blooming tulips, a wilting flower, a bud, leaves, and stems built out of animated GPU point-particles and hair-line filaments, layered over a glowing heart nebula and deep-space ASCII field.

No build step, no dependencies, no external assets — just one `.html` file.
## 📸 Preview
![Preview](preview.png)

## 🔗 Live Preview

[Open Live Demo](https://hadipashaw.github.io/Tulip-heart/)

## ✨ Features

- **Point-line tulips** — three open tulips, a wilting bloom, a bud, five leaves, and curved stems constructed from shaded WebGL point clouds (`gl.POINTS`), fine connecting filaments (`gl.LINES`), and animated hair strokes.
- **Glowing heart nebula background** — a layered 2D Canvas engine (`BgEngine`) renders a pulsing heart nebula, bloom/blur passes, streaks, and deep-space ASCII stars behind the transparent WebGL scene.
- **Gentle organic motion** — vertex-shader flow fields animate the petals, hairs, and filaments continuously in real time.
- **Interactive camera parallax** — move your mouse/pointer to gently tilt and shift both the tulip scene and the background nebula.
- **Scroll to zoom** — mouse wheel / trackpad scroll smoothly zooms the camera in and out (clamped between `0.65×` and `1.90×`).
- **Pause / resume** — press `Space` to pause or resume the animation.
- **Zero dependencies** — pure HTML5 Canvas + raw WebGL; no Three.js, no libraries, no build tools.

## 🛠 Tech Stack

- HTML5 `<canvas>` + raw WebGL (hand-written GLSL vertex/fragment shaders)
- 2D Canvas background renderer (`BgEngine`) with ASCII ramp shading and bloom passes
- Vanilla JavaScript (ES6), no frameworks
- Deterministic PRNGs (Mersenne Twister `MT19937` for the background field and a seeded LCG for the tulip geometry)

## 🚀 Running Locally

No installation needed — it's a single static file.

```bash
# clone the repo
git clone <repository-url>
cd Tulip-heart

# open directly in a browser...
open "index.html"        # macOS
# ...or serve it (recommended — avoids some browser file:// restrictions)
python3 -m http.server 8000
# then visit http://localhost:8000/index.html
```

## 📁 Project

- `index.html` — complete standalone WebGL + Canvas 2D scene
- `README.md` — project documentation
- `LICENSE` — MIT License

## 📄 License

This project is licensed under the [MIT License](LICENSE).

## 🇮🇷 توضیحات (فارسی)

یک صحنه تعاملی و کاملاً مستقل در یک فایل HTML واحد: سه لاله شکوفا، یک گل در حال پژمرده شدن، یک غنچه، برگ‌ها و ساقه‌ها که با استفاده از ذرات نقطه‌ای و رشته‌های نازک گرافیکی (WebGL) ساخته شده‌اند و بر روی یک سحابی قلبی درخشان و میدان فضایی ASCII نمایش داده می‌شوند.

این پروژه بدون نیاز به هیچ‌گونه کتابخانه خارجی یا ابزار ساخت، مستقیماً در مرورگر اجرا می‌شود. با حرکت دادن موس می‌توانید زاویه دوربین را کمی تغییر دهید، با اسکرول زوم کنید و با فشردن کلید `Space` انیمیشن را متوقف یا ادامه دهید.
