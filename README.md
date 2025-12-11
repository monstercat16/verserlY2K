# Y2K Zone - Minimalistic Neon Website

A pure HTML, CSS, and JavaScript Y2K-inspired website with black color scheme and neon accents.

## Features

- **Pure HTML/CSS/JS** - No frameworks or build tools required
- **Minimalistic Design** - Clean, focused layout with bold neon accents
- **Black Color Scheme** - Dark background with vibrant neon colors (pink, cyan, lime, purple)
- **Two Pages** - Home page with hero and features, Gallery page with design showcase
- **Responsive Design** - Works on desktop, tablet, and mobile devices
- **Smooth Animations** - Fade-in effects, hover interactions, and scroll animations
- **No Dependencies** - Everything runs locally without internet connection (except Google Fonts)

## Color Palette

- **Background**: #000000 (Black)
- **Neon Pink**: #FF1493
- **Electric Cyan**: #00FFFF
- **Lime Green**: #00FF00
- **Purple**: #9D00FF
- **Text**: #E8E8FF (Light)
- **Text Muted**: #A0A0C0 (Gray)

## File Structure

```
y2k-standalone/
├── index.html          # Main HTML file
├── css/
│   └── style.css       # All styles
├── js/
│   └── script.js       # Navigation & interactions
├── images/             # Image folder (for gallery)
└── README.md           # This file
```

## How to Run

### Option 1: Double-click the HTML file
Simply double-click `index.html` to open it in your default browser.

### Option 2: Use a local server (recommended)

**Python 3:**
```bash
cd y2k-standalone
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

**Python 2:**
```bash
cd y2k-standalone
python -m SimpleHTTPServer 8000
```

**Node.js (with http-server):**
```bash
npm install -g http-server
cd y2k-standalone
http-server
```

**PHP:**
```bash
cd y2k-standalone
php -S localhost:8000
```

## Customization

### Change Colors
Edit `css/style.css` and modify the CSS variables at the top:
```css
:root {
  --neon-pink: #FF1493;
  --neon-cyan: #00FFFF;
  --neon-lime: #00FF00;
  /* ... etc */
}
```

### Add Gallery Images
Place your images in the `images/` folder and update the `src` attributes in `index.html`:
```html
<img src="images/your-image.jpg" alt="Description">
```

### Change Fonts
Update the Google Fonts link in `index.html` to use different fonts, then update the font-family in `css/style.css`.

### Modify Content
Edit the text, headings, and descriptions directly in `index.html`.

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Lightweight: ~15KB CSS, ~3KB JavaScript
- No external dependencies (except Google Fonts)
- Fast load times
- Optimized animations

## License

Free to use and modify for personal and commercial projects.

---

Enjoy your Y2K Zone! 🎮✨
