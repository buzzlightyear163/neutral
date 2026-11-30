Kategori: verktyg för traders (hedge-kalkylator)
Tagline: Hold the coin. Not the HYPE.
Plattform: Montra (Elysium)
CA: (fylls i vid launch)   Domän: holdneutral.xyz   X: @HoldNeutral
Stil: montrakit · split · arctic · inter · field
Montra: tier 3 % · creator-wallet · anti-snipe 30 s

## Vad som är riktigt / larp

Riktigt (live, gratis data, ingen nyckel):
- Exposure-koll: läser en Elysium-wallets Montra-bags via `api.montramarkets.xyz/api/wallets/{wallet}/holdings` och delar upp per quote (HYPE / KNTQ / MONTRA).
- Hedge-desk: short-storlek i HYPE och USD (hedge 0–100 %, 1–5x), margin, likvidationspris (isolerad short), funding per dag. HYPE-pris, funding, open interest och max hävstång från `api.hyperliquid.xyz/info` (metaAndAssetCtxs).
- Stress-test: −30 % till +30 %, ohedgad mot hedgad.
- Delningskort "My HYPE exposure" (PNG, utan walletadress) och Post on X.
- Live-siffror: HYPE-pris, funding per år, open interest och andelen av Montras trending topp 50 som prissätts i HYPE.

Larp (märkt Planned på sajten):
- Auto-hedge on-chain från Elysium efter HyperCore-uppgraderingen.
- Holders av $NEUTRAL får auto-hedge utan avgift, övriga betalar en liten avgift som köper tillbaka $NEUTRAL.

## Fyll i vid launch   (CONFIG överst i index.html: ca, x)

- `ca`: Montra-CA:n (gemener går bra)
- `x`: https://x.com/HoldNeutral

## Kolla efter deploy  (lampan, Montra-flödet, typsnitt, og-bild på X)

- Lampan på sidan säger Preview före launch och Live när CA:n är ifylld. Desk-lampan säger Live när Hyperliquid svarar.
- Tejpen med Montra-tokens laddar, siffrorna i "What the hedge costs" är live.
- Inter och JetBrains Mono syns.
- og-bilden visas när länken klistras in på X.

## Mappar

- `index.html`, `docs.html`, `fonts/`, `og.png`, `fav.png`: sajten (Vercel, Framework Other, ingen build)
- `grafik/`: cfg.json, out/ (pfp, banner, launch, og, fav) och launch.md
