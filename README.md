# Portfolio - Luis Fernando Marin Gaviria

Developer homepage with retro desktop aesthetic. Inspired by classic OS GUIs with pixel art icons and window-style components.

## Features

**Drag-to-Trash Interaction**
- Drag project cards or proposals to the recycle bin to remove them from view
- Visual feedback when hovering over trash (shake/wobble animations)
- Supports both pixel-style and neon-style trash cans

**Sidebar Navigation**
- Desktop icon-based navigation with hover effects
- Mobile hamburger menu with slide-in sidebar
- Icons: Profile, Skills, Experience, Projects, Contact, GitHub

**Internationalization (i18n)**
- Full English and Spanish language support
- Language toggle in the interface
- All UI text translatable via JSON structure

**Visual Design**
- Retro terminal aesthetic using Courier Prime and Press Start 2P fonts
- CSS-drawn pixel art trash can (no image assets)
- Neon glow effects on interactive elements
- CRT-style scanlines on certain sections

## Sections

- **My Profile** - Bio and introduction
- **Skills** - Tech stack badges (React, Docker, PostgreSQL, etc.)
- **Experience** - Work history timeline
- **Projects** - Portfolio projects with links
- **Contact** - Email, LinkedIn, GitHub links + CV download
- **RECYCLE BIN** - Drop zone for dismissed items

## Tech Stack

- Plain HTML5, CSS3, JavaScript (ES6+)
- No frameworks, no build tools, no dependencies
- Google Fonts (Courier Prime, Press Start 2P)
- CSS custom properties for theming

## File Structure

```
portafolio/
├── index.html      # Main page (all sections)
├── styles.css      # All styles
├── CV-English.pdf  # Resume
└── README.md       # This file
```

## Responsive Design

- Desktop: dual sidebar layout (nav left, recycle bin right)
- Tablet: condensed layout with visible sidebar
- Mobile: hamburger menu, stacked layout

## Credits

Built with passion, coffee, and too many hours of CSS pixel art.