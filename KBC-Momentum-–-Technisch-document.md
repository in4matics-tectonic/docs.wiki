# KBC Momentum – Technisch document

Sep 30, 2026 · @Tim

## Scope en uitgangspunten

We bouwen in 4 uur een front-end prototype met twee schermen (klant-app en backoffice), een score-engine in de browser en twee echte LLM-calls. Alle klantdata is mockdata; er is geen koppeling met echte KBC-systemen.

Dit document is de bouwhandleiding voor het team. Het functionele verhaal staat in het document "KBC Momentum – Het levenslandschap dat meedenkt".

**In scope**

- Levenslandschap van Tom en Lien in KBC Mobile-stijl, gestuurd door de score
- Backoffice-klantfiche met signaaltijdlijn, live stijgende score en LLM-kaart
- Knop "Speel levensverhaal af" die de signalen één voor één binnenlaat
- Kate-paneel met bevestigingsvraag en gezinsplan (echte LLM-call)
- Gesimuleerde KBC MCP-call vanuit een eigen AI-assistent

**Buiten scope**

- Echte koppelingen met KBC-rekeningen, Doccle of geofencing
- Authenticatie, echte STP-uitvoering en echte Kate Coin-transacties
- Een echte MCP-server (stretch goal, enkel als er tijd over is)

**Uitgangspunten**

- De demo moet ook zonder internet lopen: elke LLM-call heeft een vooraf opgeslagen antwoord als fallback.
- De score is deterministisch en uitlegbaar; de LLM beslist nooit zelf over de score.
- Eén persona (Tom en Lien), één moment (gezinsuitbreiding), perfect uitgewerkt.

## Architectuur

&#91;embedded content: Architectuur KBC Momentum · 5 bronnen, 3 engine-onderdelen, 2 schermen\]

Alle bronnen komen samen in één score per levensmoment; de playbooks bepalen wat Kate de klant voorstelt en wat de backoffice te zien krijgt. De LLM zit op drie plaatsen: bij de classificatie van Doccle en eigen AI, bij de boodschap van Kate en bij de advieskaart in de backoffice. De score zelf is een vaste rekenregel. In het prototype draait de engine volledig in de browser op mockdata.

## Tech stack

Alles draait in één Lovable-project; enkel de LLM-calls lopen via een serverfunctie zodat de API-sleutel niet in de browser staat.

| Laag | Keuze | Waarom |
| --- | --- | --- |
| Front-end | Lovable: React, TypeScript, Tailwind, shadcn/ui | Snelste weg naar een werkende UI in 2 uur |
| Landschap | Inline SVG-componenten in React | Elk element (huis, gezin, auto) is los aan te sturen vanuit state |
| Animatie | CSS-transities of Framer Motion | Vierde figuurtje laten verschijnen, score laten oplopen |
| Data | Statische JSON-bestanden in `src/data/` | Geen database nodig, voorspelbare demo |
| Score-engine | TypeScript-functie in de browser | Deterministisch, direct zichtbaar, geen backend |
| LLM | Edge function (Lovable Cloud of Supabase) die het model aanroept | API-sleutel blijft server-side |
| Fallback | Opgeslagen LLM-antwoorden in `src/data/fallback.json` | Demo werkt ook als het netwerk of het model faalt |
| Routing | Twee routes: `/app` en `/backoffice` | Beide schermen naast elkaar op één laptop of op twee schermen |

Keuze van het model: gebruik het model dat in jullie Lovable-omgeving het snelst werkt. Test vooraf dat het antwoord onder 3 seconden binnenkomt; anders standaard de fallback tonen en de live call enkel in de Q&A gebruiken.

## Datamodel

Vier objecten dragen het hele prototype: klant, signaal, moment en playbook. De types hieronder komen in `src/types.ts`, de data in `src/data/`.

