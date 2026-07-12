# SpotifyWeb

A static, single-file visual clone of the **Spotify desktop app** UI, built with plain **HTML and CSS** (plus a small script for tab switching).

## Overview

SpotifyWeb recreates the look of Spotify's desktop interface: a window titlebar with search bar, a collapsible left sidebar with playlist thumbnails, a main content area with "Made For You" and "Jump back in" sections, a right-side panel, and a bottom playback bar. It's a pixel-styled UI mockup rather than a functioning music player — there is no audio playback, search, or backend.

## Tech Stack

- **HTML5** — single-page markup (`Spotify.html`)
- **CSS3** — all styling is embedded in a `<style>` block within the same file (no external stylesheet)
- **Vanilla JavaScript** — a small inline `<script>` block handling tab (`All` / `Music` / `Podcasts`) switching

## Features / UI Elements

- **Titlebar** — window controls, back/forward arrows, home button, search bar, notification/friends icons, user avatar
- **Sidebar** — "Liked Songs" tile plus a scrollable list of playlist/artist thumbnails (using placeholder images)
- **Main content**
  - Tab switcher (`All`, `Music`, `Podcasts`)
  - Quick-access grid of playlist/artist tiles (Liked Songs, artists like Eminem, Rihanna, Doja Cat, Lana Del Rey, Dua Lipa, Chappell Roan, etc.)
  - "Made For [user]" section with Daily Mix cards
  - "Jump back in" section with recently played cards, including a radio-style card and a decorative "IELTS" card
- **Right panel** — collapsible panel with a "Find something to play" prompt and search button
- **Player bar** — shuffle, previous, play/pause, next, and repeat controls, plus a volume slider (visual only, non-functional)

## Project Structure

```
SpotifyWeb/
└── Spotify.html   # Entire app: markup, embedded CSS, and inline JS
```

## Getting Started

No build step or server is required — it's a static, single HTML file.

1. **Clone the repository:**

   ```bash
   git clone https://github.com/Leyla-Agabalayeva/SpotifyWeb.git
   cd SpotifyWeb
   ```

2. **Open `Spotify.html` directly in a browser**, or serve it locally:

   ```bash
   npx serve .
   # or
   python3 -m http.server
   ```

3. Navigate to the served URL (e.g. `http://localhost:8000/Spotify.html`).

## Notes

- All playlist covers and artist images are placeholder images pulled from external sources (Pinterest, Spotify CDN) and are for demonstration purposes only.
- Only the top tabs (`All`/`Music`/`Podcasts`) are interactive; sidebar items, cards, and player controls are visual only and do not trigger playback or navigation.
- This is a UI clone built for front-end practice and is not affiliated with or endorsed by Spotify.

## Author

[Leyla Agabalayeva](https://github.com/Leyla-Agabalayeva)
