# Responsive Homepage

A fully responsive landing page for a "Game Dev" online course, built with plain HTML, CSS, and vanilla JavaScript. The design was implemented from a Figma file, translating the mockup into clean, semantic, production-ready code.

## ✨ Features

- **Hero section** with a gradient background, call-to-action button, and floating achievement cards ("Students Enrolled" and "Overall Rating")
- **Sticky navigation** that changes style on scroll
- **Mobile navigation menu** with an animated slide-in panel, toggled via a menu/close icon
- **Testimonials section** showcasing student reviews with styled quote cards
- **Courses section** highlighting available courses with duration badges
- **App download section** with App Store / Google Play buttons
- **Footer** with quick links, contact info, social icons, and a newsletter subscription form
- **Fully responsive layout** with breakpoints at `1100px`, `800px`, and `700px` for tablet and mobile devices

## 🛠️ Built With

- **HTML5** — semantic markup
- **CSS3** — custom properties (CSS variables), Flexbox, Grid, and media queries for responsiveness
- **JavaScript (Vanilla)** — scroll detection and mobile menu toggle
- **Google Fonts** — [Poppins](https://fonts.google.com/specimen/Poppins) & [Raleway](https://fonts.google.com/specimen/Raleway)

## 📁 Project Structure

```
├── index.html      # Main HTML markup
├── style.css       # Styles, variables, and responsive breakpoints
├── main.js         # Scroll behavior and mobile menu interactions
├── images/         # Icons and images used throughout the site
└── LICENSE          # MIT License
```

## 🎨 Design

This project is a pixel-faithful implementation of a Figma design, recreating the original layout, typography, spacing, and interactions in code.

## 🚀 Getting Started

Since this is a static site with no build tools or dependencies, you can run it locally with just a browser:

1. Clone the repository
   ```bash
   git clone <repo-url>
   ```
2. Open `index.html` directly in your browser, or serve it locally, e.g.:
   ```bash
   npx serve .
   ```

## 📱 Responsive Breakpoints

| Breakpoint | Behavior |
|---|---|
| `> 1100px` | Full desktop layout |
| `≤ 1100px` | Adjusted spacing, stacked hero section |
| `≤ 800px` | Mobile navigation menu replaces desktop nav |
| `≤ 700px` | Compact layout for small screens/phones |

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](./LICENSE) file for details.

## 👤 Author

Hossein Douzandeh
