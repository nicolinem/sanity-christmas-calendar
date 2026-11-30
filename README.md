# Sanity-julekalenderen

![Bygda i julekalenderen](docs/readme/bygda.jpg)

En julekalender der du lærer Sanity ved å hjelpe bygda med å få julemarkedet
klart. Du løser lukene i ditt eget Sanity Studio, og ser resultatet i et lite
pikselspill.

- **Tre uker.** Uke 1 åpner tirsdag 1. desember, uke 2 og 3 mandagene etter.
  Alt står åpent ut desember.
- **To løyper.** _Teknisk:_ du skriver kode i kodevinduet i spillet og bygger
  ting i Studio. _Ikke-teknisk:_ du jobber med innhold i Studio, uten kode.
- **Ditt eget prosjekt.** Du får et eget Sanity-prosjekt. Alt i det er ditt,
  så prøv deg fram.

## Kom i gang

Det tar rundt et kvarter. Gjør ett steg om gangen, og gå videre når steget
virker.

| Steg | Del               | Hva du gjør                                         |
| ---- | ----------------- | --------------------------------------------------- |
| 1–3  | Verktøy           | Åpne en terminal, og sjekk at du har Node.js og git |
| 4–5  | Hent spillet      | Last ned koden, og installer det spillet trenger    |
| 6–9  | Koble til Sanity  | Lag prosjektet ditt, start spillet og gjør det ditt |

### 1. Åpne en terminal

Alt du skriver, skriver du her. Én kommando om gangen, og trykk Enter etter
hver.

- **Mac:** trykk ⌘ + Space, skriv «Terminal» og trykk Enter.
- **Windows:** trykk Start, skriv «PowerShell» og åpne den.

### 2. Sjekk Node.js

```bash
node -v
```

