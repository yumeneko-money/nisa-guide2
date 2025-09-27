# Repository Guidelines

## Project Structure & Module Organization
Keep the experience in `index.html`; extend it with semantic sections instead of new pages. Shared layout rules live in `style.css`, grouped by comment blocks, so add new rules within the relevant section. Store future imagery and downloads under `assets/` with ASCII filenames such as `assets/retirement-chart.png`, and document licenses in pull requests.

## Build, Test, and Development Commands
Open `index.html` directly for quick copy reviews. For a lightweight local server, run `python -m http.server 8000` and visit `http://localhost:8000/index.html`. Use `npx serve .` when you need production-like caching and headers before shipping.

## Coding Style & Naming Conventions
Indent HTML with two spaces, and keep CSS declarations on their own lines matching the existing format. Favor descriptive, hyphenated class names such as `.hero-banner` and reuse utility classes like `.container`. Define shared tokens under `:root` using lower-case kebab-case custom properties, for example `--accent-color`. Preserve full-width punctuation and tone in the Japanese copy, and keep alt text aligned with the inline comments.

## Testing Guidelines
There is no automated suite yet, so record manual verification in pull requests. Validate layout at 320px, 768px, and 1024px breakpoints, ensuring the skip link receives visible focus. Run `npx lighthouse http://localhost:8000/index.html --view` whenever you modify performance-critical assets, and capture before and after scores. Note any contrast adjustments directly in `style.css`.

## Commit & Pull Request Guidelines
Use Conventional Commits, for example `feat: add comparison table` or `fix: adjust hero spacing`, to keep history searchable. Each pull request should include a concise summary, related issue or task ID, relevant before and after screenshots for UI updates, and a list of manual checks performed. Request a reviewer familiar with the Japanese content when copy changes are involved.