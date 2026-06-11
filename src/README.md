# Responsive Navbar Component - Usage Documentation

## Overview

This is a lightweight, responsive navigation bar component built with pure HTML and CSS, complemented by a minimal vanilla JavaScript snippet for mobile menu toggling. It provides a clean, modern navigation pattern that adapts seamlessly across desktop, tablet, and mobile viewports through CSS media query breakpoints.

---

## File Structure

```
src/
├── index.html   # Demo page with complete navbar markup
├── styles.css   # All navbar styles and responsive breakpoints
└── README.md    # This documentation file
```

---

## HTML Structure

The navbar follows a semantic HTML5 structure using the `<nav>` element with appropriate ARIA attributes for accessibility.

### Core Markup

```html
<nav class="navbar" role="navigation" aria-label="Main Navigation">
  <!-- Brand / Logo -->
  <a href="#" class="navbar-brand">
    <img src="logo.png" alt="Logo" />
    MyApp
  </a>

  <!-- Hamburger Toggle (mobile only) -->
  <button class="navbar-toggle" id="navbarToggle"
          aria-label="Toggle navigation menu" aria-expanded="false">
    <span class="bar"></span>
    <span class="bar"></span>
    <span class="bar"></span>
  </button>

  <!-- Navigation Links -->
  <ul class="navbar-menu" id="navbarMenu">
    <li><a href="#" class="active">Home</a></li>
    <li><a href="#">About</a></li>
    <li><a href="#">Contact</a></li>
    <li><a href="#" class="navbar-cta">Get Started</a></li>
  </ul>
</nav>

<!-- Mobile overlay backdrop -->
<div class="navbar-overlay" id="navbarOverlay"></div>
```

### Element Reference

| Element              | CSS Class          | Description                                        |
|----------------------|--------------------|----------------------------------------------------|
| `<nav>`              | `.navbar`          | Root container; uses flexbox layout and sticky positioning |
| `<a>`                | `.navbar-brand`    | Logo/brand area; supports text, images, or both    |
| `<button>`           | `.navbar-toggle`   | Hamburger icon button; hidden on desktop, shown on mobile |
| `<span>` (x3)        | `.bar`             | Individual bars of the hamburger icon              |
| `<ul>`               | `.navbar-menu`     | Navigation links container; horizontal on desktop, slide-in panel on mobile |
| `<li> > <a>`         | —                  | Individual navigation link                         |
| `<a>`                | `.active`          | Highlights the current page link                   |
| `<a>`                | `.navbar-cta`      | Styles a link as a call-to-action button           |
| `<ul>` (nested)      | `.navbar-dropdown` | Optional dropdown submenu                          |
| `<div>`              | `.navbar-overlay`  | Semi-transparent backdrop for mobile menu          |

---

## Dropdown Submenu

To add a dropdown submenu, nest a `<ul class="navbar-dropdown">` inside a menu `<li>`:

```html
<li>
  <a href="#">Products</a>
  <ul class="navbar-dropdown">
    <li><a href="#">Web Apps</a></li>
    <li><a href="#">Mobile Apps</a></li>
    <li><a href="#">API Services</a></li>
  </ul>
</li>
```

- **Desktop (> 768px):** Dropdown appears on hover.
- **Mobile (<= 768px):** Dropdown is hidden by default and can be toggled by adding the class `dropdown-open` to the parent `<li>`.

---

## CTA Button

To style a navigation link as a call-to-action button, add the `.navbar-cta` class:

```html
<li><a href="#" class="navbar-cta">Get Started</a></li>
```

This renders the link with a solid background color (`#6366f1`), white text, and rounded corners.

---

## Responsive Breakpoints

The component uses a **desktop-first** responsive strategy with three CSS media query breakpoints. Each breakpoint progressively adapts the navbar layout for smaller screens.

### Breakpoint Summary

| Breakpoint       | Max Width  | Layout Behavior                                        |
|------------------|------------|--------------------------------------------------------|
| Desktop          | > 1024px   | Full horizontal menu, hover dropdowns, standard spacing |
| Tablet           | <= 1024px  | Compact spacing, all items still visible horizontally  |
| Mobile           | <= 768px   | Hamburger menu, slide-in side panel, stacked links     |
| Small Mobile     | <= 480px   | Full-width slide-in panel, reduced brand font size     |

### Desktop (> 1024px)

- All navigation items are displayed horizontally in a row.
- Dropdowns appear on hover.
- Standard padding (`1.5rem` horizontal) and link spacing.
- The hamburger button is hidden.

### Tablet (max-width: 1024px)

```css
@media (max-width: 1024px) {
  .navbar { padding: 0 1rem; }
  .navbar-menu a { padding: 0.65rem 0.75rem; font-size: 0.9rem; }
}
```

- Horizontal padding is reduced from `1.5rem` to `1rem`.
- Link padding and font size are slightly smaller to conserve space.
- The menu remains fully horizontal; no items are hidden.

### Mobile (max-width: 768px)

