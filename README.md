A collection of testimonial cards.

## 🎯 Project Goals
The main focus of this project was to master how elements are placed on a page using modern CSS techniques:
- **Flexbox Architecture:** Organizing cards into a specific 2-1-1 row structure.
- **Relative & Absolute Positioning:** Creating custom UI elements like speech bubble pointers.
- **Alignment Logic:** Centering diverse elements (icons, text, and varying image sizes) along a shared axis.

## 🛠️ Implementation Details

### Row 1: The Classic Testimonials
- **Card A (Bubble):** Utilizes pseudo-elements (`::after`) with absolute positioning to create a speech bubble effect.
- **Card B (Minimal):** Focuses on internal padding and flex-spacing to create a clean, professional look.

### Row 2: Media Integration
- **Featured Layout:** Combines a large profile image with a dark-themed card.
- **Alignment:** Ensures the image and the content card maintain equal height for a symmetrical look.

### Row 3: The Carousel Component
- **Vertical Centering:** Uses `align-items: center` to keep navigation arrows perfectly level with the middle of the avatars.
- **Visual Depth:** Implements `opacity` and scale shifts to highlight the "active" user in the center.


## 💻 Tech Stack
- **HTML5:** Semantic markup (using `<cite>` and structured `<div>` containers).
- **CSS3:** Flexbox, Pseudo-elements, Transitions.
- **Typography:** Inter Font family for a modern aesthetic.
- **Icons:** FontAwesome integration.

## Roadmap link
https://roadmap.sh/projects/testimonial-cards