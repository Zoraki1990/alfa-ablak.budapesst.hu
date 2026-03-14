# Smart Home UI - Copilot Instructions

## Project Overview
Single-page HTML/CSS/JavaScript smart home control interface. Displays an interactive hero section with a background image and positioned device control nodes (lighting, security, temperature, camera, energy, heating).

## Architecture & Key Patterns

### Component Structure
- **Hero Container** (`.smart-home-hero`): Full viewport (100vh) background image with overlay
  - **Overlay** (`.overlay`): Dark semi-transparent layer (rgba(0,0,0,0.4)) for text legibility
  - **Icon Nodes** (`.icon-node`): Absolutely positioned device controls with emoji icons
  - **Phone Mockup** (`.phone-mockup`): Central control panel display
  
### Responsiveness
- Icon positions use **percentage-based positioning** (`top: 25%`, `left: 30%`) for scaling across screen sizes
- `meta viewport` tag configured for mobile viewing

### Styling Conventions
- **Color scheme**: Dark theme (#000, #111, #222) with **orange accent** (#ff9800) for interactive elements
- **Hover interactions**: Scale (1.2x), color change, and glow effect (box-shadow)
- **Font**: Inter family (weights: 300, 400, 600) from Google Fonts
- **Transitions**: `all 0.3s ease` for smooth hover/interaction feedback

## Language & Tech Stack
- **HTML**: Semantic structure with `lang="hu"` (Hungarian)
- **CSS**: Inline `<style>` block with flexbox and absolute positioning
- **JavaScript**: Not currently present (ready for interactivity)

## Common Patterns
1. **Absolute positioning for overlays**: Icon nodes, overlay layer, phone mockup use `position: absolute` with `z-index`
2. **Emoji icons**: Used directly as `<span>` content instead of icon fonts
3. **CSS comments**: Line-ending comments explain purpose (e.g., `/* Narancssárga keret */`)

## UI Elements to Extend
- **Icon Nodes**: Add/modify positions via `.pos-N` classes; update emoji and `.icon-label` text
- **Phone Screen Display**: Extend `.phone-screen` flex layout for additional status indicators
- **Interactive States**: Enhance beyond `:hover` (e.g., `:active`, `.selected` states for control feedback)

## Next Steps for Development
- Add JavaScript event listeners to icon nodes for device control commands
- Create responsive breakpoints for tablet/mobile layouts
- Implement actual device communication (temperature values, camera feeds, etc.)
