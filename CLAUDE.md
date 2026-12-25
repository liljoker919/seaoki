# CLAUDE.md

Vacation rental site for the Sea OKI Collection, Oak Island NC (seaoki.com). Astro 5, Bootstrap 5.3, MDX.

## Commands
- `npm ci`
- `npm run build` (CI runs this on every pull request as `ci-ok`)
- `npm run dev` for local preview

Node 24 (`.nvmrc`). There are no automated tests yet.

## Layout
- `src/pages/`, `src/layouts/`, `src/components/`
- `src/content/properties/`: one JSON file per property (`isRented` drives the rented label)
- `src/content/blog/`, `src/content/dining/`

## Deploy
GitHub Actions builds and syncs to S3, then invalidates CloudFront. Merging to `main` deploys the live site.

## Site rules
- This repository is public. Never commit keys, door codes or guest personal data.
- Do not invent prices, fees, availability or guest reviews.
- Keep existing URLs working.

## Working on an issue
1. Comment with a short plan.
2. One issue per pull request. Open it yourself with `gh pr create`, with `Closes #N`
   in the body. The owner (Chris) reviews and merges.
3. Stop, ask, and add the `needs-chris` label when a change affects what visitors see
   in a way the issue does not cover, needs a new paid service or AWS change, or adds
   a dependency without a permissive license.
4. Finish with a comment: Status (date) / Done / Next / Blockers.

Only claim the build passed if you ran it or CI did.
