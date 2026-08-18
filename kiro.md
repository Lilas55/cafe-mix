# KIRO MEMORY FILE — Cafe Mix Landing Page
> This file is the single source of truth for this project. Read it at the start of every session.

---

## Project Overview
- **Project**: Landing page for "Cafe Mix" — a beverage & food cafe
- **Type**: Static frontend only — HTML, CSS, JavaScript. No backend, no database.
- **Location**: Damascus, Syria — two branches: Al-Malki / Al-Shaalan (الشعلان) and Al-Mazzah (المزة)
- **Stack**: Vanilla HTML5, CSS3, JavaScript (ES6+)
- **Icons Library**: Phosphor Icons (phosphoricons.com) — chosen for flexibility, tree-shakable, and modern
- **Images**: All product/hero images are provided by the user and stored in `assets/images/`

---

## Visual Identity
- **Primary Colors**: Shades of Purple
  - `--color-primary`: `#6B21A8` (deep purple)
  - `--color-primary-light`: `#A855F7` (light purple)
  - `--color-primary-dark`: `#4C1D95` (dark purple)
  - `--color-accent`: `#C084FC` (lavender accent)
- **Neutral Colors**:
  - `--color-white`: `#FFFFFF`
  - `--color-off-white`: `#FAF8FF` (slightly purple-tinted off-white)
  - `--color-dark`: `#1A1A2E` (dark navy-purple)
  - `--color-gray`: `#6B7280`
- **Typography**: 
  - Headings: `Playfair Display` (Google Fonts)
  - Body: `Inter` (Google Fonts)
- **Feel**: Modern, inviting, premium cafe aesthetic

---

## Page Sections (in order)
1. **Navbar** — Island style (pill-shaped, floating). Hides upward on scroll, reappears on scroll up.
2. **Hero** — Full-screen, background image, CTA button, main headline
3. **About Us** — Short dummy description about the cafe, cozy aesthetic
4. **Products** — Card grid: image + title + description. NO cart/order buttons.
5. **Contact Us** — Two branches with phone numbers:
   - Shaalan branch: **0956611044**
   - Al-Mazzah branch: **0951611044**
6. **Footer** — Copyright + Instagram link + location

---

## Social & Contact Info
- **Instagram**: https://www.instagram.com/mix_coffee_shop?igsh=Nm52ajl1a21rZGVz
- **Location**: Syria, Damascus
- **Shaalan Phone**: 0956611044
- **Al-Mazzah Phone**: 0951611044

---

## File Structure
```
cafe mix/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
├── assets/
│   └── images/
│       ├── hero-bg.jpg
│       ├── product-1.jpg  (iced coffee + snacks — main brand shot)
│       ├── product-2.jpg  (pizza veggie)
│       ├── product-3.jpg  (matcha/green frappe)
│       ├── product-4.jpg  (waffle + hot drink)
│       ├── product-5.jpg  (pizza with cold cuts)
│       ├── product-6.jpg  (chocolate waffle — Live the Moment)
│       ├── product-7.jpg  (purple MIX cups flat lay)
│       ├── product-8.jpg  (pancakes + iced latte)
│       ├── product-9.jpg  (matcha + ice cream)
│       ├── product-10.jpg (chocolate waffle duplicate)
│       ├── product-11.jpg (mango splash drink)
│       ├── product-12.jpg (blue/teal splash drink)
│       ├── product-13.jpg (chocolate frappe splash)
│       ├── product-14.jpg (strawberry frappe splash)
│       ├── product-15.jpg (iced coffee overhead)
│       ├── product-16.jpg (berry smoothie + brownie)
│       ├── product-17.jpg (crepe with strawberries)
│       ├── product-18.jpg (crepe platter purple bg)
│       └── product-19.jpg (MIX cups good vibes)
├── kiro.md              ← THIS FILE (memory)
├── journal.md           ← Progress journal
└── .kiro/
    ├── steering/
    │   └── project.md
    └── hooks/
        ├── start-session.json
        └── end-session.json
```

---

## Personas Active on This Project
1. **Professional Senior Frontend Developer** — Writes clean, semantic, performant code
2. **E2E Tester (Responsive)** — Tests all breakpoints: 320px mobile → 480px → 768px tablet → 1024px laptop → 1280px → 1440px → 1920px+ ultrawide
3. **Judge** — Ensures work stays in scope, nothing added outside the brief, nothing missed

---

## Responsive Breakpoints (E2E Tester Checklist)
| Breakpoint | Label |
|---|---|
| 320px | Small mobile |
| 480px | Mobile |
| 768px | Tablet |
| 1024px | Small laptop |
| 1280px | Laptop |
| 1440px | Large laptop / desktop |
| 1920px+ | Ultrawide |

---

## Key Decisions & Rules
- NO backend, NO database, NO ordering/cart functionality
- Island navbar uses `transform: translateY(-150%)` on scroll down, reverses on scroll up
- Phosphor Icons via CDN script tag
- Product images: user-provided, referenced via relative paths
- Hero uses the most visually striking brand image as background
- About section uses dummy copy consistent with cafe's brand voice ("Good Coffee. Good Mood. Perfect Mix.")
- Footer includes Instagram icon linking to the real Instagram page
- All code in a single-page layout (index.html)

---

## Session History
| Date | Summary |
|---|---|
| 2026-08-17 | Project initialized. All files scaffolded. Landing page built. |
