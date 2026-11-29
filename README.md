# Webbdev Studio — webbdev.se

Sajten för Webbdev Studio: Next.js 16 (App Router, Turbopack), React 19,
TypeScript och Tailwind CSS 4. Hostas på Vercel och deployas automatiskt vid
push till `main`.

## Kom igång

```bash
npm install
npm run dev     # http://localhost:3000
npm run build   # produktionsbygge
npm run lint
```

## Struktur

- `app/` — routes. Svenska sidor ligger i roten (`/priser`, `/tjanster` …), engelska under `/en`.
- `app/components/Home.tsx` — startsidan (server-renderad, delas av `/` och `/en`).
- `app/i18n/dictionary.ts` — synlig text på svenska och engelska.
- `app/blogg/posts.ts`, `app/portfolio/cases.ts`, `app/webbutveckling/orter.ts` — innehåll för blogg, kundcase och lokala landningssidor.
- `app/api/` — kontaktformulär, chatt-lead och AI-chatt. Delad säkerhetslogik (origin-kontroll, rate-limit) i `app/api/_lib/`.
- `app/sitemap.ts` — uppdatera datumen i `updated` när en sidas innehåll ändras.
- `assets/originals/` — kundens originalbilder (deployas inte).
- `docs/conversion-measurement.md` — vilka analytics-händelser som skickas.

## Miljövariabler

| Variabel | Krävs | Används till |
| --- | --- | --- |
| `RESEND_API_KEY` | ja | Mejl från kontaktformulär och chatt-leads |
| `RESEND_FROM` | nej | Avsändaradress för mejlen |
| `ANTHROPIC_API_KEY` | ja | AI-chatten |
| `NEXT_PUBLIC_SITE_URL` | nej | Kanonisk URL (standard `https://www.webbdev.se`) |
| `KV_REST_API_URL` + `KV_REST_API_TOKEN` | rekommenderas | Delad rate-limit via Upstash Redis (Vercel Marketplace → Upstash). `UPSTASH_REDIS_REST_URL`/`UPSTASH_REDIS_REST_TOKEN` fungerar också. Utan dem räknas träffar per serverless-instans. |
| `CHAT_DAILY_LIMIT` | nej | Max antal chattmeddelanden per dygn för hela sajten (standard 400) |
