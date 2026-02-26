# Open Source Design Resources Explorer - Requirements

## Project Overview

**Goal:** Create a static HTML page for the team to easily access and explore open source design resources from opensourcedesign.net/resources/

**Hosting:** GitHub Pages (single self-contained HTML file)

---

## Content Requirements

### Source
- URL: https://opensourcedesign.net/resources/
- Initial scope: 1-2 resources per category (12 total to start)

### Categories (11 total)
1. Projects (Mozilla, GNOME, GitLab, etc.)
2. Icons (FontAwesome, Iconoir, Tabler Icons, etc.)
3. Fonts (League of Movable Type, Google Web Fonts, etc.)
4. Images (Pixabay, Unsplash, Pexels, etc.)
5. Color Choices (Leonardo, colorhunt, etc.)
6. CSS Frameworks (Bootstrap, Foundation, etc.)
7. General Design Reads
8. Open Source & Design Reads
9. Learn to Code
10. Learn to Design
11. Other Nice Stuff

---

## Design Requirements

### Visual Layout
- **Style:** Dashboard with sidebar navigation
- **Theme:** Dark theme
- **Responsive:** Desktop and mobile

### Resource Card Format
Based on example file: `Marvel for Designers Simple Prototyping from Sketches and Mockups Hack Design.md`

Each card includes:
| Element | Specification |
|---------|---------------|
| Name | 3-5 words max |
| Description | 20-40 words intro paragraph |
| Key Specs | Table with 3-4 items (Price, Platform, Best for, Learning curve, etc.) |
| How [Role] Use [Resource] | 2-3 subsections with heading + 10-20 words description |
| SubVisual | Screenshot placeholder (user will add URLs later) |
| License Badges | Visual indicators (Free, MIT, CC, OSS) |
| Tags | 3-5 tags for cross-category discovery |

---

## Feature Requirements

### Search
- **Type:** Instant live search (results update as you type)
- **Scope:** Name, description, tags

### Filtering
- Category filter buttons in sidebar
- Tag-based filtering (click tag to filter)

### Favorites System
- Heart icon on each card
- Counter in sidebar showing total favorites
- Dedicated "My Favorites" tab
- Persistence via localStorage

### Actions
- Open resource link (opens in new tab)
- Copy link to clipboard

### UI Elements
- Results count display
- Empty state when no results
- Toast notifications for feedback
- Mobile hamburger menu

---

## Technical Specifications

| Aspect | Requirement |
|--------|-------------|
| File type | Single HTML file |
| CSS | Inline `<style>` tag |
| JavaScript | Inline `<script>` tag |
| External dependencies | None (fully self-contained) |
| Storage | localStorage for favorites |
| Browser support | Modern browsers (Chrome, Firefox, Safari, Edge) |

---

## Color Theme (Dark)

```css
--bg-primary: #0d1117;
--bg-secondary: #161b22;
--bg-tertiary: #21262d;
--bg-card: #1c2128;
--border-color: #30363d;
--text-primary: #e6edf3;
--text-secondary: #8b949e;
--accent-primary: #58a6ff;
--accent-favorite: #f78166;
```

---

## Future Enhancements (Out of Scope for MVP)

- Auto-capture screenshots via API
- Add all 100+ resources from source page
- Export favorites to file
- Share favorites via URL
- Resource rating system
