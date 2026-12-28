# CLAUDE.md – Vonnies Wax & Slijp Service website

Lees dit bestand helemaal voordat je iets aanpast. Het is de enige bron van waarheid voor merk, teksten, feiten en werkwijze.

## Wat is dit

Een statische website (één pagina) voor **Vonnies Wax & Slijp Service**: Jeroen waxt, slijpt en vult ski’s en snowboards met de hand, vanuit huis in Ridderkerk. Michelle beheert de site samen met Claude Code. De site draait op **GitHub Pages**; er is geen build-stap, geen framework, geen npm.

```
index.html        de hele pagina (HTML + JSON-LD bedrijfsgegevens in <head>)
css/style.css     alle opmaak, incl. dark mode
js/main.js        mobiel menu + keuzehulp (wax/slijpadvies) + de meebewegende sliert + eigen bezoekers-/klikteller
worker/           Cloudflare Worker + databaseschema van de klikteller (staat niet online, zie "Bezoekers en klikken")
_config.yml       bepaalt wat GitHub Pages NIET publiceert (CLAUDE.md, README.md, docs/, tools/, brand/, worker/)
img/              foto's (webp), logo, favicon, deelafbeelding
brand/            logo-bestanden, merkverhaal en kleurcodes (alleen lokaal: staat in .gitignore, niet publiceren of aan linken)
docs/content.md   achtergrond: wax- en slijpgegevens zoals op de intake-posters
tools/            hulpscript om nieuwe foto's webklaar te maken
robots.txt, sitemap.xml
```

Lokaal bekijken: `python3 -m http.server 8000` in de repo-map en open http://localhost:8000.

## Feiten (alleen aanpassen als Michelle of Jeroen het zegt)

- Naam: Vonnies Wax & Slijp Service
- Slogan (huidig): **“Aan de spullen mag het niet liggen”**. Oudere slogan “Op wedstrijdniveau voor iedereen” mag als ondertekst.
- Adres: Vossiusstraat 34, 2984 GS Ridderkerk
- Telefoon/WhatsApp: 06 16 75 50 14 (`+31616755014`, WhatsApp-link `https://wa.me/31616755014`)
- **WhatsApp is het voorkeurskanaal**; bellen is secundair.
- E-mail: jeroen@vonnieswaxenslijpservice.nl
- Instagram: @vonnieswaxenslijp (`https://www.instagram.com/vonnieswaxenslijp`)
- Afgeven/ophalen: maandag en donderdag 18.00–20.00 uur, of op afspraak. Haal- en brengservice op aanvraag.
- 13 jaar ervaring (stand 2026). Toon dit nooit als een los groot cijfer (leest als leeftijd).
- Vonnies **verkoopt geen materiaal**, maar zegt eerlijk wanneer iets niet meer te repareren of niet meer veilig is.
- Wax: fluorvrije wax van **ARC** (Italië). Niet “Arctec” schrijven.

### Prijzen

| Behandeling | Ski | Snowboard |
|---|---|---|
| Alleen waxen (hotwax, met de hand) | €20 | €25 |
| Waxen + slijpen | €35 | €35 |
| Waxen + slijpen + vullen (complete beurt) | €45 | €45 |
| Race Base-wax (incl. indoor, RB White) | +€2,50 | +€2,50 |
| Topsheetreiniging | +€2,50 | +€2,50 |

**Vonnies-muts: €30**, exclusief verzendkosten. Ophalen in Ridderkerk of laten opsturen; bestellen via WhatsApp. Kleuren: donkerblauw (navy)/geel, petrolblauw/lila, olijfgroen/zwart, roestrood/wit. De prijs staat op drie plekken in `index.html`: de verwijzing in de hero, het blok `#muts` en de ingevulde WhatsApp-tekst van de knop.

**Prijzen of openingstijden wijzigen? Pas ze op ALLE plekken aan:**
1. de prijstabel in `index.html` (`#prijzen`)
2. de JSON-LD in de `<head>` van `index.html` (`hasOfferCatalog`, `priceRange`, `openingHoursSpecification`)
3. `<meta name="description">` en `og:description` (noemen “vanaf €20” en de avonden)
4. `PACK` in `js/main.js` (keuzehulp noemt €35/€45) en de Race Base-toeslag in `render()` (+€2,50 bij RB-wax)
5. de Race Base-kop in “Welke wax?” en de FAQ “Welke wax gebruik je?” (HTML én JSON-LD)
6. “Zo werkt het” en het contactblok (openingstijden)

