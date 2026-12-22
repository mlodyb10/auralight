# Aura Lights

Strona inteligentnego oświetlenia Aura: funkcje, cennik, symulator światła i strona promocyjna z zapisami.

**Na żywo:** https://auralight.vercel.app

## Technologie

Next.js, React, TypeScript, Tailwind CSS, Framer Motion, Lenis, Remotion (wideo), Vercel KV (zapisy)

## Uruchomienie

```bash
npm install
npm run dev
```

Strona działa pod http://localhost:3000. Zapisy na `/promo` potrzebują bazy Vercel KV, czyli zmiennych `KV_REST_API_URL` i `KV_REST_API_TOKEN` w pliku `.env.local`.

## Gdzie co jest

| Co | Miejsce |
|---|---|
| Podstrony (funkcje, cennik, symulator, promo, kontakt) | `app/` |
| Zapisywanie e-maili z promocji | `app/promo/actions.ts` |
| Sekcje i elementy strony | `components/` |
| Krótkie animacje wideo (Remotion) | `remotion/` |
| Film reklamowy (osobny projekt Remotion) | `remotion-ad/` |
| Plany i projekty funkcji | `docs/` |

Film reklamowy:

```bash
cd remotion-ad
npm install
npm run render
```

Gotowy plik trafia do `remotion-ad/out/aura-reel.mp4`.
