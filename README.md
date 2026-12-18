# Amazon Homepage Clone

A static front-end clone of the Amazon homepage built with HTML5 and CSS3. This project recreates the layout and styling of Amazon's header, navigation bar, hero banner, product category cards, and multi-section footer.

## Features

- **Top Navigation Bar**: Includes the Amazon logo, delivery location indicator (`Deliver to India`), search bar with category selector (`All`) and focus/hover highlight, account sign-in section, returns & orders section, and shopping cart icon.
- **Secondary Panel**: Quick navigation strip with the `All` menu icon, category links (`Today's Deals`, `Customer Service`, `Registry`, `Gift Cards`, `Sell`), and electronics deals callout.
- **Hero Section**: Full-width promotional banner with an informational overlay message.
- **Product Category Grid**: Responsive Flexbox layout featuring 8 category cards:
  - Clothes
  - Health & personal care
  - Furniture
  - Electronics
  - Beauty picks
  - Pet Care
  - New arrivals in Toys
  - Discover fashion trends
- **Multi-Panel Footer**: Includes a "Back to Top" bar, link columns, centered brand logo, and legal/copyright footer.

## Tech Stack

- **HTML5** (`index.html`)
- **CSS3** (`style.css`) — Flexbox layout, hover states, and custom styling
- **Font Awesome 6.5.2** (loaded via CDN) — Icons for location, search, cart, and menu

## Project Structure

```text
.
├── index.html          # Main HTML structure
├── style.css           # Stylesheet for layout and components
├── amazon_logo.png     # Brand logo used in navbar and footer
├── hero_image.jpg      # Hero section background image
├── box1_image.jpg      # Category card 1 (Clothes)
├── box2_image.jpg      # Category card 2 (Health & personal care)
├── box3_image.jpg      # Category card 3 (Furniture)
├── box4_image.jpg      # Category card 4 (Electronics)
├── box5_image.jpg      # Category card 5 (Beauty picks)
├── box6_image.jpg      # Category card 6 (Pet Care)
├── box7_image.jpg      # Category card 7 (New arrivals in Toys)
├── box8_image.jpg      # Category card 8 (Discover fashion trends)
└── README.md           # Project documentation
```

## Getting Started

1. Clone the repository (replace the placeholder with your GitHub repository URL):
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. Navigate into the project folder:
   ```bash
   cd "<your-repo-name>"
   ```
3. Open `index.html` directly in your browser, or run it with a local development server (such as the **Live Server** extension in VS Code).

> **Note:** Font Awesome icons are loaded from `cdnjs.cloudflare.com`, so an internet connection is required for icons to render.

## Disclaimer

This is a static UI practice project created for educational purposes only. Search, links, and cart interactions are visual placeholders and not connected to a backend.
