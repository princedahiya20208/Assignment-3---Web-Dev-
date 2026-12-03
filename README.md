# Web Dev I Lab Assignment 3 — Responsive Personal Portfolio Website (CSS Advanced)

## Description
A mobile-first responsive one-page portfolio website combining Flexbox, CSS Grid, relative CSS units (`rem`, `em`, `%`, `vw`, `vh`), hover transitions/transforms, and `@keyframes` animations.

## Key Features
- **Flexbox:** Used in the sticky header/navigation bar and the Hero section (text on the left, profile photo on the right on tablet/desktop; stacked on mobile).
- **CSS Grid:** Used for the **My Skills** and **My Projects** card layouts.
- **Animations & Hover Effects:** Color-changing keyframe animation (`roleColorShift`) on the `"Full Stack Developer"` heading, `fadeSlideUp` entrance animation, and smooth lift/shadow hover effects on links, buttons, and cards.
- **Typography & Theme:** Uses Google Fonts (`Poppins`) with a consistent blue (`#0b53a6`) and coral (`#ff6b4a`) accent palette.

## Steps to View Responsive Behavior
1. Open `index.html` in Chrome, Edge, or Firefox.
2. Press `F12` (or `Ctrl + Shift + I`) to open Developer Tools and click the **Toggle Device Toolbar** icon (`Ctrl + Shift + M`).
3. Test the following breakpoints:
   - **Mobile (`< 768px` / `< 48rem`, e.g., `375px`):** Navigation wraps cleanly, Hero text stacks above the profile photo, and Skills and Projects grids display in a single column (`1fr`).
   - **Tablet (`768px – 1023px` / `48rem – 63.99rem`, e.g., `768px`):** Header aligns horizontally, Hero switches to a side-by-side row, and Skills and Projects grids display in 2 columns.
   - **Desktop (`>= 1024px` / `>= 64rem`, e.g., `1280px`):** Skills grid expands to 3 columns (`repeat(3, 1fr)`), Projects remain in a balanced 2-column grid, and the layout scales cleanly up to `72rem`.
