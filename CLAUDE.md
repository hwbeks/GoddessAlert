# GoddessAlert — landingspagina

Losse HTML-repo (geen React), gehost op Vercel. Bestanden: `index.html`, `terms.html`, `privacy.html`, `affiliates.html`, `content-generator.html`.

## Bijzondere bestanden

- **`affiliates.html`** — al opgezet affiliate/partnerprogramma ("Help men show up. Earn while you do.") met recurring commissie op de €4,99/€29,99-abonnementen. Niet eerder genoemd in de chatgeschiedenis-analyse, dus mogelijk vergeten feature.
- **`content-generator.html`** — interne tool met een "Generate content"-knop, vermoedelijk voor marketing-/social-content, niet klantgericht.

## Stijl (sinds 2026-12-08 live)

Zakelijke stijl van de app: navy, lichtgrijs en wit; Inter; Source Serif 4 alleen voor Romeinse cijfers (stappen I-IV, The Code I-VII).
- `tokens.css`: de enige plek voor kleuren en lettertypen, gelijk aan `src/theme.js` van de app. Kleur aanpassen = hier.
- Sinds 2026-12-12 (feedback testgebruiker): knoppen, iconen en actieve staat in helder blauw `--accent` #1F5BD8; `--navy` alleen nog voor tekst en de donkere blokken. De app heeft daarnaast een oranje signaalkleur (`--signal`), op de site nog niet gebruikt.
- `site.css`: stijl van `index.html`. `legal.css`: stijl van `terms.html` en `privacy.html`. Beide gebruiken `tokens.css`.
- Iconen: inline SVG-sprite bovenaan `index.html`, dezelfde lijnset als `Icon.jsx` in de app. Geen emoji.
- Grids met vaste kolommen per breedte (geen `auto-fit`), zodat er nooit één kaart alleen op een rij valt.
- Tekstkeuzes van de founder: "Attention score" (niet health score), "Attention tips" en "Up to one concrete tip a day" (niet "daily"). De 10%-winstbelofte blijft staan (er is nog geen winst); bij winst vastleggen wat "profits" is (nettowinst).
- Nog in de oude stijl: `affiliates.html` en `content-generator.html` (intern).
- `goddessalert.com` stuurt door naar `www.goddessalert.com` (307); controleer live met `curl -L`.
- De founder pusht deze repo via GitHub Desktop (toegevoegd 2026-12-08). Dit bestand staat in git, zodat GitHub Desktop het niet meer wegzet bij het wisselen van branch.
