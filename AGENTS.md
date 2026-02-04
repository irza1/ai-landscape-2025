# AI Landscape 2025 Report - Project Documentation

## Project Overview

**Project Name:** AI Landscape 2025: From Chatbots to Autonomous Agents  
**Type:** Static HTML Report/Analysis Document  
**Primary File:** `index.html` (~2,500 lines)

This is a comprehensive analytical report documenting the transformative developments in AI during 2025, focusing on the convergence of open-weight and closed-weight models, the rise of autonomous agents, and the economic democratization of AI capabilities.

---

## Architecture & Technology Stack

### Frontend Stack
- **CSS Framework:** Tailwind CSS (via CDN)
- **Icons:** Font Awesome 6.4.0
- **Fonts:** 
  - Tiempos Headline (serif) - for headlines
  - Inter (sans-serif) - for body text
- **Diagrams:** Mermaid.js 10.6.1 (for flowcharts/diagrams)

### Key Design Patterns
- **Bento Grid Layout** - Modern card-based layouts in hero section
- **Fixed Sidebar Navigation** - Table of Contents (280px width)
- **Responsive Design** - Mobile-first with breakpoints at 1024px and 768px
- **CSS Custom Properties** - Theming via `:root` variables
- **Glassmorphism Effects** - `backdrop-filter: blur()` for modern UI

### Browser Support
- Modern browsers with CSS Grid and Flexbox support
- Touch events for mobile diagram interaction
- Intersection Observer API for scroll-based TOC highlighting

---

## File Structure

```
rangkuman-ai-2025/
├── index.html          # Main and only content file (~2,500 lines)
└── AGENTS.md           # This documentation file
```

**No build process required** - This is a static HTML file that can be opened directly in a browser.

---

## Content Sections

The document is organized into 7 main sections:

1. **Executive Summary** - Key findings and landscape transformation overview
2. **Company Breakdown** - Deep dives into:
   - OpenAI (GPT-5.2)
   - Google DeepMind (Gemini 3 Pro)
   - Anthropic (Claude 4.5)
   - Moonshot AI (Kimi K2.5)
   - Meta (Llama 4 Family)
3. **Technology Analysis** - MoE architectures, reasoning evolution, multimodal capabilities
4. **Comparative Analysis** - Performance matrices, cost comparisons, SWOT analysis
5. **Breakthrough of the Year** - Autonomous agents, human-expert reasoning
6. **Market Positioning** - Pricing tiers, geographic distribution, enterprise trends
7. **Forward Looking** - 2025-2026 predictions, AGI timeline

---

## Custom CSS Classes

### Layout Classes
| Class | Purpose |
|-------|---------|
| `.toc-fixed` | Fixed sidebar navigation (280px) |
| `.main-content` | Main content area with left margin |
| `.hero-grid` | 2-column grid for hero section |
| `.bento-card` | Card component with glass effect |

### Component Classes
| Class | Purpose |
|-------|---------|
| `.citation-link` | Styled external links with underline |
| `.performance-bar` | Gradient progress bars |
| `.section-divider` | Horizontal divider with gradient |
| `.pull-quote` | Blockquote styling |
| `.mermaid-container` | Diagram container with zoom/pan controls |

### Typography Classes
| Class | Font Family |
|-------|-------------|
| `.font-tiempos` | Tiempos Headline (serif) |
| `.font-inter` | Inter (sans-serif) |

---

## JavaScript Features

### 1. Mermaid Diagram Controls
- **Zoom:** Mouse wheel, pinch gestures, button controls (0.3x - 4x)
- **Pan:** Drag with mouse or single finger touch
- **Fullscreen:** Fullscreen toggle button
- **Reset:** Return to default view

### 2. Mobile Navigation
- Hamburger menu toggle for TOC on mobile (< 1024px)
- Click-outside-to-close behavior
- Smooth scroll to sections

### 3. Scroll Spy (TOC Highlighting)
- Uses IntersectionObserver API
- Highlights current section in TOC
- Margin: `-20% 0px -70% 0px`

### 4. Smooth Scrolling
- Anchor links use smooth scroll behavior
- Auto-closes mobile TOC on navigation

---

## Data Sources Referenced

The document cites data from:
- Artificial Analysis State of AI Report 2025
- OpenAI Benchmark Reports
- Google DeepMind publications
- Anthropic Claude documentation
- Moonshot AI Kimi documentation
- Meta Llama documentation

---

## Key Metrics Highlighted

| Metric | Value | Context |
|--------|-------|---------|
| Performance Gap | <5% | Open vs Closed models |
| Cost Reduction | 10-100x | From 2022 to 2025 |
| MoE Activation | 3.2-5.5% | Sparse efficiency |
| Kimi K2.5 Cost | $0.60/1M tokens | Input pricing |
| Claude 4.5 Cost | $15.00/1M tokens | Premium positioning |

---

## Color Scheme

```css
--primary: #1a1a2e      /* Dark navy */
--secondary: #16213e    /* Deep blue */
--accent: #0f3460       /* Medium blue */
--text: #e94560         /* Coral red (accents) */
--muted: #f5f5f5        /* Light gray bg */
--border: #e5e7eb       /* Borders */
```

### Usage Patterns
- **Headlines:** `--primary` or `--secondary` with `.font-tiempos`
- **Links:** `--accent` with underline
- **Accent elements:** `--text` (coral red)
- **Backgrounds:** `--muted` or white

---

## Development Guidelines

### When Editing This Document

1. **Maintain responsive design** - Test at 320px, 768px, 1024px, and 1920px widths
2. **Preserve citation pattern** - Use `.citation-link` class for external links
3. **Keep consistent styling** - Use existing color variables and utility classes
4. **Mobile-first approach** - Sidebar becomes overlay on mobile
5. **Performance** - Keep images optimized, consider lazy loading if adding more

### Adding New Sections
1. Add section ID that matches TOC link href
2. Use `section[id]` wrapper for scroll spy to work
3. Follow existing heading hierarchy (h2 for sections, h3 for subsections)
4. Add corresponding TOC entry in the sidebar nav

### Mermaid Diagrams
- Wrap in `.mermaid-container` div
- Include control buttons for zoom/reset/fullscreen
- Initialize via `mermaid.initialize()` in the script section

---

## Deployment

This is a static HTML file that can be deployed anywhere:
- GitHub Pages
- Netlify
- Vercel
- Any static hosting

Simply serve the `index.html` file.

---

## Maintenance Notes

- **CDN Dependencies:** If offline viewing needed, download CDN assets locally
- **External Links:** All links use `target="_blank"` (set via `<base>` tag)
- **Accessibility:** Consider adding `aria-labels` for better screen reader support
- **SEO:** Meta tags are basic; consider adding Open Graph tags for social sharing

---

*Generated by Kimi Code CLI /init command*  
*Last updated: February 2026*