## Merk en vormgeving

- Look & feel: **90’s met een moderne twist**. Handtekening: zwarte, vette hoofdletters met een **paarse verschoven schaduw** (`.shout`, `text-shadow: .07em .07em 0 var(--purple)`).
- Lettertype: **Poppins** (Google Fonts), gewichten 400–900.
- Kleuren (tokens op `:root` in `css/style.css`):
  - geel `#FFEA17` – logo-cirkel, labels, knoppen, het blok “Het verschil”
  - zwart `#0B0710` – tekst
  - paars `#9D33D6` – schaduwen, randen, sliert; woordmerk-paars `#9502F6`
  - lavendel `#EFDFF9` – achtergrond; lichte sliert `#D9B8F0`; vlakken `--panel #f7effc`
- Alle vakjes hebben dezelfde stijl: `--panel`-achtergrond + `2.5px solid var(--purple)`. Geen nieuwe kaartstijlen verzinnen.
- Alles lijnt uit op de volle breedte van `.wrap` (max 1080px incl. padding). Geen losse `max-width` op blokken; alleen lopende tekst krijgt een regellengte (`ch`).
- Gele labels op foto’s: `figcaption` (geel, zwarte rand, paarse schaduw).
- De sliert (`#trail` in `js/main.js`) loopt over de hele pagina en wordt paars ingetekend tijdens het scrollen. Content staat er met `z-index:1` boven.
- Dark mode: kleuren altijd via tokens; donkere waarden staan onder `@media (prefers-color-scheme: dark)` en `[data-theme="dark"]`. Nieuwe kleuren dus als token toevoegen, op beide plekken.
- Respecteer `prefers-reduced-motion` (sliert en animaties).

## Tone of voice en taal

- **Correct Nederlands**, jeugdig maar professioneel. Stoer, eigenwijs, no-nonsense. Niet te zakelijk, niet te gelikt, niet té grappig.
- De site spreekt in de **ik-vorm van Jeroen**. Uitzonderingen: knoppen en contactkoppen noemen hem bij naam (“App Jeroen”, “Vragen? Contact Jeroen”), zodat bezoekers weten wie ze appen.
- Spreek de bezoeker aan met **je/jij**.
- Typografie: gebruik **’** als apostrof (ski’s, zo’n) en “ ” als aanhalingstekens in zichtbare tekst. Rechte quotes alleen in code.
- Schrijf “wedstrijdniveau” als één woord.
- Inhoud moet kloppen met de praktijk: in poeder doen scherpe kanten er weinig toe; check of een claim technisch klopt voordat je hem plaatst.

## Foto’s

- Nieuwe foto’s altijd via `tools/optimaliseer_fotos.py` (webp, max 1400px, kwaliteit ~76). Doel: <250 KB per foto.
- Bestandsnaam beschrijvend en met zoekwoorden, kleine letters met streepjes: `snowboard-hotwax-werkplaats.webp`.
- Altijd `width`, `height`, `alt` (Nederlands, beschrijvend) en `loading="lazy"` (behalve boven de vouw).
- Mensen op foto’s die niet Jeroen zijn: alleen met hun toestemming.
- Foto-raster: `.photos` met klassen `p1`–`p6` (werkplaats; `p5`/`p6` zijn de twee staande hotwax-foto’s naast elkaar) en `m1`–`m5` (op de berg); grid van 6 kolommen, mobiel 2.

## SEO (niet slopen)

- De **H1** is de regel “Ski’s en snowboards waxen en slijpen in Ridderkerk”; de slogan is bewust géén H1. Er is precies één H1.
- `<title>`, meta description, Open Graph-tags en `canonical` staan in de `<head>`.
- JSON-LD `LocalBusiness` moet altijd gelijk lopen met de zichtbare feiten (adres, tijden, prijzen). Google vergelijkt dit ook met het Google Bedrijfsprofiel: houd naam, adres en telefoon overal identiek.
- Werk `sitemap.xml` (`lastmod`) bij na inhoudelijke wijzigingen.
- **Geen verborgen tekst** (witte tekst, `font-size:0`, `left:-9999px` e.d.): Google ziet dat als spam. Tekst alleen voor screenreaders krijgt de klasse `.sr-only`.
- **Interne bestanden blijven offline.** GitHub Pages bouwt met Jekyll; `_config.yml` sluit interne bestanden uit. Nieuw intern bestand of nieuwe map? Zet hem in de `exclude`-lijst. Zet geen `.nojekyll` terug, want dan wordt alles weer gepubliceerd.
- Na grote wijzigingen: test op https://search.google.com/test/rich-results en https://validator.schema.org.