```typescript
type Bron = 'EIGEN_AI' | 'DOCCLE' | 'GEOFENCE' | 'APP' | 'REKENING';
type MomentId = 'GEZINSUITBREIDING' | 'HUIS_KOPEN' | 'ZAAK_STARTEN';
type Domein = 'huis' | 'gezin' | 'auto' | 'bescherming' | 'sparen' | 'gezondheid' | 'reizen';
type DomeinStatus = 'geregeld' | 'kans' | 'nieuw';

interface Klant {
  id: string;
  naam: string;                                   // "Tom en Lien"
  toestemming: Record<Bron, boolean>;             // 'Op jouw maat'
  producten: string[];                            // ["WOONKREDIET", "AUTOVERZEKERING", ...]
  landschap: Record<Domein, DomeinStatus>;
}

interface Signaal {
  id: string;
  week: number;                                   // demo-tijdlijn
  bron: Bron;
  moment: MomentId;
  gewicht: number;                                // 0..1, negatief = tegensignaal
  label: string;                                  // wat de klant en backoffice te zien krijgen
  gevoelig: boolean;                              // true = gezondheidsgerelateerd
}

interface MomentScore {
  moment: MomentId;
  score: number;                                  // 0..1
  fase: 'stil' | 'info' | 'vragen' | 'voorstel';
  bevestigd: boolean;
  signalen: string[];                             // ids van meetellende signalen
}

interface PlaybookActie {
  id: string;
  titel: string;
  domein: Domein;
  uitvoering: 'STP' | 'INFO' | 'ADVISEUR';
  vereistProductNiet?: string;                    // enkel voorstellen als klant dit NIET heeft
  kateCoin?: { bedrag: number; voorwaarde: string };
}
```

### Mockdata: Tom en Lien (`src/data/klant.json`)

```json
{
  "id": "K-2024-0417",
  "naam": "Tom en Lien",
  "toestemming": { "EIGEN_AI": true, "DOCCLE": true, "GEOFENCE": true, "APP": true, "REKENING": true },
  "producten": ["ZICHTREKENING", "WOONKREDIET", "WOONVERZEKERING", "AUTOVERZEKERING", "HOSPITALISATIE", "FAMILIALE"],
  "landschap": { "huis": "geregeld", "auto": "geregeld", "gezin": "geregeld", "bescherming": "kans", "sparen": "kans", "gezondheid": "geregeld", "reizen": "kans" }
}
```

### Mockdata: signalen (`src/data/signalen.json`)

```json
[
  { "id": "s1", "week": 7,  "bron": "EIGEN_AI", "moment": "GEZINSUITBREIDING", "gewicht": 0.35, "label": "Vraag aan eigen AI over wat te regelen bij een kindje", "gevoelig": false },
  { "id": "s2", "week": 10, "bron": "DOCCLE",   "moment": "GEZINSUITBREIDING", "gewicht": 0.60, "label": "Document van een gynaecoloog ontvangen", "gevoelig": true },
  { "id": "s3", "week": 12, "bron": "GEOFENCE", "moment": "GEZINSUITBREIDING", "gewicht": 0.20, "label": "2 bezoeken aan praktijk vroedvrouw", "gevoelig": true },
  { "id": "s4", "week": 14, "bron": "APP",      "moment": "GEZINSUITBREIDING", "gewicht": 0.15, "label": "Pagina's hospitalisatie en kinderrekening bekeken", "gevoelig": false },
  { "id": "s5", "week": 16, "bron": "REKENING", "moment": "GEZINSUITBREIDING", "gewicht": 0.25, "label": "3 aankopen in babyspeciaalzaak", "gevoelig": false },
  { "id": "s6", "week": 18, "bron": "REKENING", "moment": "GEZINSUITBREIDING", "gewicht": 0.45, "label": "Inschrijvingsgeld kinderopvang betaald", "gevoelig": false },
  { "id": "s7", "week": 20, "bron": "REKENING", "moment": "GEZINSUITBREIDING", "gewicht": 0.20, "label": "Prenatale cursus betaald", "gevoelig": false }
]
```

### Mockdata: gezinsplaybook (`src/data/playbook.json`)

