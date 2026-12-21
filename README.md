# Piano Picnic

A first music game for young players. Kids learn home and companion chords, read notes on the staff, train their ears, and scan a printed grand staff so the piano can play it back.

**Play:** [piano.codingagents.cc/v1](https://piano.codingagents.cc/v1)  
**Sheet reader:** [piano.codingagents.cc/v1/scan](https://piano.codingagents.cc/v1/scan)

[![CI](https://github.com/kennethteh90/piano-picnic/actions/workflows/ci.yml/badge.svg)](https://github.com/kennethteh90/piano-picnic/actions/workflows/ci.yml)

![Piano Picnic](public/og.png)

## What it does

Five games share one sampled piano:

- **Learn.** Meet five key families, hear each chord whole or note by note, then build it.
- **Find a note.** Read one note on the treble staff and tap the matching key.
- **See a chord.** Read all three notes of a chord and build it.
- **Hear a chord.** Listen, then rebuild the chord from sound, with progressive hints.
- **Name it.** Hear a note, a home chord, or a short journey, then name what you heard.

The **sheet reader** at `/v1/scan` photographs a grand staff, reads the notes, and plays them back with the same piano. On-device recognition is the fallback. Enhanced read sends a compressed image to the Worker, which calls Gemini and never exposes the API key to the browser.

The release lives at `/v1`. `/` redirects there.

### Challenge levels

- **Seedling** keeps note names on screen, deals questions in order, and lets hints show the answer.
- **Explorer** hides the names, shuffles the deck once, and lets each hint name one missing note. The same shuffle repeats so the set can be learned.
- **Superstar** blanks the piano labels, reshuffles after every pass with no immediate repeat, and allows one hint that never names a key.

Keyboard shortcuts while answering: `C` hears the chord, `N` hears the notes one by one, `H` asks for a hint, and `Enter` checks.

## Architecture

The app is [vinext](https://github.com/cloudflare/vinext) (Next.js-style React Server Components on Vite) deployed to Cloudflare Workers.

| Path | Purpose |
| --- | --- |
| `app/v1/` | Game and sheet-reader UI |
| `app/lib/music-theory.ts` | Chord data, keyboards, shuffling, note helpers |
| `app/lib/sheet-*.ts` | Staff geometry, recognition, playback, vision client |
| `app/api/sheet-vision/` | Server-side Gemini/OpenAI scan, rate-limited per IP |
| `worker/index.ts` | Cloudflare Worker entry |
| `tests/` | Unit, property-based fuzz, and Worker integration tests |

Piano sounds come from the [smplr](https://github.com/danigb/smplr) sampler, which loads CC0 samples at runtime. No audio files ship with this repo.

Anonymous game events and sanitized error reports go to `/api/analytics` and `/api/errors`. There are no cookies and no accounts. Emails and URLs in error text are redacted. Sheet-scan rate limits use a Cloudflare KV namespace; raw images are not stored.

## Quick start

Requires Node.js `>=22.13.0` (Node 24 recommended).

```bash
npm ci
npm run dev      # local dev server
npm test         # typecheck + lint + unit + fuzz + integration tests
npm run build    # production build into dist/
```

Enhanced sheet read needs `GEMINI_API_KEY` on the Worker. Without it, `/v1/scan` still works with on-device recognition. See [docs/sheet-vision-api.md](docs/sheet-vision-api.md).

## Testing

```bash
npm run test:unit         # chords, staff geometry, sample coverage, sheet helpers
npm run test:fuzz         # property-based fuzzing via fast-check
npm run test:integration  # builds, then exercises the real Worker output
npm run audit             # production dependency audit
```

Integration tests import the built server bundle from `dist/server/index.js` and call its Worker `fetch` handler, asserting on rendered HTML, status codes, and metadata. Fuzz tests generate hostile inputs for shuffle logic and the return-path sanitizer.

CI runs lint, typecheck, tests, and the production audit on every push and pull request. A push to `main` also runs CD, which deploys to Cloudflare Workers.

## Deploying

Production is the Worker behind `piano.codingagents.cc`. CD needs repository secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`. Optional ChatGPT Sites hosting is documented in [docs/hosting.md](docs/hosting.md).

## Attribution

- Upright: **"Upright Piano, Yamaha"** from the [Versilian Community Sample Library](https://versilian-studios.com/vcsl/) by Versilian Studios, licensed [CC0](https://creativecommons.org/publicdomain/zero/1.0/), served as ogg/m4a by the [smpldsnds mirror](https://github.com/smpldsnds/sgossner-vcsl).
- Grand: public-domain Steinway samples released by Akai, mapped as [Splendid Grand Piano](https://github.com/sfzinstruments/SplendidGrandPiano).
- Organ: the drawbar organ from the [MusyngKite](https://github.com/gleitz/midi-js-soundfonts) General MIDI soundfont, licensed [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
- Sampler: [smplr](https://github.com/danigb/smplr) (MIT).
- Framework: [vinext](https://github.com/cloudflare/vinext), [Vite](https://vite.dev), [React](https://react.dev), Tailwind CSS 4.

## License

[MIT](LICENSE). The bundled game code is MIT. Upright and grand samples are public domain; the organ soundfont is CC BY-SA 3.0.

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md). Version history is in [RELEASES.md](RELEASES.md).
