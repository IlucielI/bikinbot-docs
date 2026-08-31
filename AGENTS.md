# Agent Instructions

## Package Manager
- Use `npm` only.
- Install dependencies: `npm install`
- Start dev server: `npm run dev`
- Build production site: `npm run build`
- Start production server: `npm start`

## Workflow
- Prefer the smallest diff that solves the task.
- Keep docs copy short, specific, and consistent with the existing voice.
- Verify behavior in the browser when changing navigation, search, layout, or styling.
- For search issues, verify both dev and production behavior before changing code. Nextra search indexing can differ between `next dev` and `next build`.

## Key Conventions
- Commit messages: Angular convention.
- Do not add `Co-Authored-By` trailers unless explicitly requested.
- Do not add dependencies unless the task clearly needs one.
- Do not refactor unrelated files while making a focused fix.
