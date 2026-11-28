# DESIGN HAUS — Scroll-controlled cinematic website

## Package contents
- `index.html` — responsive one-page site with a scroll-scrubbed video timeline.
- `assets/design-haus-scroll.mp4` — supplied 10-second Google Flow video, web-optimized.
- `assets/design-haus-poster.jpg` — opening-frame poster.

## Run locally
Open `index.html` through a local static server (recommended):
`python -m http.server 8000`
Then visit `http://localhost:8000`.

## Deploy to GitHub Pages
Copy `index.html` and the complete `assets/` folder into the repository root, preserving paths, then commit and push. The video must be hosted at `assets/design-haus-scroll.mp4` for scroll scrubbing to work.

## Interaction
The sticky cinematic stage maps vertical page scroll to the video's `currentTime`. Scrolling down advances the film, scrolling up reverses it, and stopping holds the current frame. The film is muted and does not autoplay independently.