```json
[
  { "id": "a1", "titel": "Kindje meeverzekeren in hospitalisatie", "domein": "gezondheid", "uitvoering": "STP" },
  { "id": "a2", "titel": "Familiale verzekering nakijken voor het kind", "domein": "bescherming", "uitvoering": "STP" },
  { "id": "a3", "titel": "Spaarrekening voor het kind openen", "domein": "sparen", "uitvoering": "STP",
    "kateCoin": { "bedrag": 50, "voorwaarde": "rekening geopend en geboorte geregistreerd" } },
  { "id": "a4", "titel": "Gezinsbudget en ouderschapsverlof simuleren", "domein": "gezin", "uitvoering": "INFO" },
  { "id": "a5", "titel": "Begunstigden levensverzekering nakijken", "domein": "huis", "uitvoering": "ADVISEUR" },
  { "id": "a6", "titel": "Groeipakket en geboortepremie: checklist", "domein": "gezin", "uitvoering": "INFO" },
  { "id": "a7", "titel": "Autolening voor een gezinswagen", "domein": "auto", "uitvoering": "STP", "vereistProductNiet": "AUTOVERZEKERING" }
]
```

Actie a7 wordt bewust weggefilterd omdat Tom en Lien al een auto hebben. Zo toon je in de demo dat Kate rekening houdt met wat de klant al heeft.

## Signaalbronnen en simulatie

Elke bron levert in productie ruwe data aan; in de demo zit elk signaal al klaar in `signalen.json`. Enkel voor Doccle en de eigen AI tonen we live hoe de LLM ruwe tekst omzet in een signaal, omdat dat de jury het meest overtuigt.

| Bron | Ruwe data in productie | Hoe het een signaal wordt | In de demo |
| --- | --- | --- | --- |
| KBC-rekening | Transacties met merchantcategorie en tegenpartij | Regel: merchantcategorie of tegenpartij koppelen aan een moment | Mock, staat in JSON |
| Doccle | Documenttitel, afzender en type | LLM-classificatie naar een label, zonder de inhoud te bewaren | Live LLM-call op een verzonnen documenttitel |
| Geofencing | Bezoek aan een zone met een categorie | Regel: categorie van de zone koppelen aan een moment, minimaal 2 bezoeken | Mock, staat in JSON |
| Gedrag in KBC Mobile | Bekeken pagina's en simulaties | Regel: paginategorie tellen binnen 14 dagen | Mock, staat in JSON |
| Eigen AI via KBC MCP | Tool-call `share_life_moment` met moment en fase | Direct een signaal, gewicht volgens de fase | Gesimuleerde tool-call-kaart in de UI |

### Voorbeeld: Doccle-document naar signaal

Input (enkel metadata, geen inhoud):

```json
{ "afzender": "Praktijk Gynaecologie Kortrijk", "type": "afschrift consultatie", "datum": "2026-03-12" }
```

Output van de classificatie-prompt (zie sectie LLM-prompts):

```json
{ "moment": "GEZINSUITBREIDING", "gewicht": 0.60, "label": "Document van een gynaecoloog ontvangen", "gevoelig": true }
```

### Gewicht per fase bij de eigen AI

| Fase die de AI doorgeeft | Gewicht |
| --- | --- |
| oriënterend ("we denken erover na") | 0,35 |
| plannend ("we zijn bezig") | 0,55 |
| beslist ("het is zeker") | 0,85 |

## Score-engine

De score is een combinatie van onafhankelijke signalen: elk signaal verkleint de kans dat er niets aan de hand is. Oudere signalen wegen minder, tegensignalen dempen de score, en gevoelige momenten gaan nooit verder dan de fase "vragen" zonder bevestiging.

```latex
\text{score} = \Big(1 - \prod_{w_i > 0} \big(1 - w_i \cdot 0{,}5^{\,t_i/60}\big)\Big) \cdot \prod_{w_j < 0} \big(1 + w_j \cdot 0{,}5^{\,t_j/60}\big)
```

Hierin is w het gewicht en t de leeftijd van het signaal in dagen. In de demo zetten we het verval uit (`HALVERINGSTIJD = Infinity`) zodat de cijfers overeenkomen met het functionele document: 35, 74, 79, 82, 87, 93 en 94%.

### Code (`src/lib/score.ts`)

