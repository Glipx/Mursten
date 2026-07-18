# Mursten

**Udlejnings- & formueoverblik**

En dansk regnemaskine til udlejningsejendomme, boligøkonomi og formueoverblik — bygget som en interaktiv prototype/klikbar spec, med henblik på at blive til en rigtig Android-app på Google Play.

![Mursten-ikon](icon.png)

## ⚠️ Status: prototype, ikke en udgivet app

Dette er **ikke** en færdig Android-app. Det er en selvstændig HTML/CSS/JavaScript-fil, der kører direkte i en browser — bygget til at teste og validere beregningslogik, UX-flow og features, før de bygges som en rigtig native app.

Det er nu klar til at blive brugt som spec/reference, mens der oprettes en Google Play-udvikler­konto og det videre arbejde planlægges.

## Features

- **Udlejning** — beregn cashflow på en udlejningsejendom: realkredit- og banklånsopdeling (fast 80 %-loft på realkredit), tinglysningsafgift efter 2026-satser, driftsomkostninger, skat (privat/virksomhed), og en "1. år vs. efterfølgende år"-visning der adskiller engangs­omkostninger fra løbende drift
- **Formue** — samlet overblik over friværdi i bolig og udlejningsejendom, øvrige investeringer (aktier/ETF/obligationer/kontant), og en 1-års fremskrivning der trækker cashflow direkte fra Portefølje-fanen
- **Portefølje** — gem flere udlejningsejendomme, se dem samlet og hver for sig, rediger eller slet dem igen, og se fuld detalje for hver ejendom i en skrivebeskyttet oversigt
- **Del/eksport** — del nøgletal via telefonens indbyggede deling, eller udskriv/gem som PDF
- **Mursten Plus** — en indbygget freemium-model (2 ejendomme gratis, betal for ubegrænset) som eksempel på en monetiseringsstrategi

## Sådan bruges den

Åbn `index.html` direkte i en browser — ingen installation, ingen server, ingen netværksadgang krævet. Alle beregninger sker lokalt.

Data gemmes automatisk via browserens `localStorage`, når filen køres uden for Claude. (Køres den som et Claude-artifact, bruges Claude's egen lagring i stedet — begge dele er indbygget, og filen vælger selv den rigtige automatisk.)

### Valgfrit: GitHub Pages

Vil du have et delbart preview-link uden at nogen skal downloade filen, kan du aktivere **GitHub Pages** for dette repo (Settings → Pages → Deploy from branch → main). Så bliver `index.html` automatisk tilgængelig på en `github.io`-adresse.

## Hvad mangler der til en rigtig Google Play-udgivelse?

- **Native ombygning** — enten en Kotlin/Jetpack Compose-app fra bunden, eller en WebView-indpakning af denne fil
- **Rigtig lokal database** — fx Room/SQLite i stedet for `localStorage`
- **Rigtig betaling** — "Mursten Plus" er i dag en funktionel gratis-grænse med besked, men ikke koblet til noget betalingssystem; skal kobles til Google Play Billing
- App-ikon i alle påkrævede størrelser (dette repo har kun ét 512×512-ikon som udgangspunkt)
- Screenshots, Play Store-beskrivelse, privatlivspolitik
- Test på rigtige enheder og skærmstørrelser
- Årlig gennemgang af hardcodede satser (se nedenfor)

## Om satserne

Appen bruger 2026-satser for tinglysningsafgift, realkredit-belåningsloft m.m. — det fremgår af et lille badge i appens header ("Satser: 2026"), så det altid er tydeligt, selv hvis appen ikke opdateres. Disse satser bør tjekkes og opdateres manuelt hvert år.

## Licens

Alle rettigheder forbeholdt. Se [LICENSE](LICENSE).

*(Denne licens er valgt som standard, fordi projektet indeholder en påtænkt kommerciel model — "Mursten Plus". Skift gerne til en åben licens som MIT, hvis du hellere vil gøre koden frit tilgængelig for andre.)*
