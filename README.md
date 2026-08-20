# Color Palette Picker

A simple interactive tool that lets you pick a color from a palette and apply it to SVG shapes. Built with vanilla JavaScript, jQuery, and localStorage for persistence.

## Demo

![Color Palette Picker Screenshot]
<img width="479" height="395" alt="Screenshot_21" src="https://github.com/user-attachments/assets/4534db0a-2895-414e-97c9-32d4c9ae828c" />

## Features

- 🎨 Click a shape (rectangle or circle) to open the color palette
- 🖱️ Select a color from the palette to apply it to the chosen shape
- 💾 Colors are cached in `localStorage` after the first load, so the palette loads instantly on repeat visits
- ✨ Smooth fade in/out animation for the palette (via jQuery)
- 🔲 Visual highlight on the currently selected color box

## How It Works

1. The color list is fetched from `renkler.json` on first load and cached in `localStorage`
2. Clicking the rectangle or circle marks it as the "selected shape"
3. The color palette fades in — clicking a color box:
   - Applies that color as the `fill` of the selected shape
   - Displays the color code in the read-only input field
   - Highlights the chosen color box
   - Fades the palette back out

## Tech Stack

- HTML5 & CSS3 (CSS Grid for the palette layout)
- Vanilla JavaScript (DOM manipulation, `localStorage`, `fetch`)
- [jQuery 3.7.1](https://jquery.com/) (for fade animations)
- SVG for the interactive shapes

## Getting Started

No build steps or dependencies to install — it's a static page.

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   ```
2. Make sure `renkler.json` (a JSON array of color hex codes, e.g. `["#ff0000", "#00ff00", ...]`) is in the same folder
3. Open `index.html` in your browser — that's it!

## Project Structure

```
.
├── index.html      # Main page (shapes, palette, and logic)
├── renkler.json    # List of available colors
└── README.md
```

## Possible Improvements

- [ ] Add color picker/custom color input
- [ ] Support more shapes
- [ ] Add a "reset colors" button
- [ ] Make the palette responsive for mobile

## License

This project is open source and available under the [MIT License](LICENSE).
