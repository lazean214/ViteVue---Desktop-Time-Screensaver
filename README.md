# ViteVue – Desktop Time Screensaver

A browser-based screensaver that fills the screen with a large live clock, the current date, and a rotating random quote. Clicking the expand icon in the top-right corner enters fullscreen and requests a screen wake lock so the display stays on.

## What the code does

- `Clock.vue` — displays local time as `HH:MM`, refreshed every second with `setInterval`; seconds are computed but not shown. The date (`Day, dd.mm.yyyy`) is rendered once on mount and is not refreshed, so it will be stale after midnight.
- `Quotes.vue` — fetches `https://api.quotable.io/random` on mount and every 60 seconds, renders `content` and `author`, and clears its interval on unmount. Failures are only logged to the console.
- `Controls.vue` — click target toggles `requestFullscreen()` / `exitFullscreen()` and requests/releases `navigator.wakeLock`; listens for `fullscreenchange` to track state. Errors are console-logged.
- `App.vue` — full-screen cyan-to-blue gradient (Tailwind) wrapping the clock; contains unused leftover `.logo` CSS from the Vue starter.
- Google Fonts (Oswald, Raleway) are loaded in `index.html`; starter `vite.svg`/`vue.svg` assets remain in the repo.

## Stack

Vue 3 (`^3.4.21`), Vite 5, `@vitejs/plugin-vue`, Tailwind CSS 3 with PostCSS + autoprefixer. Plain JavaScript (no TypeScript), no state management, no router, no tests.

## Layout

```
index.html               # app mount point, fonts, page title "Time & Qoutes"
src/main.js              # createApp(App).mount('#app')
src/App.vue              # gradient background + Clock
src/components/Clock.vue    # time and date
src/components/Controls.vue # fullscreen + wake lock toggle
src/components/Quotes.vue   # remote random quote
src/style.css            # Tailwind directives only
vite.config.js, tailwind.config.js, postcss.config.js
public/vite.svg, src/assets/vue.svg
```

## Requirements

Node.js with npm. Fullscreen and Wake Lock need a user gesture; wake lock generally requires a secure context (HTTPS/localhost) and a browser that implements the API.

## Setup and run

```bash
npm install
npm run dev      # local dev server (Vite default: http://localhost:5173)
npm run build    # production build to dist/
npm run preview  # preview the build
```

A live demo link was listed in the original README: https://screensaver-virid.vercel.app (it responded HTTP 200 during this audit).

## Limitations / housekeeping

- **`node_modules` is committed**: roughly 3,213 tracked files and about 12 MB of the repository, and there is no `.gitignore`. Remove it from tracking with `git rm -r --cached node_modules`, add `node_modules/` to a `.gitignore`, and commit. Because the files are in history, also consider rewriting history (e.g. `git filter-repo` or BFG) if repository size matters.
- Quotes depend entirely on the third-party Quotable API, which did not respond during this audit; there is no fallback text, so the quote area can be empty.
- The date is not updated after mount; there is no 12/24-hour setting, timezone option, or configurable quote source.
- No tests, linting, error UI, or documented browser-support matrix. Fullscreen/wake-lock failures are silently logged.
- Single-commit repository with no releases.
