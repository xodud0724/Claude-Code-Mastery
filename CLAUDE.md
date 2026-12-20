# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 커뮤니케이션
- 코드 변경 시 변경 이유를 간단히 설명
- 에러 발생 시 원인과 해결 방법을 함께 제시

## What This Repo Is

A git repo (`origin` → `github.com/xodud0724/Claude-Code-Mastery`, branch `main`) containing several independent, front-end-only mini projects. There is no shared code, no `package.json`, no build step, no test suite, and no linter. Each project is static HTML/CSS/JS that runs directly in a browser.

| Path | What it is |
|------|------------|
| `index.html` | Single-file "오늘의 운세" card-draw page (inline `<style>` and `<script>`) |
| `calculator/index.html` | Single-file calculator (inline script: `inputNumber`, `inputOperator`, `calculate`, `clearDisplay`) |
| `portfolio/` | Korean developer portfolio: `index.html`, `styles.css`, `script.js` (mobile nav toggle + scroll-spy) |
| `bucket-list-main/` | Bucket list app and the most developed project. Has its own `CLAUDE.md` and `README.md`; read those before working there |
| `.claude/` | Claude Code settings and the "Beginner Friendly" output style |
| `welcome.txt` | Stray file, not used by any page |

## Commands

- **Run a project:** open its `index.html` in a browser. Opening via `file://` works for all projects. If a local server is needed: `python -m http.server 8000` from the project folder, then visit `http://localhost:8000`.
- **Build / lint / test:** none exist. Don't add tooling unless asked. Verify changes by opening the page in a browser and exercising the feature manually.
- **Internet is required for styling:** Tailwind comes from a CDN (`bucket-list-main`), and Google Fonts are loaded by the root, calculator, and portfolio pages.

## Architecture

- **Projects are isolated.** Don't import one project's files into another. Copy if you must share code.
- **Client-side only.** The only persistence is LocalStorage (bucket list). There is no backend and no API calls.
- **Styling is split by project:** Tailwind utility classes plus `css/styles.css` in `bucket-list-main`; inline `<style>` in the root and calculator pages; `portfolio/styles.css` for the portfolio.

### bucket-list-main (main app)

- Load order matters. `index.html` loads `js/storage.js` (the `BucketStorage` object, data only, no DOM) before `js/app.js` (the `BucketListApp` class, DOM and events).
- **Flow:** DOM event → `BucketListApp` handler → `BucketStorage` method (load → mutate → save under the `bucketList` localStorage key) → `render()` rebuilds the list via `innerHTML`. There is no pub/sub; the app calls storage directly.
- `render()` regenerates every item on each change. This is fine for small lists.
- Items are HTML strings with inline `onclick="app.method(...)"` handlers. These depend on the global `app` created on `DOMContentLoaded`. Renaming `app` or those methods breaks the buttons silently.
- **Known bug, escaping:** `escapeHtml()` uses `textContent` → `innerHTML`, which does not escape `"` or `'`. Titles are placed inside double-quoted `onclick` attributes, so a title containing `"` breaks the attribute. The `.replace(/'/g, "\\'")` only handles single quotes. Don't trust `escapeHtml()` in attribute contexts. A safer fix is to use `data-id` attributes with event delegation and look up the title from storage.

## Verifying Changes

Open the page, add/edit/delete/toggle an item, reload, and confirm the data persists. For `bucket-list-main`, also check the filter buttons and the mobile layout (`@media (max-width: 640px)`).

## Conventions

- UI text and code comments are in Korean. Keep new user-facing strings in Korean to match.
- The repo is intentionally vanilla: no frameworks, no build step.
