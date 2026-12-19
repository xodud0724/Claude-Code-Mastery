# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**나의 버킷 리스트** is a Vanilla JavaScript web application for managing personal bucket list items. It uses LocalStorage for persistence, requires no build process or server, and runs entirely in the browser.

- **Tech Stack**: HTML5, CSS3, JavaScript (ES6+), Tailwind CSS (CDN)
- **Architecture**: Modular, event-driven, class-based OOP
- **Storage**: Browser LocalStorage (no backend required)
- **No dependencies**: Pure frontend, no npm/build process

## Running the Application

1. **Browser Direct**: Open `index.html` in any modern browser
2. **VS Code Live Server**: Right-click `index.html` → "Open with Live Server"
3. **Python HTTP Server**: `python -m http.server 8000` then visit `http://localhost:8000`

No build step, no compile, no server setup needed.

## Code Architecture

### Two-Module Design

The app separates concerns into two modules that interact through a publish-subscribe pattern:

**`js/storage.js` — Data Layer (BucketStorage)**
- Singleton object managing all persistence and data operations
- `load()` / `save()` — LocalStorage I/O
- CRUD methods: `addItem()`, `updateItem()`, `deleteItem()`
- `toggleComplete()` — marks items complete and records `completedAt` timestamp
- `getStats()` — calculates totals, completion rate
- `getFilteredList(filter)` — returns all, active-only, or completed-only items
- No DOM manipulation; pure data layer

**`js/app.js` — UI Layer (BucketListApp class)**
- Single app instance created on `DOMContentLoaded`
- `init()` → `cacheElements()` → `bindEvents()` → `render()`
- Event handlers call storage methods, then re-render
- `render()` is the only place DOM is updated — ensures consistency
- `createBucketItemHTML()` builds item markup; `escapeHtml()` prevents XSS

**Data Flow**: User Action → Event Handler → Storage Method → `render()` → DOM Update

### Data Structure

```javascript
{
  id: "1730880000000",                    // timestamp-based ID (unique)
  title: "Goal description",              // user-provided text
  completed: false,                       // boolean
  createdAt: "2025-11-06T14:30:00Z",     // ISO string
  completedAt: null                       // ISO string (set when completed)
}
```

Items are stored as JSON array in `localStorage.getItem('bucketList')`.

## Key Implementation Notes

### XSS Prevention

Always call `app.escapeHtml(text)` when inserting user input into HTML attributes or text content within generated markup. This is critical because item titles are user-provided and passed to `createBucketItemHTML()`.

```javascript
// ✓ Correct
onclick="app.openEditModal('${item.id}', '${this.escapeHtml(item.title).replace(/'/g, "\\'")}')"

// ✗ Wrong (XSS risk)
onclick="app.openEditModal('${item.id}', '${item.title}')"
```

### Event Delegation & Onclick Handlers

The app uses inline `onclick` attributes in generated HTML rather than event delegation. This is acceptable here because:
- Items are generated fresh on each `render()`
- Low-scale UI (typically <100 items)
- Global `app` instance provides stable handler references

If adding many interactive elements, consider migrating to event delegation with data attributes.

### Rendering Strategy

`render()` is called after every mutation. It:
1. Updates stats with `BucketStorage.getStats()`
2. Gets filtered list based on `this.currentFilter`
3. Regenerates all item HTML from scratch
4. Replaces container innerHTML

This is simple and correct for this scale, but full re-render on each change can be optimized later if needed.

### Styling & Responsive Design

- **Tailwind CSS** (CDN) provides utility classes
- **`css/styles.css`** adds custom animations, filter button states, mobile breakpoints (≤640px)
- Animations: `.bucket-item` slide-in, `.filter-btn.active` blue highlight, modal scale-in
- Mobile layout uses `@media (max-width: 640px)` to stack item actions vertically

## File Roles

| File | Purpose |
|------|---------|
| `index.html` | Semantic HTML structure; Tailwind CDN; static UI containers |
| `js/storage.js` | All data persistence, filtering, statistics |
| `js/app.js` | DOM caching, event binding, rendering, modal management |
| `css/styles.css` | Animations, responsive tweaks, filter button theming, dark mode prefers-color-scheme |

## When Modifying

**Adding a Feature?**
1. Add storage logic to `BucketStorage` if it involves data changes
2. Add event handler to `BucketListApp` if it's user-triggered
3. Update `render()` or `createBucketItemHTML()` if UI changes needed
4. Test in browser; verify data persists after refresh

**Changing Storage Schema?**
- Update the JSDoc in `storage.js` describing the item structure
- Ensure backward compatibility or add a migration in `BucketStorage.load()`
- Update README if public data format changes

**Styling Issues?**
- Use Tailwind classes in HTML first
- Add custom CSS to `styles.css` only for animations or Tailwind edge cases
- Remember mobile breakpoint is 640px

**Performance Consideration?**
- Current re-render-everything approach works up to ~500 items
- Beyond that, consider: virtual scrolling, selective DOM updates, or state diffing
- Stats computation is already fast (single pass)

## Browser Compatibility

Target: All modern browsers with LocalStorage support (Chrome, Firefox, Safari, Edge latest versions).
- Prefers `prefers-color-scheme: dark` for system dark mode
- Uses standard Web APIs; no polyfills needed

## Future Enhancements

See README.md for the planned feature list (categories, images, date fields, priorities, etc.). When adding features:
- Keep storage.js and app.js concerns separate
- Ensure new data fields have sensible defaults in `addItem()`
- Update item HTML generation to display new fields
- Test filter behavior if new fields affect filtering logic
