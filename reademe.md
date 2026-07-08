# 🍿 Popcorn List

A sleek, dark-themed movie watchlist app inspired by streaming platforms like Netflix. Browse curated movie recommendations and add your own picks to a personal list.

## Features

- **Hero Section** — Eye-catching intro with a call-to-action button and a link to IMDb
- **Movie Recommendations** — A quick-glance list of must-watch movies with hover animations
- **Add Movie Form** — Simple form to submit your name and a movie you'd like to add
- **Responsive Layout** — Cards stack vertically on smaller screens (mobile-friendly)
- **Dark UI Theme** — Netflix-inspired color palette (black background, red accents, gold link highlights)

## Project Structure

```
popcorn-list/
├── index.html      # Main HTML structure
├── style.css       # Styling and layout
└── README.md       # Project documentation
```

## Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — Flexbox layout, custom properties, media queries, transitions

## Getting Started

1. Clone or download this repository
2. Open `index.html` directly in your browser — no build tools or dependencies required

```bash
git clone <repo-url>
cd popcorn-list
open index.html
```

## Design Highlights

| Element | Detail |
|---|---|
| Background | Deep near-black (`#0c0c0e`) for a cinematic feel |
| Accent Color | Netflix red gradient (`#e50914` → `#b80710`) |
| Cards | Rounded corners, subtle borders, soft dark surfaces |
| Typography | Arial/Helvetica with tight letter-spacing for a bold, modern look |

## Responsive Behavior

On screens narrower than `768px`, the two main content cards (**Movie Recommendations** and **Add your movie**) stack vertically instead of sitting side by side, ensuring a comfortable experience on mobile devices.

## Future Improvements

- [ ] Wire up the form to actually save submitted movies (JavaScript + local storage or a backend)
- [ ] Make "See Movies" button functional (link to a full movie list page)
- [ ] Add delete/edit functionality for the movie list
- [ ] Add form validation and success/error messages

## License

This project is open for personal and educational use. Feel free to customize and build on it.