```typescript
import type { Signaal, MomentId, MomentScore } from '../types';

export const HALVERINGSTIJD = Infinity;   // dagen; zet op 60 voor productie
export const DREMPELS = { info: 0.40, vragen: 0.70, voorstel: 0.90 };

export function berekenScore(
  signalen: Signaal[],
  moment: MomentId,
  huidigeWeek: number,
  bevestigd: boolean
): MomentScore {
  const relevant = signalen.filter(s => s.moment === moment && s.week <= huidigeWeek);
  let nietsAanDeHand = 1;
  let demping = 1;

  for (const s of relevant) {
    const leeftijdDagen = (huidigeWeek - s.week) * 7;
    const verval = Math.pow(0.5, leeftijdDagen / HALVERINGSTIJD);
    if (s.gewicht >= 0) nietsAanDeHand *= 1 - s.gewicht * verval;
    else demping *= 1 + s.gewicht * verval;
  }

  const score = Math.round((1 - nietsAanDeHand) * demping * 100) / 100;
  const gevoelig = relevant.some(s => s.gevoelig);

  let fase: MomentScore['fase'] = 'stil';
  if (score >= DREMPELS.info) fase = 'info';
  if (score >= DREMPELS.vragen) fase = 'vragen';
  if (score >= DREMPELS.voorstel && bevestigd) fase = 'voorstel';
  // Gevoelig moment zonder bevestiging: nooit verder dan 'vragen'
  if (gevoelig && !bevestigd && fase === 'voorstel') fase = 'vragen';

  return { moment, score, fase, bevestigd, signalen: relevant.map(s => s.id) };
}
```

### Afspelen van het levensverhaal (`src/hooks/useLevensverhaal.ts`)

```typescript
import { useEffect, useState } from 'react';

const WEKEN = [7, 10, 12, 14, 16, 18, 20];

export function useLevensverhaal(stapMs = 1800) {
  const [index, setIndex] = useState(-1);          // -1 = nog niets gebeurd
  const [speelt, setSpeelt] = useState(false);

  useEffect(() => {
    if (!speelt) return;
    if (index >= WEKEN.length - 1) { setSpeelt(false); return; }
    const t = setTimeout(() => setIndex(i => i + 1), stapMs);
    return () => clearTimeout(t);
  }, [speelt, index, stapMs]);

  return {
    huidigeWeek: index < 0 ? 0 : WEKEN[index],
    speel: () => { setIndex(-1); setSpeelt(true); },
    volgende: () => setIndex(i => Math.min(i + 1, WEKEN.length - 1)),
    reset: () => { setIndex(-1); setSpeelt(false); },
  };
}
```

De knop "Volgende" is belangrijk voor de pitch: zo bepaalt de presentator het tempo in plaats van een timer.

## LLM-prompts

Drie prompts, elk met strikte JSON-output, lopen via één edge function `llm`. De front-end stuurt `{ prompt: 'classificeer' | 'kate' | 'backoffice', input: {...} }` en krijgt JSON terug; bij een fout of een time-out van 5 seconden valt de UI terug op `fallback.json`.

### Prompt 1: signaalclassificatie (Doccle en eigen AI)

```
Je classificeert een binnenkomend gegeven voor KBC Momentum.
Je krijgt ENKEL metadata (afzender, type, datum) of een moment dat de klant
zelf deelde. Je leest of verzint nooit medische of persoonlijke inhoud.

Kies uit deze momenten: GEZINSUITBREIDING, HUIS_KOPEN, ZAAK_STARTEN, GEEN.

Geef ENKEL JSON terug, zonder uitleg of markdown:
{"moment": "...", "gewicht": 0.0, "label": "korte neutrale zin", "gevoelig": true|false}

Regels:
- gewicht tussen 0.1 en 0.9; hoe specifieker het gegeven, hoe hoger.
- gevoelig = true bij alles wat met gezondheid te maken heeft.
- Het label noemt nooit een diagnose of medische detail.
- Twijfel je, kies dan GEEN met gewicht 0.
```

### Prompt 2: Kate in de klant-app

