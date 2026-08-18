# Mursten

**Udlejnings- & formueoverblik**

En dansk regnemaskine til udlejningsejendomme, boligøkonomi og formueoverblik — bygget som en Progressive Web App (PWA) og pakket som en Android-app (TWA) til Google Play.

## 🚀 Status: under udgivelse til Google Play

Appen er færdigudviklet og testet, og er i gang med at blive udgivet på Google Play. Udviklerkontoen (organisation) er verificeret hos Google, app-pakken (AAB) er bygget og gennemgået, og de tekniske forudsætninger (Digital Asset Links, privatlivspolitik, butikstekst, skærmbilleder) er på plads.

Appen kan allerede nu bruges direkte i browseren eller installeres som en PWA fra:
**https://glipx.github.io/Mursten/**

## Features

- **Udlejning** — beregn cashflow på en udlejningsejendom: tre finansieringstyper (realkreditlån med fast 80%-loft + banklån, kontant køb, eller ét samlet "andet"-lån til fx privatlån/sælgerfinansiering), tinglysningsafgift efter 2026-satser, driftsomkostninger, skat (privat/virksomhed), og en "1. år vs. efterfølgende år"-visning der adskiller engangsomkostninger fra løbende drift
- **Formue** — samlet overblik over friværdi i bolig og udlejningsejendom(me), øvrige investeringer (aktier/ETF, obligationer, kontant, andet), og en 1-års fremskrivning der automatisk trækker cashflow *og* afdrag fra hver enkelt gemte ejendom i Portefølje-fanen
- **Portefølje** — gem et ubegrænset antal udlejningsejendomme, se dem samlet og hver for sig (med sin egen uafhængige "1. år / efterfølgende år"-vælger pr. ejendom, da de sjældent er købt samtidig), rediger eller slet dem igen, og se fuld detalje for hver ejendom i en skrivebeskyttet oversigt
- **Offline-first** — al data gemmes udelukkende lokalt på enheden. Ingen konto, ingen server, ingen sporing. En service worker gør appen fuldt funktionel uden internetforbindelse

Appen er **gratis og fuldt funktionel uden begrænsninger** — der er ikke (længere) nogen betalt "Plus"-version eller delefunktion indbygget.

## Sådan bruges den

**Som installeret app:** Google Play (link tilføjes ved udgivelse), eller installér direkte som PWA via browserens "Føj til startskærm" på https://glipx.github.io/Mursten/

**Som ren webside:** Åbn `index.html` direkte i en browser, eller besøg GitHub Pages-linket ovenfor — ingen installation, ingen server krævet.

## Teknisk opsætning (til udviklere)

- `index.html` — hele appen (HTML/CSS/JS i én fil)
- `manifest.json` — web app manifest til PWA-installation
- `service-worker.js` — netværk-først caching-strategi, med fallback til offline-brug
- `icon.png` / `icon-192.png` — app-ikoner
- `.well-known/assetlinks.json` (i det separate `glipx.github.io`-repo) — Digital Asset Links, bekræfter forbindelsen mellem denne hjemmeside og Android-app-pakken (`io.github.glipx.twa`)

Pakket til Android via [PWABuilder](https://www.pwabuilder.com), som en Trusted Web Activity (TWA).

## Resterende trin før fuld udgivelse

- Bekræfte at AAB'en targeter det Android API-niveau, Google kræver ved udgivelsestidspunktet (PWABuilders skabelon opdateres løbende — tjek inden endelig upload)
- Færdiggøre butiksopsætningen i Play Console (Data safety, indholdsvurdering, kategori)
- Eventuel fremtidig udvidelse: rigtig betalingsintegration (Google Play Billing), hvis en betalt "Plus"-version genintroduceres senere

## Om satserne

Appen bruger 2026-satser for tinglysningsafgift, realkredit-belåningsloft m.m. Disse bør tjekkes og opdateres manuelt hvert år.

## Licens

Alle rettigheder forbeholdt. Se [LICENSE](https://github.com/Glipx/Mursten/blob/main/LICENSE).