```css
@media (max-width: 768px) {
  .navbar-toggle { display: flex; }
  .navbar-menu {
    position: fixed;
    right: -100%;
    width: 280px;
    height: 100vh;
    flex-direction: column;
    /* ... slide-in panel styles ... */
  }
  .navbar-menu.open { right: 0; }
}
```

Key changes:
- The **hamburger toggle button** becomes visible.
- The navigation menu transforms into a **slide-in side panel** (280px wide, fixed to the right).
- Links are stacked vertically for easy touch interaction.
- Dropdowns switch from hover-triggered to a nested layout.
- The `.open` class on `.navbar-menu` triggers the slide-in animation.
- A **backdrop overlay** (`.navbar-overlay`) appears behind the panel.

### Small Mobile (max-width: 480px)

```css
@media (max-width: 480px) {
  .navbar { padding: 0 0.75rem; }
  .navbar-brand { font-size: 1.1rem; }
  .navbar-menu { width: 100%; }
}
```

- The slide-in panel expands to **full screen width** for better usability on small devices.
- Brand font size is reduced slightly.
- Navbar padding is further reduced.

---

## JavaScript Integration

A small vanilla JS snippet is required to toggle the mobile menu. Add this at the end of your HTML `<body>`:

```html
<script>
  const toggle = document.getElementById("navbarToggle");
  const menu = document.getElementById("navbarMenu");
  const overlay = document.getElementById("navbarOverlay");

  toggle.addEventListener("click", function () {
    const isOpen = menu.classList.toggle("open");
    toggle.classList.toggle("active");
    overlay.classList.toggle("active");
    toggle.setAttribute("aria-expanded", isOpen);
    document.body.style.overflow = isOpen ? "hidden" : "";
  });

  overlay.addEventListener("click", function () {
    menu.classList.remove("open");
    toggle.classList.remove("active");
    overlay.classList.remove("active");
    toggle.setAttribute("aria-expanded", "false");
    document.body.style.overflow = "";
  });

  // Auto-close menu on link click (mobile)
  menu.querySelectorAll("a").forEach(function (link) {
    link.addEventListener("click", function () {
      if (window.innerWidth <= 768) {
        menu.classList.remove("open");
        toggle.classList.remove("active");
        overlay.classList.remove("active");
        toggle.setAttribute("aria-expanded", "false");
        document.body.style.overflow = "";
      }
    });
  });
</script>
```

### JavaScript API

| Action                  | How to Trigger                                         |
|-------------------------|--------------------------------------------------------|
| Open mobile menu        | Click the `.navbar-toggle` button                      |
| Close mobile menu       | Click the overlay, or click any menu link              |
| Animate hamburger icon  | Automatically toggles `.active` class on the button    |
| Prevent body scroll     | `document.body.style.overflow = "hidden"` when open    |

---

## Customization Guide

### Colors

All colors are defined as literal values in `styles.css`. Key color tokens:

| Token                  | Value       | Usage                          |
|------------------------|-------------|---------------------------------|
| Navbar background      | `#1a1a2e`   | Main navbar background          |
| Dropdown background    | `#16213e`   | Dropdown panel background       |
| Text color (inactive)  | `#c4c4ce`   | Default link text               |
| Text color (active)    | `#ffffff`   | Active/hovered link text        |
| Accent / CTA           | `#6366f1`   | CTA button and active highlight |
| Accent hover           | `#4f46e5`   | CTA button hover state          |

To customize, replace these hex values in `styles.css` with your brand colors.

### Spacing

- **Navbar height:** Controlled by link padding (default `0.75rem` vertical).
- **Link gap:** Controlled by `gap` on `.navbar-menu` (default `0.25rem`).
- **Horizontal padding:** Controlled by `padding` on `.navbar` (default `0 1.5rem`).

### Typography

The navbar inherits from the system font stack. To use a custom font:

```css
.navbar {
  font-family: "Your Custom Font", sans-serif;
}
```

---

## Accessibility

The component includes the following accessibility features:

- **Semantic HTML:** Uses `<nav>` with `role="navigation"` and `aria-label`.
- **ARIA attributes:** The toggle button uses `aria-expanded` to indicate menu state.
- **`aria-label`:** The hamburger button has a descriptive label for screen readers.
- **Focus states:** Links include `:focus` styles for keyboard navigation.
- **Body scroll lock:** Prevents background scrolling when the mobile menu is open.

---

## Browser Support

The component uses standard CSS features (Flexbox, media queries, CSS transitions) that are supported in all modern browsers:

- Chrome / Edge 80+
- Firefox 75+
- Safari 13+
- Mobile Safari / Chrome for Android

---

## Quick Start

1. Copy `styles.css` into your project's stylesheet directory.
2. Add the navbar HTML markup to your page (see [HTML Structure](#html-structure)).
3. Include the JavaScript snippet at the end of `<body>`.
4. Open `index.html` in a browser to see the live demo.
5. Customize colors, fonts, and spacing as needed (see [Customization Guide](#customization-guide)).
