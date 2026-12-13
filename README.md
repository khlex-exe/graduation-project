# The Garage — Interactive Automotive Showcase

A multi-page, responsive automotive showcase web application built with vanilla HTML5, CSS3, and JavaScript, featuring interactive 3D vehicle models, looping video backgrounds, dynamic filtering, persistent favorites, and purchase/rental booking dialogs.

- **Live Demo:** https://khlex-exe.github.io/graduation-project/

## Key Features
- **Dynamic Catalog & Filtering:** 12-vehicle responsive CSS Grid catalog with live category filtering (`Coupe`, `Sports`, `SUV`, `Sedan`, `Supercar`, `Muscle`, `Luxury`, `Hatchback`, `Wagon`) and real-time count updates.
- **Persistent Favorites:** Save and filter favorite vehicles using browser `localStorage` with interactive modal quick-previews.
- **Dynamic Vehicle Detail Pages (`car-detail.html?car=<id>`):** URL-driven detail pages rendered from structured vehicle data (`car-data.js` & `render-car.js`) with `IntersectionObserver` scroll-reveal animations.
- **Interactive 3D Models & Video:** Embedded `<model-viewer>` 3D `.glb` vehicle previews with camera controls, auto-rotate, and AR support alongside vehicle showcase clips and a looping hero background video.
- **Purchase & Rental Flow:** Native HTML `<dialog>` booking modal with live date-range validation and automatic multi-day rental total calculation.

## Tech Stack
- **Frontend:** HTML5 · CSS3 (CSS Grid, Flexbox, Animations) · Vanilla JavaScript (ES6+, DOM, `localStorage`, `URLSearchParams`, `IntersectionObserver`)
- **3D & UI:** Google `<model-viewer>` · Bootstrap Icons · Google Fonts (`Oswald` & `Inter`)
- **Hosting:** GitHub Pages

## Project Structure
```text
├── index.html          # Main landing page (GitHub Pages entry)
├── project.html        # Main catalog page (linked from detail view)
├── project.css         # Catalog, modal, and responsive layout styles
├── project.js          # Category filtering, localStorage favorites, modal & mobile nav
├── car-detail.html     # Dynamic vehicle detail page template
├── car-detail.css      # Detail view, 3D viewer, and booking dialog styles
├── car-data.js         # Vehicle catalog dataset (specs, pricing, media, 3D models)
├── render-car.js       # Detail page renderer, scroll reveal, and buy/rent calculator
├── 3d/                 # Compressed .glb 3D vehicle models
├── pics/               # Vehicle photography
└── vids/               # Background loop and vehicle showcase videos
```
