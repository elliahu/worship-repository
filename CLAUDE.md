# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Worship Repository: a SvelteKit (Svelte 5) app on Firebase that shows a church's song library (chord charts, lyrics, arrangements, attachments) and Sunday service plans, sourced from the Planning Center Online (PCO) Services API.

## Commands

Frontend (repo root):
- `npm run dev` — dev server (`npm run host` to expose on LAN)
- `npm run build` / `npm run preview`
- `npm run check` — svelte-check type checking (the only static check; no linter or tests for the frontend)

Cloud Functions (`functions/`, Node 22):
- `npm --prefix functions run build` — tsc to `functions/lib`
- `npm --prefix functions run lint` — ESLint (google config)
- `npm --prefix functions run serve` — build + Firebase emulators (functions, pubsub; UI on :4000)
- `npm --prefix functions run deploy` — deploy functions only

There is no test suite.

Local dev needs `.env.local` with `PCO_API_DATA_SOURCE`, `PCO_CLIENT_ID`, `PCO_ACCESS_TOKEN` (see README).

## Architecture

Two independent data paths:

1. **Song library (Firestore, synced nightly).**
   - `functions/src/sync.ts`: `syncSongs` (scheduled daily) fetches all songs from PCO, writes a lightweight index to `metadata/index`, and enqueues one Cloud Task per song. `processSongTask` (concurrency 1, retries, to respect PCO's ~100 req/20s limit) fetches arrangements + attachments and stores the whole song as one document in `songs/{id}` (passed through `deepSanitize`).
   - The frontend reads Firestore **directly** via `src/lib/api.ts` (`getSongsIndex`, `getSongDetail`). Firestore rules allow public read, deny all client writes. The callable functions in `functions/src/api.ts` and their client wrappers (`callGetSongsList`/`callGetSongDetail`) are deprecated.
2. **Sunday plans (live PCO proxy).** `src/routes/api/pco/...+server.ts` are SvelteKit server endpoints that proxy PCO (service types → plans → items) using `$env/dynamic/private` credentials, `getPcoAuthHeader` and `rateLimitedFetch` (global throttle that adapts to PCO rate-limit headers). Used by `src/routes/sunday/[[plan_id]]`.

Routes: `/songs` (table of the index), `/songs/[id]/[[arrangement]]` (song detail), `/sunday/[[plan_id]]`.

Key frontend pieces:
- `src/lib/chordParser.ts` — parses PCO chord charts into lines/chunks, detects chord lines, transposes between keys.
- `src/lib/types.ts` — shapes of Firestore song/index documents.
- `src/lib/components/ui/` — shadcn-svelte components (bits-ui, Tailwind v4, configured in `components.json`); prefer these over new primitives. App components live directly in `src/lib/components/`.

All Firebase resources use region `europe-west3` (Firestore in `europe-central2`). PCO secrets are Firebase secrets (`functions/src/config/secrets.ts`) and App Hosting secrets (`apphosting.yaml`).

## Workflow

Develop on a feature branch and open a PR to `main`; merging deploys automatically to Firebase App Hosting.
