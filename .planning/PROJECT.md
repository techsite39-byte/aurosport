# AUROSPORT Web Performance

## What This Is

AUROSPORT is a React and Vite website for a premium sports club, with club information, programs, membership content, stories, FAQs, and booking and account dialogs. This project improves the existing website's loading, scrolling, and interaction responsiveness while preserving its current visual identity and motion where practical.

## Core Value

Visitors can explore the club smoothly and use its key interactions without noticeable lag.

## Requirements

### Validated

- ✓ The website presents club content and interactive booking and account dialogs — existing

### Active

- [ ] Improve initial loading by prioritizing only critical above-the-fold assets.
- [ ] Keep scrolling smooth by reducing avoidable main-thread work and layout reads.
- [ ] Keep controls and dialogs responsive across desktop and mobile layouts.
- [ ] Preserve the current visual design and intended animations while improving performance.
- [ ] Verify the production build and test performance-sensitive behavior.

### Out of Scope

- Redesigning the site or changing its content and product flows — the request is performance-focused.
- Replacing the backend or implementing real booking and authentication services — those are separate product capabilities.

## Context

- Existing codebase: React 19, Vite, Tailwind CSS, and Framer Motion.
- The initial implementation eagerly loaded five 2–3 MB PNG hero slides; these are now optimized WebP assets, with only the first slide prioritized.
- The initial header scroll handler performed section-position reads on every scroll event; navigation tracking now uses IntersectionObserver and the compact-state update is animation-frame limited.
- The club tour video is approximately 47 MB and should remain deferred until a visitor opens the tour.
- The user identified scrolling as the most noticeable symptom, asked for a full-site pass, and wants fixes applied proactively without more questions.

## Constraints

- **Compatibility**: Keep the existing React/Vite stack and public interactions.
- **Visual fidelity**: Keep the current design and animation style where feasible; avoid performance wins that visibly break the site.
- **Performance**: Prioritize desktop and mobile responsiveness, and avoid eagerly downloading noncritical media.
- **Media**: Keep optimized WebP assets as the production versions; avoid retaining unused full-size source images in `public/`.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Apply a full-site performance pass, not only a scroll fix | The user reported the whole site feels slow | — Pending |
| Preserve visual styling and motion where feasible | Explicit user preference | — Pending |
| Defer noncritical media and avoid scroll-time layout work | Both were evidenced performance costs in the original implementation | ✓ Good |

## Evolution

Review requirements and decisions at each phase transition and milestone boundary.

---
*Last updated: 2026-12-02 after initialization*