## Werkwijze

1. Kleine, duidelijke commits in het Nederlands, bijv. `Prijs complete beurt naar €50`.
2. Werk op `main` voor kleine tekstwijzigingen; gebruik een branch + pull request voor grotere ombouw.
3. Check vóór elke commit:
   - pagina laadt lokaal zonder fouten in de console
   - desktop (1280px) en mobiel (390px) bekeken
   - licht én donker thema bekeken
   - prijzen/tijden overal gelijk (zie lijst hierboven)
   - geen kapotte afbeeldingen, alle `img` hebben `alt`
4. Geen externe scripts of trackers toevoegen zonder overleg (privacy + snelheid). De eigen klikteller (zie "Bezoekers en klikken") is afgestemd met Michelle.
5. **CSS of JS aangepast? Verhoog het versienummer** achter `css/style.css?v=…` en `js/main.js?v=…` in `index.html` (gebruik de datum, bijv. `?v=20261118`). GitHub Pages laat browsers bestanden 10 minuten bewaren; zonder nieuw versienummer krijgen bezoekers na een release de nieuwe HTML met de oude CSS/JS, en dan werkt bijvoorbeeld het menu niet.

## Bezoekers en klikken (eigen teller, sinds 26-11-2026)

Geen Google Analytics of andere externe tracker: een eigen teller zonder cookies en zonder opgeslagen IP-adressen. Daardoor is geen cookiebanner nodig en hoeft de CSP niet aangepast te worden (`connect-src 'self'`).

- `js/main.js` (onderste blok) stuurt met `navigator.sendBeacon` meldingen naar `/api/e`. Alleen op het echte domein; op localhost logt hij ze met `console.debug('[meting]', …)`.
  - `bezoek`: elke paginaweergave (`label` = pad, `ref` = domein waar de bezoeker vandaan kwam; staat er een bekende AI-tool in `?utm_source=`, zoals `chatgpt.com`, dan telt die als bron, sinds 28-12-2026)
  - `klik`: elke link of knop (`label` = whatsapp, whatsapp-advies, bellen, mail, instagram, maps, `menu #…`, `link #…` of extern domein; `section` = waar op de pagina; `tekst` = knoptekst). Ook `menuknop`.
  - `keuzehulp`: ingevulde keuzehulp als `gear/when/level`, bijv. `board/mid/sport`
  - `gezien`: een sectie is in beeld gekomen (één keer per paginaweergave), dus hoe ver mensen scrollen
- Cloudflare Worker **`vonnies-stats`** (route `*vonnieswaxenslijpservice.nl/api/e`, fail open, workers.dev-adres uit) schrijft ze naar D1-database **`vonnies-stats`** (EU-jurisdictie, binding `DB`). Hij weigert andere origins, negeert bots en kent per dag een anonieme bezoekerscode toe (hash met een dagzout dat de volgende dag wordt weggegooid).
- **Eigen bezoeken uitsluiten** (sinds 03-12-2026): open één keer `https://vonnieswaxenslijpservice.nl/?niettellen` op elk eigen apparaat/browser. Dat zet de vlag `vonnies-niet-tellen` in localStorage; daarna stuurt die browser niets meer. Weer meetellen: `?weltellen`. Werkt niet in privévensters en verdwijnt als je de sitegegevens wist. Bezoeken van vóór 03-12-2026 zijn niet achteraf te scheiden.
- Beveiliging: rate limiting rule **“Limiet klikteller /api/e”** (Security → Security rules; max. 20 verzoeken per 10 seconden per IP, daarna 10 seconden blokkade; de enige gratis rate-limitregel). Workers Logs staan **uit** voor de Worker, zodat Cloudflare geen verzoekgegevens (zoals IP-adressen) van de teller bewaart.
- Broncode staat in `worker/stats-worker.js` en `worker/schema.sql`. **De Worker wordt niet automatisch gedeployed**: na een wijziging de code in het Cloudflare-dashboard (Workers & Pages → vonnies-stats → Edit code) plakken of typen en op Deploy drukken.
- Nieuwe knop of sectie? Geen extra code nodig: links en `section[id]` worden automatisch gemeten. Geef een nieuwe sectie wel een `id`.
- Cijfers bekijken: Cloudflare → Storage & databases → D1 → vonnies-stats → Console. Voorbeelden:
  - bezoekers per dag: `SELECT substr(ts,1,10) AS dag, count(*) AS weergaven, count(DISTINCT visitor) AS bezoekers FROM events WHERE type='bezoek' GROUP BY dag ORDER BY dag DESC;`
  - waar wordt op geklikt: `SELECT label, section, count(*) AS n FROM events WHERE type='klik' GROUP BY label, section ORDER BY n DESC;`
  - bezoekers via AI-tools: `SELECT ref, count(*) AS n FROM events WHERE type='bezoek' AND (ref LIKE '%chatgpt%' OR ref LIKE '%openai%' OR ref LIKE '%perplexity%' OR ref LIKE '%gemini%' OR ref LIKE '%copilot%' OR ref LIKE '%claude%' OR ref LIKE '%mistral%' OR ref LIKE '%grok%') GROUP BY ref ORDER BY n DESC;`
  - hoe ver scrollen mensen: `SELECT label, count(*) AS n FROM events WHERE type='gezien' GROUP BY label ORDER BY n DESC;`
