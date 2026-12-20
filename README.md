# Vedic matchmaking in a Next.js app

Ashtakoot Guna Milan out of 36, with the Rajju and Vedha checks shown beside the score, from the [Asterwise API](https://asterwise.com) via its TypeScript SDK. One server action, one form, no client-side key.

Tutorial: [asterwise.com/blog/nextjs-vedic-matchmaking](https://asterwise.com/blog/nextjs-vedic-matchmaking/)

## Run it

```bash
git clone https://github.com/asterwise/nextjs-vedic-matchmaking
cd nextjs-vedic-matchmaking
npm install
cp .env.example .env.local   # paste a key from https://asterwise.com/dashboard (free: 500 calls a month)
npm run dev                  # http://localhost:3000
```

`npm run smoke` calls the same endpoint once from the command line and prints the score, the points for each koota and whether the response carried Asterwise's signature header.

## How it works

- `src/lib/asterwise.ts` builds one SDK client from `ASTERWISE_API_KEY`. It is imported only by server code, so the key never ships to the browser.
- `src/app/actions.ts` is a server action. It reads the two people from the form, calls `matchmaking()` with `person1` (groom in the classical method) and `person2` (bride), and returns either the typed response or an error message.
- `src/app/page.tsx` renders the form with `useActionState`, then the score, the Rajju and Vedha line, the eight kootas, and the narrative.

Birthplaces are geocoded by the API, so a city name is enough. Leave the time blank and the API uses a sunrise chart for that person and sets `birth_time_provided: false`; Moon-based kootas stay exact, ascendant-based checks become approximate.

## What the response contains

| Field | Meaning |
|---|---|
| `total_score` | Guna Milan points out of 36 |
| `kootas` | Points per koota, keyed by fixed id: `varna`, `vashya`, `tara`, `yoni`, `graha_maitri`, `gana`, `bhakoot`, `nadi` |
| `classical_vetoes` | `has_veto`, `exception`, `rajju` and `vedha` (each with `present`, `counted` and `description`; `rajju` also has `rajju_type`), `veto_note` |
| `doshas`, `dosha_cancellations` | Varna, Bhakoot and Nadi doshas and their cancellations |
| `mangal_compatibility` | Manglik status of each person and the match status |
| `supplementary_checks` | Mahendra and Stree Deergha |
| `compatibility_narrative` | `overall`, `strengths[]`, `concerns[]`, `recommendation` |

Rajju and Vedha are shown beside the score, never folded into it: they are South Indian porutham checks, not koota points. They follow Kalaprakasika (1917), whose sign-lord exception can set them aside, and the page says in words which exception held. `has_veto` is true only when one still counts. Background: [Rajju and Vedha in kundli matching](https://asterwise.com/blog/rajju-vedha-kundli-matching/).

## Stack

Next.js 16 (App Router, server actions), React 19, the `asterwise` TypeScript SDK (generated from the API's OpenAPI document). MIT licensed.
