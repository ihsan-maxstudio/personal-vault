# UI Specification

## Visual direction
- Minimal, calm, mobile-first interface.
- Responsive desktop layout without compromising phone usability.
- Clear hierarchy and generous spacing.
- Projects is the initial landing page.

## Primary navigation (planned)
- Projects
- Accounts
- Vault
- Resources
- Settings

## Projects landing
- Header with page title and create-project action.
- Search/filter controls.
- Project cards with manually uploaded cover image, project name, status, and linked-account/resource counts.
- Empty state that explains how to create the first project.

## Account detail
- Service identity and category.
- Account label (supports multiple accounts per provider).
- Login method badge/text.
- Email/username and login URL.
- Linked projects.
- Secret reveal/copy actions only after vault unlock and re-authentication.

## Responsive behavior
- Mobile: single-column cards, compact navigation, touch-friendly controls.
- Tablet/desktop: adaptive grid and persistent navigation where space allows.

## Accessibility
- Keyboard-operable controls.
- Visible focus states.
- Form labels and descriptive errors.
- Never rely on color alone to communicate category or status.