- Gratis limiet D1: 100.000 schrijfacties per dag; ruim voldoende.

## Eerste keer opzetten (GitHub Pages)

```bash
git init -b main
git add .
git commit -m "Eerste versie website Vonnies"
gh repo create vonnies-website --public --source=. --push
gh api -X POST repos/{owner}/vonnies-website/pages -f "source[branch]=main" -f "source[path]=/"
```

Eigen domein koppelen, zodra het domein vastligt:
1. Maak een bestand `CNAME` in de root met alleen de domeinnaam, bijv. `vonnieswaxenslijpservice.nl`.
2. Zet bij de domeinregistrar A-records naar 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 en een CNAME `www` naar `<gebruikersnaam>.github.io`.
3. Zet in GitHub → Settings → Pages “Enforce HTTPS” aan.

## Openstaande punten

- [x] **Domein bevestigd:** `vonnieswaxenslijpservice.nl`, geregistreerd bij Versio (DNS ook bij Versio). `CNAME`-bestand staat in de repo.
- [x] DNS bij Versio wijst naar GitHub Pages (4× A, 4× AAAA, `www` CNAME naar `vonnies.github.io`); HTTPS-certificaat goedgekeurd en “Enforce HTTPS” staat aan (16-11-2026). **Let op:** de e-mail draait via iCloud. Laat de MX-, TXT- (`apple-domain`, `v=spf1`) en eventuele `sig1._domainkey`-records altijd staan.
- [x] Hotwax-foto’s toegevoegd aan de foto-impressie (`p5`, `p6`).
- [x] Websitelink in de Instagram-bio gezet.
- [x] Google Bedrijfsprofiel aangemaakt. Houd naam, adres en telefoon daar altijd gelijk aan deze site.
- [x] **Cloudflare (gratis) staat vóór GitHub Pages** (19-11-2026). De nameservers bij Versio zijn `bill.ns.cloudflare.com` en `carol.ns.cloudflare.com`: **DNS-wijzigingen doe je voortaan in Cloudflare, niet bij Versio.** De domeinregistratie blijft bij Versio. Instellingen: SSL Full (strict), Always Use HTTPS, en de Response Header Transform Rule “Security headers” (HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, CSP; Access-Control-Allow-Origin wordt verwijderd). Score op securityheaders.com: A+. Zie `docs/cloudflare-stappenplan.md`.
  - De CSP staat op twee plekken: in de Transform Rule in Cloudflare én als meta-tag in `index.html`. Nieuwe externe bron (font, embed, script)? Pas ze **allebei** aan. Geen inline `style="…"` of inline scripts toevoegen, want die blokkeert de CSP.
- [x] DNSSEC staat aan via Cloudflare (DS key tag 2371, sleutel ingevuld bij Versio, gevalideerd 19-11-2026). **Let op:** ga je ooit weg bij Cloudflare, zet dan eerst DNSSEC bij Versio uit en wacht minimaal 2 uur voordat je de nameservers wijzigt.