Står det `v22.12` eller høyere, er du klar. Står det et lavere tall eller
«command not found», last ned LTS fra [nodejs.org](https://nodejs.org) og
installer. Lukk terminalen, åpne en ny og sjekk igjen.

### 3. Sjekk git

**Vil du slippe git, hopper du over dette steget og laster ned en ZIP i neste.**

```bash
git --version
```

Alle versjoner virker. Det viktige er at du får et svar.

- **Mac:** mangler git, spør Mac-en om du vil installere utviklerverktøy. Si
  ja, og vent til den er ferdig.
- **Windows:** last ned fra [git-scm.com](https://git-scm.com). Trykk Next
  hele veien, og åpne en ny PowerShell etterpå.



### 4. Hent spillet

**Med git:**

```bash
git clone https://github.com/nicolinem/sanity-christmas-calendar.git
```

```bash
cd sanity-christmas-calendar
```

**Med ZIP:** trykk **Code → Download ZIP** øverst på denne siden, og pakk ut
fila. Skriv `cd` og et mellomrom i terminalen, dra den utpakkede mappa inn i
vinduet og trykk Enter.

Resten av kommandoene kjører du inne i denne mappa.

### 5. Installer det spillet trenger

```bash
npm install
```

Det tar et par minutter første gang, og det kommer mye tekst. Vent til du får
skrivelinjen tilbake. Gule advarsler, for eksempel om «install scripts», er
ufarlige.

### 6. Lag ditt Sanity-prosjekt

```bash
npm run setup
```

Du får ditt eget Sanity-prosjekt. Du trenger ingen konto ennå. Innstillingene
havner i `.env.local`, og til slutt sjekker den at spillet kan lese prosjektet.
Det ser omtrent slik ut:

```text
✓ The game can read published content.

Claim your project, or it's deleted
  https://www.sanity.io/…
```

> [!WARNING]
> Lenken under «Claim your project» er som et passord: den som åpner den, blir
> eier av prosjektet ditt. Ikke lim den inn i kanalen, i en sak eller i en
> AI-chat.

### 7. Start spillet

```bash
npm run dev
```

Åpne **http://localhost:3000** i nettleseren.

La terminalen stå åpen. Lukker du den, stopper spillet. Neste gang du vil
spille, åpner du en terminal, går inn i mappa med `cd` og kjører `npm run dev`.

### 8. Logg inn i Studio

Trykk **Oppsett** øverst til høyre i spillet. Der står det som gjenstår, med en
knapp for hvert steg.

Trykk **Sanity Studio** øverst til høyre, så logger spillet deg inn. Ser du
Sanitys innlogging, eller at siden «avviste tilkoblingen», trykker du **Logg
inn i egen fane**.

![Spillet med Sanity Studio åpent ved siden av](docs/readme/studio.jpg)

### 9. Gjør prosjektet til ditt

Et prosjekt ingen har _claimet_, slettes etter 72 timer. Det tar et minutt, så
gjør det med en gang.

1. Trykk **Gjør prosjektet til mitt** under **Oppsett**.
2. Lag en gratis Sanity-konto, eller logg inn med den du har.
3. Etterpå logger Studio deg ut. Logg inn igjen med kontoen din.

### Alt er grønt? Da er du klar

Velg løype, lag figuren din og gå til Brann i smia. Trykk **E** for å snakke.

## Alle kommandoene

```bash
node -v
git --version
git clone https://github.com/nicolinem/sanity-christmas-calendar.git
cd sanity-christmas-calendar
npm install
npm run setup
npm run dev
```

Så: http://localhost:3000 → **Oppsett** → logg inn i Studio → gjør prosjektet
til ditt.

## Hvis noe ikke virker

Start med **Oppsett** i spillet. Den sier hva som er galt, og hvordan du
fikser det. Her er det vanligste:

| Det som skjer                                                        | Det du gjør                                                                                                                                       |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| «command not found: node» eller «git»                                | Installer det (steg 2 og 3), og åpne en ny terminal etterpå.                                                                                      |
| `npm run dev` sier at port 3000 er i bruk                            | Kjører spillet allerede i en annen terminal? Åpne bare http://localhost:3000. Hvis ikke, stopp det som bruker porten. Meldingen sier hva det er. |
| Studio viser Sanitys innlogging, eller «avviste tilkoblingen»        | Trykk **Logg inn i egen fane**. Innloggingen virker ikke inne i spillet, men Studio åpner seg der av seg selv når du er inne.                      |
| Det du lagde i Studio, vises ikke i spillet                          | Trykk **Publish**. Spillet viser bare publisert innhold, ikke _drafts_.                                                                           |
| Startskjermen sier «Får ikke lest prosjektet»                        | Åpne **Oppsett**. Der står kommandoen som fikser det.                                                                                             |
| Du rakk ikke å claime prosjektet                                     | Se under.                                                                                                                                         |
| Du står fast på en luke                                              | Be om hint hos den som ga deg luka. Står du fortsatt fast, spør i kanalen.                                                                        |
| Du vil bruke en annen port enn 3000                                  | Først etter at prosjektet er claimet: kjør `npx sanity@latest login`, så `npm run setup -- --cors`.                                               |
| Du har allerede et Sanity-prosjekt du vil bruke                      | `npm run setup -- --project <prosjekt-id>`                                                                                                        |
| Terminalen viser advarsler om «install scripts» eller `localStorage` | De er ufarlige. Spillet virker likevel.                                                                                                           |

`npm run setup` kan kjøres på nytt når som helst. Den viser hvilket prosjekt
du er koblet til, og om det er claimet.

### Rakk du ikke å claime?

Da sletter Sanity prosjektet og innholdet i det, og spillet sier fra. Lag et
nytt prosjekt, og start spillet på nytt:

```bash
npm run setup -- --new
```

Lukene du har klart, blir med. Innhold du har laget i Studio, må du lage på
nytt.

### Har du delt claim-lenken eller nøkkelen?

`.env.local` inneholder en nøkkel som kan endre alt i prosjektet ditt. Har du
limt den eller claim-lenken inn et sted? Claim prosjektet med en gang, og slett
nøkkelen under **API → Tokens** på
[sanity.io/manage](https://www.sanity.io/manage).

## Slik spiller du

| Tast                         | Hva den gjør          |
| ---------------------------- | --------------------- |
| WASD, piltastene eller klikk | Gå                    |
| E                            | Snakk, eller åpne noe |
| Mellomrom                    | Angrip                |
| 1–8                          | Bytt utstyr           |
| J                            | Journalen og lukene   |
| M                            | Kartet                |
| C                            | Figuren din           |
| I                            | Tingene dine          |

- Personene i bygda gir deg én luke om gangen. De sier hva du skal lage, hvor
  du skal jobbe og hvorfor. Hint får du hvis du ber om det.
- Neste luke åpner når du har klart den du holder på med. Nye uker åpner av
  seg selv, så du trenger ikke hente noe nytt.
- **Sanity Studio** øverst til høyre åpner Studio ved siden av spillet, så du
  ser endringene med en gang. Dra i kanten for å endre bredden.
- Framgangen lagres i nettleseren, per Sanity-prosjekt.

## Hvem er med

Vil du, kan de andre se figuren din, navnet ditt, hvor langt du har kommet og
hvor mange hint du brukte. Du velger det første gang du lager figuren, og kan
skru det av og på i figurarket (**C**). Ingenting deles før du sier ja.

## Under panseret

Next.js 16 (App Router), TypeScript, Phaser 4 for spillverdenen, Sanity Studio
på `/studio` og GROQ for spørringer. Grafikken er Kenneys
[Tiny Town](https://kenney.nl/assets/tiny-town) og
[Tiny Dungeon](https://kenney.nl/assets/tiny-dungeon) (CC0, lisenser i
`public/assets/kenney/`). Vinterfargene lages av `scripts/winterize-tiles.py`
uten at noen piksler tegnes om.

**Sanity beskriver, spillet bestemmer.** Du fyller ikke inn tall i Studio:
skaden kommer fra nivået på smia, og elementet til et våpen fra navnet. Studio
sier _hva_ ting er, og reglene ligger i `src/game/`.

Arrangerer du kalenderen? Se [docs/arrangor.md](docs/arrangor.md). Hvordan
«Hvem er med» virker, står i [docs/fellesskap.md](docs/fellesskap.md).
