# KhushRaho — Family Demo

**A little happier, every day.**  
**A little happier, together.**

KhushRaho is an early-stage experiment in making everyday life a little happier through small, playful, inclusive moments with ourselves and the people around us.

The current repository contains a deliberately small, static family demo. It is a learning prototype, not the complete product vision.

## Start here

- [Product brief](docs/PRODUCT_BRIEF.md) — purpose, audience, product philosophy, experience principles and long-term direction.
- [Family demo specification](docs/FAMILY_DEMO.md) — V1 scope, interaction flow, activity model and acceptance criteria.
- [Product decisions and roadmap](docs/DECISIONS_AND_ROADMAP.md) — agreed decisions, open questions and staged evolution.
- [Development guide](docs/DEVELOPMENT.md) — current architecture, repository structure and local development.

## Current status

**Stage:** Early family-demo prototype.

The current implementation is a single-page, mobile-responsive static site. A visitor selects a group-size band and a desired mood, then receives a short activity suggestion. The activity catalogue currently has nine entries.

- No sign-in, account, backend or personal-data collection.
- No scores, streaks, public leaderboards or completion pressure.
- Activities include solo and group options, with seated/low-movement alternatives where appropriate.
- GitHub Pages deployment is configured through `.github/workflows/static.yml`.

The implementation is intentionally smaller than the broader product concept. See [Family demo](docs/FAMILY_DEMO.md) for the exact current behaviour and known limitations.

## Product north star

> Happier people. Stronger relationships. Better everyday lives.

The platform should feel like a friendly happiness companion, not a clinical tool, fitness tracker, school grading system or health dashboard. Emotional intelligence and social-emotional learning (SEL) should strengthen the experience through play, connection and reflection; they should not turn it into a test or scorecard.

## Guiding inclusion promise

> **One family, any size, everyone included.**

Nuclear, joint and extended families are all in scope. People should be able to participate at their own comfort level, including by observing, cheering, adapting an activity or passing.

## Working name

“KhushRaho” is a working product name, not a completed legal or trademark clearance. Do not treat the domain or brand as legally cleared. See the brand section in the [product brief](docs/PRODUCT_BRIEF.md).

## How to work on this project

1. Read this README and the relevant docs before proposing significant product or architecture changes.
2. Preserve the agreed principles unless a decision is explicitly revisited.
3. Keep the family demo small and testable. Prefer learning from real use over adding speculative features.
4. Update the docs when a product decision, scope boundary, technical choice or implementation status changes.
5. Be precise about what is implemented, planned, proposed or still unknown.

## Repository

- Source: https://github.com/guruor/khushraho-family-demo
- Expected GitHub Pages URL: https://guruor.github.io/khushraho-family-demo/

The Pages URL is the configured target; deployment health should be checked in GitHub Actions rather than assumed from the existence of the workflow.