```
Je bent Kate, de assistent van KBC Mobile. Je krijgt: klant (JSON),
momentscore (JSON) en de gefilterde playbook-acties (JSON).

Fase "vragen": schrijf 1 warme, korte vraag (max. 2 zinnen) of het moment
klopt. Feliciteer nog niet. Noem nooit signalen of documenten.

Fase "voorstel": feliciteer kort, stel het plan voor in max. 5 acties,
begin met de actie die het meest dringend is. Zeg per actie of Kate het
automatisch regelt (STP), enkel info geeft, of een adviseur inschakelt.
Noem de Kate Coin-beloning en de voorwaarde.

Geef ENKEL JSON terug:
{"boodschap": "...", "acties": [{"id": "a1", "tekst": "..."}], "knoppen": ["..."]}

Toon: jij-vorm, warm, rustig, geen bankjargon, Nederlands (Vlaams).
```

### Prompt 3: backoffice-kaart

```
Je bent de Momentum-adviseur van KBC. Je krijgt per klant: signalen,
momentscore en bestaande producten (JSON).

Geef ENKEL JSON terug:
{"moment": "...", "score": 0.0, "scenario": "...",
 "volgende_beste_actie": "...", "kanaal": "Kate in app | adviseur | niets",
 "toon": "1 zin", "niet_doen": "1 zin", "waarom": ["max. 3 signaallabels"]}

Regels:
- Gevoelige momenten: geen verkoop of felicitatie voor bevestiging.
- Noem geen gezondheidsdetails.
- Stel geen producten voor die de klant al heeft.
- Twijfel je, kies kanaal "niets" en leg uit waarom in niet_doen.
```

### Edge function (schets)

````typescript
// supabase/functions/llm/index.ts
import { PROMPTS } from './prompts.ts';

Deno.serve(async (req) => {
  const { prompt, input } = await req.json();
  const res = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'content-type': 'application/json',
      'x-api-key': Deno.env.get('ANTHROPIC_API_KEY')!,
      'anthropic-version': '2023-06-01',
    },
    body: JSON.stringify({
      model: Deno.env.get('LLM_MODEL'),   // snelste beschikbare model
      max_tokens: 800,
      system: PROMPTS[prompt],
      messages: [{ role: 'user', content: JSON.stringify(input) }],
    }),
  });
  const data = await res.json();
  const tekst = data.content?.map((b: any) => b.text ?? '').join('') ?? '';
  const json = tekst.replace(/```json|```/g, '').trim();
  return new Response(json, { headers: { 'content-type': 'application/json' } });
});
````

Gebruikt Lovable Cloud een ingebouwde AI-gateway, dan mag die ook; het contract (prompt in, JSON uit) blijft hetzelfde.

## KBC MCP-server

De KBC MCP-server laat de eigen AI-assistent van de klant (ChatGPT, Claude, Gemini) een levensmoment doorgeven aan KBC, en de voorbereiding ervan lezen. Hij kan nooit geld verplaatsen of producten afsluiten. In de demo simuleren we de tool-call in de UI; een echte server is een stretch goal.

### Tooldefinities

```json
[
  {
    "name": "share_life_moment",
    "description": "Deel een aankomend levensmoment met KBC. Vraag ALTIJD eerst expliciet akkoord aan de klant en deel nooit het gesprek zelf.",
    "input_schema": {
      "type": "object",
      "properties": {
        "moment": { "type": "string", "enum": ["GEZINSUITBREIDING", "HUIS_KOPEN", "ZAAK_STARTEN"] },
        "fase": { "type": "string", "enum": ["orienterend", "plannend", "beslist"] },
        "verwachte_maand": { "type": "string", "description": "YYYY-MM, optioneel" }
      },
      "required": ["moment", "fase"]
    }
  },
  {
    "name": "get_moment_plan",
    "description": "Lees wat KBC voorbereidt voor een gedeeld moment. Alleen lezen.",
    "input_schema": {
      "type": "object",
      "properties": { "moment": { "type": "string" } },
      "required": ["moment"]
    }
  },
  {
    "name": "revoke_moment",
    "description": "Trek een gedeeld moment in. KBC wist het signaal.",
    "input_schema": {
      "type": "object",
      "properties": { "moment": { "type": "string" } },
      "required": ["moment"]
    }
  }
]
```

