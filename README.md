<<<<<<< HEAD
# X (Twitter) Clone — Tailwind CSS

A responsive front-end clone of the X (formerly Twitter) home page, built with plain HTML and styled entirely with Tailwind CSS. The project recreates the familiar three-column layout — sidebar navigation, main feed, and trends panel — with a dark theme that closely mirrors the real X UI.

## Preview

The app renders the X home page with:
- Left **sidebar** with the X logo, navigation links (Home, Explore, Notifications, Grok, Lists, Bookmarks, Communities, Premium, Profile, More), a Post button, and the user profile card.
- Center **feed** with a sticky "For You / Following" tab bar, a "What is happening?!" composer, and several sample posts (Elon Musk, SpaceX, meme posts) each with reply/retweet/like/view icons.
- Right **panel** with a search bar, a "What's Happening" trending section, and a "Who To Follow" suggestions list, plus footer links.

## Tech Stack

- **HTML5** — semantic markup for the page structure.
- **Tailwind CSS v3.4** — utility-first styling, compiled from `css/input.css` to `css/output.css`.
- **Material Symbols (Outlined)** — icons loaded from Google Fonts.
- **Vite** — lightweight dev server for local preview.

## Project Structure

```
X clone using Tailwindcss/
├── css/
│   ├── input.css        # Tailwind directives (base, components, utilities)
│   └── output.css       # Generated Tailwind build output
├── index.html           # Main page markup
├── package.json         # Scripts & dependencies
├── tailwind.config.js   # Tailwind configuration
└── README.md
```

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Build Tailwind CSS (watch mode)

```bash
npm run build
```

This compiles `css/input.css` into `css/output.css` and watches for changes.

### 3. Start the dev server

In another terminal:

```bash
npm run dev
```

Vite will start a local server (default `http://localhost:5173`) serving `index.html`.

## Features

- Fully **responsive** layout — collapses sidebar to icons-only on smaller screens and hides the right panel on mobile (`md:` breakpoints).
- Dark-themed UI matching X's signature look (`bg-black text-white`).
- Hover effects on nav items, post action icons, and follow buttons.
- Sticky sidebar, top tab bar, and right panel cards for an authentic feel.
- Reusable post-card pattern showing avatar, name, handle, content, optional image, and engagement icons.

## Notes

- This is a **UI-only clone** — there is no back-end, authentication, or live data. All posts, trends, and suggestions are static placeholders.
- The favicon and avatar images are loaded directly from `pbs.twimg.com` / `abs.twimg.com`, so an internet connection is required for them to show.

## Author

**Priyanshu Jha**

## License

ISC
=======
# Projects
>>>>>>> e3127e51364350a3b9d2d5c76589160a5750ec61
