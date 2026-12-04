# Farooq & Mehak — Wedding Invitation

Animated wedding invitation landing page (27–29 December 2026).

Flow: preloader → "Tap to open" seal over the palace doors → video plays with a follow-cam zoom on the couple → holds on the last frame → screen blurs, wind and rose petals sweep across → names, invitation line and dates fade in.

Below the hero: Bismillah & Surah Ar-Rum 30:21, the families' invitation, Mehndi, Barat, Walima, and a closing dua with enquiry numbers. Recitation of Surah Ar-Rum (from verse 20 to the end) starts as the doors open and dips slightly as guests scroll down; a button mutes it. Scroll animations use GSAP ScrollTrigger.

- `index.html` — the whole page (HTML/CSS/JS, no build step).
- `assets/bg/*-p.jpg` / `*-l.jpg` — section backgrounds (portrait for phones, landscape for wider screens).
- `assets/recitation.m4a` — Surah Ar-Rum recitation trimmed to verses 20–60.
- `assets/hero.mp4` — the hero video (faststart for quick streaming); `assets/first.jpg`, `assets/last.jpg` — poster and end frames.
- Fonts (Google Fonts) and GSAP (jsDelivr) load from CDNs, so the page needs an internet connection.

The earlier 3D envelope version is in this repo's git history (commit e53d87f).

To publish: Settings → Pages → Deploy from branch → `main` / root.
