
# MathViz3D — Planning & Design Documentation

## Project Overview
A 3D math visualizer website for multivariable calculus students. Renders interactive 3D surfaces (paraboloids, tori, saddle surfaces, etc.) using Three.js + WebGL. Users can rotate, zoom, change parameters, and switch color schemes in real time.

---

## File Structure
```
mathviz3d/
├── index.html        ← Home page (hero, surface cards, features)
├── visualizer.html   ← Main interactive 3D visualizer
├── learn.html        ← Educational reference for each surface
├── style.css         ← Shared stylesheet (all pages link this)
└── README.md         ← This planning document
```

---

## Page-by-Page Plan

### 1. index.html — Home Page
- **Purpose:** Introduction, overview, CTA to visualizer
- **Features:** Three.js animated hero background, surface preview grid, how-to ordered list, CC-licensed image
- **Lists:** `<ul>` of all available surfaces, `<ol>` of how-to steps
- **Image:** Paraboloid from Wikimedia Commons (CC BY-SA 3.0)

### 2. visualizer.html — 3D Visualizer
- **Purpose:** Core interactive tool — render and explore surfaces
- **Features:** Surface dropdown, a/b/c sliders, color scheme swatches, wireframe toggle, auto-rotate, OrbitControls
- **Libraries:** Three.js r128 (CDN), OrbitControls (CDN)
- **Image:** Three.js logo with link (required img per page)

### 3. learn.html — Learn Page
- **Purpose:** Educational reference explaining the math behind each surface
- **Features:** Surface entries with CC images, quick reference table, scrollable tech list, external links
- **Lists:** `<ul>` of key concepts, `<ol>` rendering pipeline, `<ul>` in scrollable tech box

---

## Technologies & Languages Used

| Technology | Purpose |
|------------|---------|
| HTML5 | Page structure, semantic markup |
| CSS3 | Styling, animations, glassmorphism, responsive layout |
| JavaScript (ES6) | Interactivity, Three.js control, DOM manipulation |
| Three.js (r128) | WebGL 3D rendering, geometry, materials, lighting |
| OrbitControls | Mouse/touch camera interaction |
| WebGL | Hardware-accelerated GPU rendering (via Three.js) |
| Google Fonts | Inter typeface via CDN |

---

## Checklist Verification

| Requirement | How It's Met |
|-------------|-------------|
| `<title>` in `<head>` | ✅ All 3 pages have unique titles |
| `<ul>` and `<ol>` with `<li>` | ✅ Multiple on each page |
| RGB colour codes | ✅ style.css uses `rgb(...)` throughout |
| `<div>` for structure | ✅ Extensively used for all layout |
| At least 2 webpages | ✅ 3 webpages |
| CSS styling | ✅ style.css + page-specific `<style>` blocks |
| At least 1 image per page with alt text | ✅ All 3 pages have `<img>` with alt text |
| CC-licensed images with attribution | ✅ Wikimedia Commons, links in captions |
| Style using classes and IDs | ✅ `.card`, `.btn`, `#navbar`, `#hero`, etc. |
| Hyperlink to external website | ✅ Khan Academy, Three.js, Wolfram Alpha, etc. |
| Image URL using hyperlink anchor | ✅ Images wrapped in `<a href>` tags |
| 3+ linked webpages with easy navigation | ✅ Sticky nav on every page |
| style.css linked | ✅ `<link rel="stylesheet" href="style.css">` on all pages |
| CSS rule-sets for 3+ tags | ✅ `body`, `h1/h2`, `a`, `p`, `nav`, `ul/ol`, `code`, `select`, `input`, `footer` |
| Dropdown menu | ✅ Surface selector in visualizer |
| Dynamic buttons | ✅ Hover animations, active states |
| Scrollable text | ✅ `.scrollable-box` in learn.html |
| Animation | ✅ Three.js rotating surface + CSS scroll fade-ins + floating image |
| Changing colours | ✅ Color scheme selector (rainbow, ocean, fire, neon, gray) |
| Simple JS | ✅ Three.js, scroll observer, URL params, slider updates, nav toggle |
| Hyperlinks to images | ✅ All images wrapped in `<a>` |
| Good indentation | ✅ Consistent 4-space indentation throughout |
| No major bugs | ✅ NaN guards, finite checks, fallback images with `onerror` |

---

## Math Surfaces Included

### Explicit  z = f(x, y)
1. **Elliptic Paraboloid** — `z = x²/a² + y²/b²` — bowl shape, local minima
2. **Hyperbolic Paraboloid** — `z = x²/a² − y²/b²` — saddle surface
3. **Wavy Surface** — `z = sin(ax)·cos(by)` — trig wave pattern
4. **Sinc Surface** — `z = sin(r)/r` — radial ripples
5. **Cone** — `z = √(x²/a² + y²/b²)` — singularity at origin
6. **Monkey Saddle** — `z = x³ − 3xy²` — degenerate saddle, 3 valleys

### Parametric  [x,y,z] = f(u,v)
7. **Sphere** — standard parametric sphere
8. **Ellipsoid** — stretched sphere with 3 independent radii
9. **Torus** — donut shape, genus 1

---

## Design Decisions
- **Dark navy theme** — easier on eyes for extended math study; evokes a "space/science" feel
- **Height-based colors** — immediately communicates surface shape without needing contour lines
- **Control panel layout** — inspired by 3D software (Blender, Unity); puts tools where users expect
- **CDN-only** — no npm/Node.js needed; open index.html and it works
- **Fallback onerror on images** — gracefully handles any broken image URLs

---

## How to Run
1. Download the `mathviz3d/` folder
2. Open `index.html` in any modern browser (Chrome, Firefox, Edge, Safari)
3. No installation, no server needed
4. Requires internet connection for CDN libraries (Three.js, Google Fonts)

---

*MathViz3D — Grade 11 Computer Science Project*
