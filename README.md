# Modern React + Vite + TypeScript Website

A stunning, fully responsive website built with React, Vite, and TypeScript featuring beautiful animations, glassmorphism effects, and modern design patterns.

## ✨ Features

- ⚡ **Lightning Fast** - Built with Vite for instant hot module replacement
- 📱 **Fully Responsive** - Perfect on all devices from mobile to desktop
- 🎨 **Modern Design** - Glassmorphism, gradients, and smooth animations
- 🔒 **Type Safe** - Full TypeScript support
- 🚀 **Production Ready** - Optimized build process

## 🏗️ Project Structure

```
react-vite-website/
├── src/
│   ├── components/
│   │   ├── Header.tsx       # Navigation header with mobile menu
│   │   ├── Header.css
│   │   ├── Hero.tsx         # Hero section with interactive elements
│   │   ├── Hero.css
│   │   ├── Features.tsx     # Features grid with hover effects
│   │   ├── Features.css
│   │   ├── Footer.tsx       # Footer with links and newsletter
│   │   └── Footer.css
│   ├── App.tsx              # Main application component
│   ├── App.css
│   ├── main.tsx             # Application entry point
│   └── index.css            # Global styles and design tokens
├── index.html
├── package.json
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn

### Installation

1. Navigate to the project directory:
```bash
cd C:\Users\manda\.gemini\antigravity\scratch\react-vite-website
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

### Build for Production

```bash
npm run build
```

The optimized production build will be in the `dist` folder.

### Preview Production Build

```bash
npm run preview
```

## 🎨 Design System

### Color Palette
- **Primary Gradient**: Purple to violet (#667eea → #764ba2)
- **Secondary Gradient**: Pink to red (#f093fb → #f5576c)
- **Accent Gradient**: Blue to cyan (#4facfe → #00f2fe)
- **Dark Background**: #0f0f23
- **Dark Card**: #1a1a2e

### Typography
- **Primary Font**: Inter (sans-serif)
- **Headings**: Outfit (sans-serif)

### Animations
- Fade in up
- Float
- Pulse
- Shimmer
- Rotate

## 📱 Mobile Responsive

The website is fully responsive with breakpoints at:
- **Desktop**: 969px and above
- **Tablet**: 768px - 968px
- **Mobile**: 480px - 767px
- **Small Mobile**: Below 480px

## 🎯 Components

### Header
- Fixed navigation with scroll effect
- Glassmorphism background on scroll
- Mobile hamburger menu
- Smooth animations

### Hero Section
- Eye-catching title with gradient text
- Interactive buttons with hover effects
- Dynamic stats counter
- Floating cards with animations

### Features Section
- Grid layout (responsive)
- Hover effects with glows
- Icon-based feature cards
- Smooth transitions

### Footer
- Multi-column layout
- Social media links
- Newsletter signup form
- Responsive grid

## 🛠️ Technologies

- **React 18** - UI library
- **TypeScript** - Type safety
- **Vite 5** - Build tool
- **CSS3** - Styling with modern features
- **Google Fonts** - Inter & Outfit fonts

## 📝 Notes

This is a manually created project structure. All code is written without using command-line scaffolding tools, giving you full control over every file and configuration.

## 🎨 Customization

You can customize the design by modifying CSS variables in `src/index.css`:

```css
:root {
  --primary-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  --secondary-gradient: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  --accent-gradient: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
  /* ... more variables */
}
```

## 📄 License

This project is open source and available for personal and commercial use.

---

**Built with ❤️ using React, Vite, and TypeScript**
