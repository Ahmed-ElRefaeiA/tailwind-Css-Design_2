# 💳 LightCode: Finance App Landing Page
 
A modern, fully responsive landing page for a fictional banking and personal-finance app, built with **HTML** and **Tailwind CSS** and a little vanilla JavaScript. The project focuses on custom Tailwind theming, reusable component classes, and interactive UI details.
 
**[🚀 Live Demo]( https://ahmed-elrefaeia.github.io/tailwind-Css-Design_2/)**
 
<img width="1349" height="678" alt="LightCode landing page screenshot" src="https://github.com/user-attachments/assets/f59506fb-e1d5-478f-9320-a5f364ee08b1" />
 
---
 
## ✨ Features
 
- **Complete landing page:** hero, features, saving money, how it works, testimonials, pricing, blog, app download, contact and footer
- **Sticky navbar:** gets a solid background and border once you scroll
- **Active link highlighting:** the navigation highlights the section you are currently viewing (scroll-spy)
- **Mobile menu:** a hamburger menu that opens and closes with an icon change
- **Interactive testimonials:** click a client photo to switch the review, with a smooth slide-up animation
- **Pricing toggle:** a Monthly/Yearly switch that flips the three pricing cards with a 3D rotation effect
- **Decorative blur blobs:** soft gradient shapes behind the sections for depth
- **Download section:** App Store and Google Play badges
- **Contact form and newsletter input:** UI components ready to be connected to a backend
- **Responsive design:** mobile-first layouts using Tailwind's `md`, `lg` and `xl` breakpoints
 
## 🛠️ Built With
 
- **HTML5:** semantic page structure
- **[Tailwind CSS 3](https://tailwindcss.com/):** utility-first styling with a custom configuration
- **JavaScript (vanilla):** navbar behavior, mobile menu, testimonials and pricing toggle
- **[Font Awesome 6](https://fontawesome.com/):** icons
 
## 🎨 Custom Tailwind Setup
 
The project extends Tailwind with a custom color palette, a centered container, a custom plugin for 3D flip utilities, and reusable component classes.
 
**Colors** (`tailwind.config.js`):
 
| Name | Value |
| --- | --- |
| `color-primary` | `#01051e` |
| `color-primary-light` | `#020726` |
| `color-primary-dark` | `#010417` |
| `color-secondary` | `#ff7d3b` |
| `color-blob` | `#A427DF` |
 
**Custom plugin:** adds `.rotate-y-180` and `.-rotate-y-180` utilities for the card flip.
 
**Reusable classes** (`input.css`): `.btn`, `.card_btn`, `.title`, `.blob1`, `.blob2`, plus the testimonial and card-flip styles.
 
## 📁 Project Structure
 
```text
tailwind-Css-Design_2/
├── index.html           # Page markup and JavaScript
├── input.css            # Tailwind directives and custom classes
├── tailwind.config.js   # Theme, colors and plugin
├── css/
│   └── main.css         # Compiled Tailwind CSS
└── img/                 # Hero, user, blog and app-store images
```
 
## 🚀 Getting Started
 
### Just view the page
 
```bash
# 1. Clone the repository
git clone https://github.com/Ahmed-ElRefaeiA/tailwind-Css-Design_2.git
 
# 2. Go into the project folder
cd tailwind-Css-Design_2
 
# 3. Open index.html in your browser
```
 
The compiled stylesheet is already included, so no build step is needed.
 
### Edit the styles
 
If you change Tailwind classes, rebuild the CSS. The project uses Tailwind v3.
 
```bash
# Install Tailwind CSS v3
npm install -D tailwindcss@3
 
# Rebuild and watch for changes
npx tailwindcss -i ./input.css -o ./css/main.css --watch
```
 
## 🤝 Contributing
 
Suggestions and improvements are welcome. Feel free to open an issue or submit a pull request.
 
## 👤 Author
 
**Ahmed ElRefaei**
 
- GitHub: [@Ahmed-ElRefaeiA](https://github.com/Ahmed-ElRefaeiA)
 
---
 
⭐ If you like this project, consider giving it a star!
 
