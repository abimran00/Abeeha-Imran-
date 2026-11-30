# For my Mehh boy ✦

A complete, free, mobile-friendly 15-page birthday website. It is plain HTML, CSS, and JavaScript—no framework, build step, paid plan, analytics, external assets, or subscription required.

## Preview / download

Open `index.html` in a browser to preview it. To download the code, use GitHub's **Code → Download ZIP** menu, unzip it, and open `index.html`. You can also clone the repository. The website works offline once your media files are added.

## Add your own photos and videos

Put your files in the `media/` folder using these exact names. Keep the existing HTML paths, or edit the corresponding `src` in `index.html` if you prefer other names. The custom galaxy placeholders disappear automatically when a valid media file loads.

| File | Used on page |
| --- | ---: |
| `media/photo-1.jpg` | 3 — your favourite photo |
| `media/photo-2.jpg` | 5 — a friendship memory |
| `media/video-1.mp4` | 6 — first video |
| `media/video-2.mp4` | 10 — second video |
| `media/photo-3.jpg` | 9 — emotional photo |
| `media/photo-4.jpg` | 12 — heartfelt photo |
| `media/video-3.mp4` | 13 — third video |
| `media/video-4.mp4` | 14 — fourth video |
| `media/photo-5.jpg` | 15 — final birthday photo |

Create the `media` folder beside `index.html`. For best compatibility, use JPG photos and MP4 videos (H.264 video is widely supported). If your photos are PNG or WebP, either convert them to JPG or update the relevant image path in `index.html`.

## Included

- Exactly 15 story pages, with next/back controls, a progress bar, and keyboard arrow navigation
- Password gate (`Zaleeel`, capitalization doesn't matter)
- Five photo and four video placeholders spread through the story—not collected in one gallery
- Responsive layout, animated galaxy background, glowing text, and page transitions
- Optional synthesized ambient music (generated in the browser; no music file or service needed)
- Final birthday-letter surprise button

The password is a playful client-side gate, not security: anyone with the website files can inspect the HTML/JavaScript. To change it, find `zaleeel` in the password-check code in `index.html`.
