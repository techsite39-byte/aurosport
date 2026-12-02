# Roadmap: AUROSPORT Web Performance

## Overview

Improve the existing React/Vite website's loading, scrolling, and interaction responsiveness without changing its visual identity. Start with media loading and scroll-time work, then verify behavior and production output.

## Phases

- [x] **Phase 1: Performance hardening** - Defer noncritical assets, reduce scroll-time work, and verify existing UX.

## Phase Details

### Phase 1: Performance hardening
**Goal**: Visitors can load and explore the website smoothly on desktop and mobile without visual or interaction regressions.
**Mode:** mvp
**Depends on**: Nothing (first phase)
**Requirements**: PERF-01, PERF-02, PERF-03, PERF-04, PERF-05, PERF-06, PERF-07, PERF-08
**Success Criteria** (what must be TRUE):
  1. The initial page load requests only the first hero slide eagerly; subsequent slides load as needed.
  2. Below-the-fold images do not compete with critical above-the-fold assets during initial loading.
  3. Scrolling updates the header without repeated layout work or redundant state changes on each event.
  4. Booking, account, navigation, and tour interactions remain available and visually consistent.
  5. The production build and focused performance checks pass.
**Plans**: 1 plan

Plans:
- [x] 01-01: Optimize media, scrolling, animation, and initial JavaScript loading

## Progress

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Performance hardening | 1/1 | Complete | 2026-12-02 |
