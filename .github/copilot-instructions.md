# Copilot Instructions for Frontend Bootcamp Site

## Project Overview
This is a single-page static website for a "Frontend Bootcamp" landing page, built with HTML, CSS, and Bootstrap 5. All content resides in `index.html`, with minimal custom styling in `style.css`.

## Architecture
- **Main File**: [index.html](index.html) - Contains the entire site structure with multiple sections (navbar, showcase, newsletter, learning, FAQ, instructors, contact, footer, modal).
- **Styling**: [style.css](style.css) - Overrides Bootstrap defaults, e.g., custom navbar background and responsive newsletter input width.
- **Assets**: Images in `img/` folder, Bootstrap files in `bootsrap/` (note: intentional typo in folder name).

## Dependencies
- Bootstrap 5 loaded from CDN (CSS and Icons) and local files in `bootsrap/css/` and `bootsrap/js/`.
- No JavaScript beyond Bootstrap's JS for interactive components.

## Key Patterns
- **Layout**: Use Bootstrap grid system (`container`, `row`, `col-md`) for responsive design.
- **Components**: Leverage Bootstrap components like `navbar`, `accordion`, `modal` with data attributes (e.g., `data-bs-toggle="modal"`).
- **Navigation**: Sections linked via IDs (e.g., `#learn`, `#questions`) in navbar links.
- **Images**: Referenced as `./img/filename.svg` or `.jpg`.
- **Forms**: Basic form in modal for enrollment, using Bootstrap form classes.

## Workflows
- **Development**: Edit HTML/CSS directly; no build tools required.
- **Preview**: Open [index.html](index.html) in a browser to view changes.
- **Deployment**: Static files can be served from any web server.

## Conventions
- Folder structure: `bootsrap/` (typo preserved), `img/`.
- HTML: Semantic sections with comments like `<!------------Navbar------------>`.
- CSS: Minimal, focused on specific overrides (e.g., `.navbar { background-color: blue; }`).