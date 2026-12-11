# Stage 8 UI/UX redesign

## Design system
- Primary palette: deep navy surfaces and royal-blue actions.
- Typography: Manrope for headings and DM Sans for interface/body text.
- Shared tokens: `--jp-bg`, `--jp-surface`, `--jp-ink`, `--jp-muted`,
  `--jp-line`, `--jp-primary`, and `--jp-accent`.
- Shared stylesheet: `frontend/src/index.css`.
- Shared navigation: `frontend/src/components/shared/Navbar.jsx`.
- Shared footer: `frontend/src/components/shared/Footer.jsx`.

## Scope
The redesign styles the existing public pages, authentication screens, job
search/detail pages, profile and AI analysis pages, messaging/interviews,
recruiter/admin workspaces, tables, forms, cards, dialogs, and shared controls.
The implementation intentionally preserves existing page components, routes,
Redux state, API requests, and server integrations.

## Theme and responsive behavior
The navigation theme control toggles the `dark` class on the document root and
persists `jobportal-theme` in localStorage. Mobile navigation is collapsible.
Shared layout rules adapt hero, forms, dashboard grids, dialogs, and tables to
narrow viewports. Device-level browser QA remains outstanding.

## Verification
See `VERIFICATION_REPORT.md`. Dependency installation and production build were
blocked in the execution environment; do not treat the redesign as browser
verified until the documented local checks have passed.
