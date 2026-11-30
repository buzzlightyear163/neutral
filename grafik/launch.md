# NEUTRAL · launch-kort för Montra

Launcha på montramarkets.xyz/launch. Allt på kortet låses vid launch: namn, symbol, bild, beskrivning och länkar. Domänen och X-kontot måste alltså vara klara innan.

## Fälten

| Fält | Värde |
|---|---|
| Name (max 48) | NEUTRAL |
| Symbol (max 16) | NEUTRAL |
| Image (max 2 MB) | pfp.png (1,4 MB) |
| Website | https://holdneutral.xyz |
| X | https://x.com/HoldNeutral |

**Description (max 600, 298 tecken):**

Every bag on Montra is priced in HYPE, so every bag is two bets: the coin and HYPE. NEUTRAL is the hedge desk for Montra holders. Paste a wallet, see your HYPE exposure and get the exact Hyperliquid short that takes it out. Read-only, live data, nothing to sign. Auto-hedge from Elysium comes next.

## Inställningar

| Inställning | Val | Varför |
|---|---|---|
| Creator fee | 3 % | Creator-sidan blir 2,6 % (Montra tar 0,4 %). Det räcker för att både köpa tillbaka och driva produkten, utan att kännas dyrt för traders. |
| Vart avgiften går | Creator-wallet (din egen) | Avgifterna köper tillbaka $NEUTRAL och betalar data, hosting och auto-hedge-bygget. Hooken är verktyget, inte "pays holders". |
| Anti-snipe | 30 s | Tar bort de första bot-köpen utan att straffa riktiga köpare längre än nödvändigt. Försäljningar och ditt eget första köp betalar det aldrig. |

Avgiften kan sänkas senare men aldrig höjas, och vart den går kan inte ändras efter launch.

## Innan du launchar

1. Köp holdneutral.xyz och lägg den på Vercel-projektet "neutral" (eller säg till så kopplar jag den).
2. Skapa @HoldNeutral på X och lägg in bio, pfp och banner.
3. Sök en sista gång på Montra efter NEUTRAL så att ingen har tagit namnet.

## Efter launch

Skicka CA:n. Då fyller jag i CONFIG.ca, bygger och pushar, och lampan på sajten går över till Live. CA:n postas som svar under launch-inlägget, inte i själva inlägget. Tagga @Enter_Elysium och @MontraXYZ i launch-inlägget.
