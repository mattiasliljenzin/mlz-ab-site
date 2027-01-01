# MLZ AB:s hemsida

En statisk sida (bara HTML, CSS och bilder, inget byggsteg) för MLZ AB med
två spelsidor och en integritetspolicy per spel. Den behövs för att registrera
MLZ AB i Apple Developer Program som organisation: Apple kräver en publik
webbplats på en domän som hör till företaget.

| Sida | Fil |
|---|---|
| Företagssidan | `index.html` |
| Pyre och Nos: Glödvägen (hette Dragonäventyret; adressen ligger kvar, `/glodvagen/` skickar vidare hit) | `dragonaventyret/index.html` |
| Integritet, Glödvägen | `dragonaventyret/integritet.html` |
| Pyre och Nos: Draklekar | `draklekar/index.html` |
| Himlaskären (världen bakom spelen) | `himlaskaren/index.html` |
| Integritet, Draklekar | `draklekar/integritet.html` |
| Sagoboken som bläddringsbok (StPageFlip, MIT, `sagoboken/blad/page-flip.js`) | `sagoboken/blad/index.html` (sidorna är `bilder/saga/blad/NN.webp`, samma sidor som PDF:en) |
| Sagoboken: hela sagan ur Glödvägen att läsa högt | `sagoboken/index.html` (byggs av `bygg.py` i williams-game-projektets bilderbok; bilderna i `bilder/saga/`) |

Integritetssidornas adresser kan klistras in direkt i App Store Connect
("Privacy Policy URL"), till exempel `https://mlz-labs.com/dragonaventyret/integritet.html`.

Alla bilder är målningar och skärmbilder ur spelen, konverterade till WebP
(hela sidan är cirka 5 MB). Typsnitten (IM Fell English, Baloo 2) ligger i
`typsnitt/` med sina OFL-licenser. Det enda som hämtas från en annan server är
skriptet för Cloudflare Web Analytics, som räknar besök anonymt utan kakor
(statistiken finns i Cloudflare under Analytics & Logs → Web Analytics).

## Bilder och prestanda

- Stora bilder finns i flera bredder (`-480`, `-800`, `-1200`) och väljs med
  `srcset`, så mobilen hämtar små filer.
- Toppbilderna har en stående variant (`-mobil.webp`) för telefoner.
- Typsnitten är beskurna till latinska tecken och svenska bokstäver (cirka
  130 kB totalt).
- Delningsbilder för Facebook, Messenger och liknande ligger i `bilder/dela/`
  (1200x630).
- `sitemap.xml`, `robots.txt` och `404.html` ligger i roten.

- Studion heter MLZ Labs utåt (2027-01-01). Det juridiska namnet MLZ AB står i
  copyright, organisationsnummer och integritetspolicyerna, och i sidfoten.
- Studions logga (den hoprullade draken) ligger i `bilder/mlz/`: `logga.svg` är
  originalet, `logga-liten.webp` märket i sidhuvudet, `favicon.png` flikikonen.

## Titta på sidan lokalt

```sh
python3 -m http.server 8000
# öppna http://localhost:8000
```

## Lägga ut sidan på GitHub Pages

Sidan ligger i det här publika repot, med filerna direkt i roten.

1. I repot: **Settings → Pages → Build and deployment → Source: Deploy from a
   branch**, välj `main` och `/ (root)`, spara.
2. Efter någon minut ligger sidan på `https://mattiasliljenzin.github.io/mlz-ab-site/`.

## Koppla domänen mlz-labs.com

Apple vill att domänen hör till företaget, så köp den i MLZ AB:s namn (hos
till exempel Loopia, One.com eller Namecheap) med företagets organisationsnummer.

1. **Verifiera domänen på GitHub först** (skyddar mot att någon annan tar den):
   GitHub → din profil → **Settings → Pages → Add a domain**. GitHub visar en
   TXT-post som du lägger in hos domänleverantören och sedan klickar *Verify*.
2. **DNS hos domänleverantören** för huvuddomänen `mlz-labs.com`:

   | Typ | Namn | Värde |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | AAAA | @ | 2606:50c0:8000::153 |
   | AAAA | @ | 2606:50c0:8001::153 |
   | AAAA | @ | 2606:50c0:8002::153 |
   | AAAA | @ | 2606:50c0:8003::153 |
   | CNAME | www | mattiasliljenzin.github.io |

   Ta bort leverantörens egna A-poster för `@` (ofta en "parkeringssida").
3. I sidans repo: **Settings → Pages → Custom domain**, skriv `mlz-labs.com` och
   spara. GitHub lägger då till en fil `CNAME` i repot. Bocka i
   **Enforce HTTPS** när rutan går att klicka (det kan ta upp till ett dygn
   medan certifikatet skapas).
4. Kontrollera att `https://mlz-labs.com` och `https://www.mlz-labs.com` visar sidan.

## Inför Apple-registreringen

- Apple jämför företagsnamnet med D-U-N-S-registret. Ange webbadressen
  (`https://mlz-labs.com`) när du ansöker om eller uppdaterar D-U-N-S-numret, så att
  de stämmer överens.
- Kontaktadressen på sidan är `contact@mlz-labs.com`, på samma domän som
  sidan, vilket Apple ser som ett tecken på att domänen hör till företaget.
- Organisationsnumret (559491-0407) och orten står i sidfoten på alla sidor.

## Ändra texter och bilder

- Texterna står direkt i HTML-filerna.
- När ett spel finns i App Store: byt etiketten `Kommer snart till App Store`
  mot en länk till spelets App Store-sida. Draklekar har länken sedan 2026-12-12
  (<https://apps.apple.com/se/app/pyre-och-nos-draklekar/id6835108105>), både som knapp på spelsidan och som Smart App Banner i Safari.
- Glödvägen har sedan 2026-12-27 knappar till Google Play
  (<https://play.google.com/store/apps/details?id=se.mlz.dragonaventyret>) och till Mac- och
  Windows-versionen på itch.io (<https://mlz-labs.itch.io/glodvagen>). Etiketten om
  App Store står kvar tills spelet finns där. Draklekar har sedan 2026-12-28 en knapp till
  itch.io (<https://mlz-labs.itch.io/draklekar>, webbläsare, Mac och Windows) och sedan
  2026-12-30 en till Google Play (<https://play.google.com/store/apps/details?id=se.mlz.bokstavslek>).
- Kontrollera påståendena mot spelen när spelen ändras (genomgång 2026-12-31).
  Det som lättast blir fel: antal lekar och vänner (Draklekars `scripts/world.gd`
  och `data/friends.json`), antal knappar (`docs/KNAPPAR.md` i williams-game),
  hur man kommer in i vuxenläget (`scripts/main_menu.gd` i Draklekar), vad som
  sparas på enheten (`scripts/progress.gd` i Draklekar) och skärmbilder av
  menyn och Lyktgläntan.