### Antwoord van `share_life_moment`

```json
{
  "status": "ontvangen",
  "signaal_id": "s1",
  "boodschap_voor_klant": "Bedankt om dit te delen. Kate zet in KBC Mobile klaar wat een nieuw gezinslid nodig heeft. Je kan dit altijd intrekken.",
  "nuttige_info": ["Groeipakket aanvragen kan vanaf 6 maanden zwangerschap", "Een kindje meeverzekeren in je hospitalisatie gebeurt best vóór de geboorte"]
}
```

De AI van de klant geeft `nuttige_info` meteen terug aan de klant. Zo krijgt de klant iets terug voor het delen, en ontvangt KBC enkel het moment en de fase.

### Beveiliging van de MCP-koppeling

- Aanmelden via OAuth met itsme; scope beperkt tot `moments:write` en `moments:read`.
- Geen tools voor betalingen, producten of rekeninginformatie.
- Elk gedeeld moment verschijnt in KBC Mobile onder 'Op jouw maat' en is daar in te trekken.

## Front-end: schermen, componenten en state

Er is één gedeelde state (huidige week, bevestigd, score) die beide schermen voedt. Zo verandert het landschap van Tom en Lien op hetzelfde moment als de score in de backoffice stijgt.

### Gedeelde state (`src/store.ts`)

```typescript
interface DemoState {
  huidigeWeek: number;          // 0 = start, daarna 7..20
  bevestigd: boolean;           // klant tikte "Ja, klopt"
  mcpKaartZichtbaar: boolean;   // gesimuleerde tool-call van de eigen AI
  kateAntwoord?: KateAntwoord;  // laatste LLM-antwoord of fallback
  backofficeKaart?: BackofficeKaart;
}
// Score wordt altijd afgeleid: berekenScore(signalen, 'GEZINSUITBREIDING', huidigeWeek, bevestigd)
```

Gebruik een kleine store (Zustand of React Context). Draai je beide routes in twee browservensters, synchroniseer dan via `BroadcastChannel('momentum')` zodat een klik in het ene venster het andere bijwerkt.

### Scherm 1: klant-app (`/app`)

| Component | Wat het toont | Reageert op |
| --- | --- | --- |
| `Levenslandschap` | SVG met huis, auto, gezin, paraplu, boom, zon, tent | `klant.landschap` en `fase` |
| `DomeinMarker` | Vinkje, vraagteken of gloed boven een element | Status per domein |
| `GezinFiguren` | Twee figuren; bij fase "vragen" een gestippeld derde, klein figuurtje met zachte gloed | `fase` |
| `VraagHetJeWereld` | Chipbalk onderaan: Je woning, Je gezin, Hospitalisatie, ... | Klik opent `KatePaneel` voor dat domein |
| `KatePaneel` | Fase vragen: "Klopt het dat jullie gezin groter wordt?" met Ja, Niet voor ons, Later. Fase voorstel: het plan | `kateAntwoord`, zet `bevestigd` |
| `WaaromZieIkDit` | Uitleg in gewone taal, zonder medische details, met toestemmingsschakelaars | `signalen` (enkel labels van niet-gevoelige signalen) |
| `EigenAIKaart` | Nagemaakte chat met de vraag van Lien en een kaart "Delen met KBC? Enkel: gezinsuitbreiding, oriënterend" | `mcpKaartZichtbaar` |

### Scherm 2: backoffice (`/backoffice`)

| Component | Wat het toont | Reageert op |
| --- | --- | --- |
| `Portefeuille` | Tellers per moment (mockdata, gelabeld als simulatie) | Statisch |
| `Klantfiche` | Mini-landschap van Tom en Lien en hun producten | `klant` |
| `SignaalTijdlijn` | Signalen per bron met icoon, week en gewicht; nieuwe signalen schuiven in | `huidigeWeek` |
| `ScoreMeter` | Score van 0 tot 100% met de drempels 40, 70 en 90 | Afgeleide score |
| `AdviesKaart` | LLM-kaart met scenario, actie, kanaal, toon, niet doen, waarom | `backofficeKaart` |
| `Afspeelbalk` | Knoppen Speel af, Volgende, Reset | `useLevensverhaal` |

