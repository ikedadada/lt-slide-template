# Repository Guidelines

## Project Structure & Module Organization
- `slide.md`: Main presentation in Markdown (Marp).
- `themes/`: Custom CSS for Marp (e.g., `themes/default.css`).
- `images/`: Slide assets referenced from `slide.md`.
- `output/`: Optional build artifacts; may be created locally.
- `package.json`: npm scripts and Marp CLI configuration.

## Build, Test, and Development Commands
- `npm install`: Install Marp CLI.
- `npm run preview`: Open a live preview of `slide.md` with the custom theme.
- `npm run build`: Generate `slide.pdf` (and HTML with `--html`) at the repo root.
- `npm run serve`: Serve the current directory; useful for sharing locally.

## Coding Style & Naming Conventions
- Markdown: 80–100 char line target, one sentence per line when practical.
- CSS: 2-space indentation; group variables, then base, then components.
- Naming: Use kebab-case for files (e.g., `yagni-examples.md`, `images/domain-model.png`).
- Paths: Use relative paths from `slide.md` (e.g., `![alt](images/diagram.png)`).
- Theme: Keep reusable tokens in `themes/default.css` (colors, spacing, fonts).

## Testing Guidelines
- Preview check: `npm run preview` should render without errors and images load.
- Build check: `npm run build` creates `slide.pdf`; open to verify layout and code blocks.
- Linting: No formal linters; validate Markdown links and image paths during preview.
- Coverage: Not applicable; keep examples minimal and runnable if shown.

## Commit & Pull Request Guidelines
- Commit messages: Use Conventional Commits (e.g., `feat: add YAGNI anti-examples`, `fix: correct Marp theme path`).
- PRs must include: brief description, before/after screenshots (when visual changes), and links to related issues.
- Scope: Small, focused changes. Update `README.md` if commands or structure change.

## Security & Configuration Tips
- Do not commit secrets. Embed only public-safe content and images.
- Optimize images before adding (≤ 200KB when possible).
- Keep Marp options in `package.json`; avoid per-machine flags in docs.

## Agent-Specific Instructions
- Respect this guide across the entire repo.
- Prefer minimal diffs; do not rename files unless necessary.
- When adding assets, place them in `images/` and reference relatively from `slide.md`.

