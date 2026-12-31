# Development Guide

## 1. Technology and deployment

The current prototype uses:
- semantic HTML;
- CSS;
- vanilla JavaScript;
- a web app manifest;
- GitHub Actions and GitHub Pages.

There is no application server, database, authentication, analytics integration or build system in the current implementation.

## 2. Repository structure

```text
.
├── .github/
│   └── workflows/
│       └── static.yml
├── docs/
│   ├── DECISIONS_AND_ROADMAP.md
│   ├── DEVELOPMENT.md
│   ├── FAMILY_DEMO.md
│   └── PRODUCT_BRIEF.md
├── app.js
├── index.html
├── manifest.webmanifest
├── README.md
└── styles.css
```

## 3. Local development

No package installation or compilation is required.

The simplest option is to open `index.html` in a browser. For a local HTTP server, use any static file server, for example:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/.

## 4. Current application model

- `index.html` contains the page structure and controls.
- `styles.css` contains responsive layout, typography and visual styling.
- `app.js` contains the activity catalogue, selected group and mood state, filtering and rendering behaviour.
- `manifest.webmanifest` provides basic PWA metadata.
- `.github/workflows/static.yml` uploads the repository root and deploys it to GitHub Pages on pushes to `main`, or on manual workflow dispatch.

The current activity data is embedded in `app.js`. A separate content file may be useful later, but should be introduced only when it materially improves editing, localisation or validation.

## 5. GitHub Pages

Expected URL: https://guruor.github.io/khushraho-family-demo/

Deployment is configured to run on pushes to `main`. Check the Actions tab for the actual workflow status and deployment URL. A configured workflow does not by itself prove that the latest commit has deployed successfully.

## 6. Engineering principles

- Keep the prototype simple and static until a real requirement justifies more infrastructure.
- Avoid introducing a framework, backend or dependency for a small interaction that vanilla JavaScript can handle.
- Keep content and interaction accessible on mobile.
- Use semantic elements, visible focus states, keyboard-operable controls and appropriate ARIA only where needed.
- Respect reduced-motion preferences when adding animation.
- Do not add analytics or personal-data collection without an explicit product decision.
- Keep activity copy inclusive, non-clinical and low-pressure.
- Never put secrets or personal information in the repository.
- Update documentation when behaviour or architecture changes.

## 7. Suggested verification before merging

- Test the page at a narrow mobile width and a desktop width.
- Test every group-size and mood combination.
- Confirm a suggestion appears and the “Try another” and “That’s enough for today” actions work.
- Check that activity text is readable and controls are keyboard accessible.
- Check the browser console for errors.
- Confirm the GitHub Pages workflow succeeds after pushing.
- Verify the deployed URL, not just the local page.

## 8. Known implementation limitations

- The group-size selector is the only audience-context filter.
- Mood is selected once for the current session; the app does not collect each person's mood.
- Activity selection is random within a mood/group-compatible pool, not a personalised recommendation engine.
- The current JavaScript renders activity steps using HTML string construction. If activity content becomes externally supplied or user-authored, switch to safe DOM text rendering rather than inserting untrusted strings.
- The manifest exists, but there is no service worker. Offline caching and full installability have not been implemented or verified.
- Fonts are imported from Google Fonts, so typography may fall back when offline.

These limitations are not necessarily blockers for the first family test. Prioritise based on observed friction and safety.