### Wanneer wordt welke LLM-call gedaan?

- **Classificatie:** één keer live bij week 10, op de Doccle-metadata, om te tonen hoe een document een signaal wordt.
- **Kate:** bij het bereiken van fase "vragen" en opnieuw bij "voorstel".
- **Backoffice-kaart:** bij het bereiken van 70% en bij bevestiging.

Alle andere signalen komen rechtstreeks uit JSON. Zo zijn er per demorun hoogstens vijf LLM-calls.

## Privacy en security in de techniek

Privacy zit in de code en niet alleen in de pitch: de regels hieronder zijn allemaal zichtbaar in het prototype.

| Regel | Waar in de code |
| --- | --- |
| Geen signaal zonder toestemming voor die bron | `berekenScore` negeert signalen van bronnen met `toestemming[bron] = false` (toevoegen als filter) |
| Gevoelig moment gaat nooit naar "voorstel" zonder bevestiging | Laatste regel in `berekenScore` |
| Doccle-documenten: enkel metadata naar de LLM | Classificatie-prompt krijgt afzender, type en datum; geen inhoud |
| Gevoelige signalen niet tonen aan de klant | `WaaromZieIkDit` toont enkel labels van signalen met `gevoelig = false` en zegt "en andere signalen waarvoor je toestemming gaf" |
| Externe AI kan niets uitvoeren | MCP-tools enkel `share`, `get` en `revoke`; uitvoering altijd in KBC Mobile |
| API-sleutel niet in de browser | LLM-calls via de edge function |
| Intrekken wist het signaal | `revoke_moment` en de knop "Niet voor ons" verwijderen de signalen van dat moment uit de state |

Wat we in productie extra zouden doen, voor de Q&A: een DPIA voor de verwerking van gezondheidsgerelateerde signalen, uitdrukkelijke toestemming onder GDPR artikel 9, classificatie van Doccle-metadata binnen de KBC-omgeving in plaats van via een externe LLM, en logging van elk moment dat een voorstel triggert.

## Taakverdeling en checklist

Vier rollen werken parallel vanaf minuut 30; om 2:30 moet alles gekoppeld zijn. Vervang de rolnamen door jullie namen.

### Rol A: klant-app en landschap

- [ ] Route `/app` met `Levenslandschap` in de stijl van de referentie-screenshot
- [ ] `GezinFiguren` met gestippeld derde figuurtje en gloed bij fase "vragen"
- [ ] Chipbalk `VraagHetJeWereld`
- [ ] `KatePaneel` met drie knoppen en het plan
- [ ] `EigenAIKaart` met gesimuleerde MCP-tool-call

### Rol B: backoffice

- [ ] Route `/backoffice` met `Klantfiche` en `Portefeuille`
- [ ] `SignaalTijdlijn` met iconen per bron
- [ ] `ScoreMeter` met drempels 40, 70 en 90
- [ ] `AdviesKaart` en `Afspeelbalk` (Speel af, Volgende, Reset)

### Rol C: data, score en LLM

- [ ] `types.ts`, `klant.json`, `signalen.json`, `playbook.json`
- [ ] `score.ts` en `useLevensverhaal.ts`; controleren dat de scores 35, 74, 79, 82, 87, 93 en 94% zijn
- [ ] Edge function `llm` met de drie prompts
- [ ] `fallback.json` vullen met een goed antwoord per prompt
- [ ] Gedeelde store en `BroadcastChannel`-sync

### Rol D: pitch en demo

- [ ] Demoscript van 3 minuten, afgestemd op de klikvolgorde
- [ ] Vijf slides: probleem, landschap, hoe het werkt, trust, schaal
- [ ] Back-upvideo van de volledige demo opnemen om 3:15
- [ ] Q&A-antwoorden voorbereiden: privacy, valse positieven, schaal, waarom nu

### Klaar voor de demo

- [ ] Demo vijf keer foutloos doorlopen, waarvan één keer zonder internet (fallback)
- [ ] Beide schermen op één laptop of twee schermen getest met de beamer
- [ ] Reset-knop werkt tussen twee runs
