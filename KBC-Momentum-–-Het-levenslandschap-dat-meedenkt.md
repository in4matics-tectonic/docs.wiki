# KBC Momentum – Het levenslandschap dat meedenkt

Sep 30, 2026 · @Tim

## Samenvatting

KBC Momentum toont elke klant zijn leven als een getekend landschap in KBC Mobile, en ziet zelf welk nieuw levensmoment eraan komt. De app hoeft de klant daarvoor niets te vragen: signalen uit de KBC-rekening, Doccle, geofencing en de eigen AI-assistent van de klant bouwen samen een score op per levensmoment.

Wordt die score hoog genoeg, dan verschijnt het moment in het landschap en doet Kate 2.0 gerichte voorstellen, grotendeels via straight-through processing. Tegelijk ziet de KBC-backoffice voor alle klanten welke levensfase start, met een aanbevolen scenario, toon en kanaal.

In de demo volgen we Tom en Lien. Ze hebben een huis en een auto, en de tool ziet zonder één vraag dat hun eerste kindje op komst is.

## Het probleem

KBC ziet een levensmoment vandaag pas wanneer het al gebeurd is, en vaak te laat om echt te helpen. Een geboorte wordt zichtbaar via de kinderbijslag, een huis via de notarisbetaling. Tegen dan heeft de klant zijn verzekering, spaarrekening of lening misschien al elders geregeld.

Daarnaast ziet de klant zelf geen overzicht van zijn eigen situatie. Polissen, rekeningen en documenten zitten verspreid over schermen en apps. De klant weet niet wat goed geregeld is en waar er gaten zitten.

De challenge vraagt dus twee dingen tegelijk: KBC moet de klant begrijpen op het juiste moment, en dat moet werken voor meer dan 2,3 miljoen klanten zonder dat iemand elk dossier manueel opvolgt.

# Onze oplossing

**KBC** Momentum geeft de klant een **persoonlijk levenslandschap** in **KBC** Mobile: een getekende wereld met een huis, een gezin, een auto, een spaarboom en een paraplu voor bescherming. In één oogopslag ziet de klant wat goed geregeld is, waar er nog een gat zit en welk nieuw moment eraan komt.

Achter dat landschap zit een slimme motor. Die herkent een levensmoment al **maanden op voorhand**, op basis van kleine aanwijzingen: een aankoop in een babywinkel, een inschrijving bij een kinderopvang, een vraag aan de eigen AI-assistent. Eén aanwijzing zegt weinig, maar samen vormen ze een duidelijk beeld.

## Hoe het werkt, in 3 stappen

1. **Herkennen.** Elke aanwijzing verhoogt een score voor een levensmoment, bijvoorbeeld *gezinsuitbreiding*. **KBC** gebruikt enkel bronnen waarvoor de klant toestemming gaf.
2. **Eerst vragen.** Bij 70% verschijnt er een klein, gestippeld figuurtje in het landschap. Kate, de digitale assistent van **KBC**, vraagt voorzichtig: **Klopt het dat jullie gezin groter wordt?** Ze verkoopt niets zonder bevestiging.
3. **Alles regelen.** Zegt de klant *ja*, dan krijgt hij één overzichtelijk plan: het kindje meeverzekeren, een spaarrekening voor het kind openen, het Groeipakket aanvragen. Met één tik voert Kate alles automatisch uit, zonder formulieren en zonder wachten.

## Wat KBC ermee wint

- **Eerder bij de klant.** **KBC** helpt op het moment dat het ertoe doet, niet achteraf.
- **Werkt voor 2,3 miljoen klanten.** Het systeem draait automatisch voor iedereen. Een adviseur komt er alleen bij voor complexe vragen.
- **Vertrouwen staat centraal.** De klant kiest zelf welke gegevens meespelen, ziet altijd waarom Kate iets voorstelt en kan met één tik zeggen: **Dit klopt niet, wis het.**

## Demo-scenario: Tom en Lien verwachten een kindje

Tom en Lien zijn beiden 32 en klant bij KBC. Ze kochten twee jaar geleden een huis met een KBC-woonkrediet en rijden met een auto die bij KBC verzekerd is. Kinderen hebben ze nog niet.

In hun landschap staan het huis en de auto op groen met een vinkje. Het gezin toont twee figuren. Over enkele maanden ziet de tool aan de hand van verschillende signalen dat er een kindje op komst is, zonder dat Tom of Lien daar iets over heeft gezegd tegen KBC.

De demo loopt in drie stappen:

1.  **Signalen komen binnen.** In de backoffice spelen we het levensverhaal af: signaal per signaal stijgt de score voor het moment "Gezinsuitbreiding".
2.  **Het landschap verandert.** Bij 70% verschijnt een gestippeld vierde figuurtje naast Tom en Lien. Kate vraagt zacht: "Klopt het dat jullie gezin groter wordt?"
3.  **Kate doet voorstellen.** Na bevestiging krijgen Tom en Lien een gebundeld voorstel, afgestemd op wat ze al hebben: huis, auto en bestaande verzekeringen.

## Hoe de tool het herkent: signalen, bronnen en score

De tool combineert signalen uit vier bronnen tot één score per levensmoment. Eén signaal zegt weinig, maar signalen uit verschillende bronnen die naar hetzelfde moment wijzen, doen de score snel stijgen. Voor Tom en Lien loopt de score voor "Gezinsuitbreiding" op tot 94%.

| Week | Bron | Signaal | Gewicht |
| --- | --- | --- | --- |
| 7 | Eigen AI via KBC MCP | Lien vraagt aan haar AI-assistent: "Wat moeten we regelen als we een kindje verwachten?" | 0,35 |
| 10 | Doccle | Afschrift van een gynaecoloog komt binnen | 0,60 |
| 12 | Geofencing | Twee bezoeken aan de praktijk van een vroedvrouw | 0,20 |
| 14 | Gedrag in KBC Mobile | Pagina's over hospitalisatie en spaarrekening voor kinderen bekeken | 0,15 |
| 16 | KBC-rekening | Drie aankopen in een babyspeciaalzaak (merchantcategorie) | 0,25 |
| 18 | KBC-rekening | Betaling van inschrijvingsgeld aan een kinderopvang | 0,45 |
| 20 | KBC-rekening | Betaling van een prenatale cursus | 0,20 |

Daarnaast gebruikt de tool contextsignalen die de score niet verhogen, maar wel bepalen wat Kate voorstelt: Tom en Lien hebben al een woonkrediet en een autoverzekering, en nog geen kinderen.

Demodata Tom en Lien · score zonder tijdsverval, weken 7 tot 20

De grafiek toont dat geen enkele bron op zich genoeg is: pas de combinatie van eigen AI, Doccle en geofencing tilt de score in week 10 over de drempel waarop Kate iets vraagt.

### De rekenregel

Elk signaal verkleint de kans dat er "niets aan de hand is". Oudere signalen wegen minder door een halveringstijd van 60 dagen.

\\text{score} = 1 - \\prod\_{i} \\left(1 - w\_i \\cdot 0{,}5^{\\,t\_i / 60}\\right)

Hierin is w het gewicht van het signaal en t de leeftijd van het signaal in dagen. De LLM zet ongestructureerde data (een Doccle-document, een vraag aan de AI) om in een signaal met een label. De score zelf komt uit deze vaste regel, zodat KBC altijd kan uitleggen waarom een moment gedetecteerd werd.

### Drempels

| Score | Wat de klant ziet | Wat de backoffice ziet |
| --- | --- | --- |
| Onder 40% | Niets | Het signaal in de tijdlijn |
| 40 tot 70% | Enkel nuttige info, geen verkoop | "Moment in opbouw", scenario staat klaar |
| 70 tot 90% | Gestippelde figuur in het landschap, Kate vraagt "Klopt dit?" | Aanbevolen actie, toon en kanaal |
| Boven 90% en bevestigd | Gebundeld voorstel met één tik, via STP | Automatisch afgehandeld, adviseur enkel bij uitzondering |

## Wat Kate voorstelt

Na bevestiging stelt Kate één gebundeld plan voor, afgestemd op wat Tom en Lien al hebben. Omdat huis en auto al geregeld zijn, gaat het plan over het gezin en niet over een nieuwe lening.

| Voorstel | Domein in het landschap | Hoe het verloopt |
| --- | --- | --- |
| Kindje vanaf de geboorte meeverzekeren in de hospitalisatieverzekering | Zon (gezondheid) | STP, één tik |
| Familiale verzekering (BA) nakijken zodat het kind automatisch gedekt is | Paraplu (bescherming) | STP, automatische check |
| Spaarrekening of beleggingsplan openen op naam van het kind | Boom (sparen) | STP, één tik |
| Nieuw gezinsbudget en simulatie van ouderschapsverlof op het inkomen | Gezin | Info en simulatie in de app |
| Begunstigden van levensverzekering en woonkrediet-schuldsaldo nakijken | Huis | Kate zet het klaar, adviseur bevestigt |
| Groeipakket en geboortepremie: checklist met links naar de overheid | Gezin (Beyond Banking) | Info, geen verkoop |
| Kate Coin-geboortebonus van 50 KC | Boom (sparen) | Smart contract: vrijgegeven zodra de spaarrekening van het kind geopend is en de geboorte geregistreerd is |

De toon is warm en rustig. Kate feliciteert pas nadat Tom en Lien het moment bevestigd hebben, en duwt nooit meer dan één voorstel tegelijk naar voren.

Voorbeeld van de eerste boodschap van Kate:

"Tom en Lien, jullie landschap krijgt misschien binnenkort een extra bewoner. Klopt dat? Dan zet ik alles klaar wat een nieuw gezinslid nodig heeft, en jullie beslissen wat we regelen."

## Het KBC-platform: de backoffice-view

De backoffice toont voor alle klanten welke levensfase start, met een score en een concreet voorstel. Er zijn twee niveaus.

**Portefeuille-overzicht (alle 2,3 miljoen klanten).** Per levensmoment zie je hoeveel klanten deze week in opbouw zijn, hoeveel de drempel voor een voorstel halen en welk deel via STP afgehandeld wordt. Een live feed toont nieuwe signalen binnenkomen.

**Klantfiche (Tom en Lien).** Per klant zie je:

-   het levenslandschap zoals de klant het ziet;
-   de tijdlijn van signalen per bron, met hun gewicht;
-   de score per levensmoment (Gezinsuitbreiding: 94%);
-   een kaart die de LLM opstelt met scenario, volgende beste actie, kanaal, toon en wat je zeker niet moet doen.

Voorbeeld van die kaart voor Tom en Lien:

| Veld | Inhoud |
| --- | --- |
| Moment | Gezinsuitbreiding, eerste kind |
| Score | 94%, bevestigd door de klant |
| Scenario | Gezinsplaybook: hospitalisatie, BA, spaarrekening kind, budget |
| Volgende beste actie | Kind meeverzekeren in de hospitalisatieverzekering |
| Kanaal | Kate in de app, adviseur enkel voor de levensverzekering |
| Toon | Warm en rustig, als een goede buur die meedenkt |
| Niet doen | Geen gezondheidsdetails noemen, geen nieuwe lening of wagen voorstellen |
| Waarom | Afschrift gynaecoloog, inschrijving kinderopvang, vraag aan eigen AI |

### Prompt voor de backoffice-kaart

Je bent de Momentum-adviseur van KBC. Je krijgt per klant: signalen (bron,  
datum, gewicht), scores per levensmoment en bestaande producten (JSON).  
  
Geef ENKEL JSON terug met: moment, score, scenario, volgende\_beste\_actie,  
kanaal, toon, niet\_doen, waarom (de 2-3 doorslaggevende signalen).  
  
Regels:  
\- Bij gevoelige momenten (geboorte, gezondheid, scheiding, overlijden):  
nooit feliciteren of verkopen voor de klant het moment bevestigt.  
\- Noem geen gezondheidsdetails in toon of actie.  
\- Stel geen producten voor die de klant al heeft.  
\- Twijfel je, kies dan kanaal "niets" en leg uit waarom.

## Trust en privacy

De klant beslist welke bronnen Kate mag gebruiken, en gevoelige momenten leiden nooit automatisch tot een commercieel voorstel. Dat is een ontwerpkeuze, geen beperking: het vertrouwen is wat het concept geloofwaardig maakt.

-   **Toestemming per bron via 'Op jouw maat'.** Rekening, Doccle, locatie en eigen AI staan elk apart aan of uit. Zonder toestemming geen signaal.
-   **Gezondheidsdata blijft een label.** Een afschrift van een gynaecoloog valt onder bijzondere persoonsgegevens (GDPR artikel 9). De tool leest enkel het type document en bewaart het label "prenatale opvolging", nooit de medische inhoud.
-   **Eerst vragen, dan voorstellen.** Bij gevoelige momenten zoals een geboorte vraagt Kate eerst of het klopt. Zo vermijden we pijnlijke situaties, bijvoorbeeld na een miskraam.
-   **Waarom zie ik dit?** Bij elk moment toont de app welke signalen meespeelden. De klant kan zeggen "klopt", "niet voor mij" of het moment wissen.
-   **Locatie zo licht mogelijk.** Geofencing enkel op categorieën (praktijk vroedvrouw, babywinkel) en opt-in. Waar het kan, halen we dezelfde informatie uit de merchantcategorie van een kaartbetaling.
-   **Eigen AI leest nooit mee.** Via de KBC MCP-server stuurt de AI van de klant enkel een moment door ("gezinsuitbreiding, oriënterend"), na akkoord van de klant, en nooit het gesprek zelf. Externe AI kan geen geld verplaatsen; uitvoering gebeurt altijd in KBC Mobile.

## Link met de KBC-pijlers en schaal

KBC Momentum is geen nieuwe feature, maar een laag die bepaalt wanneer en waarom alle bestaande KBC-diensten in actie komen.

| KBC-pijler | Rol in KBC Momentum |
| --- | --- |
| Kate 2.0 | Doet intentgestuurde voorstellen in het landschap en voert acties uit na akkoord |
| Straight-Through Processing | Meeverzekeren, spaarrekening openen en BA-check lopen zonder menselijke tussenkomst |
| Beyond Banking | Groeipakket, geboortepremie en kinderopvang zitten mee in het gezinsplan |
| Kate Coin 2.0 | Geboortebonus als smart contract, vrijgegeven bij een vervulde voorwaarde |
| KMO en Business Dashboard | Dezelfde engine herkent zakelijke momenten, zoals de start van een zaak of een eerste werknemer |
| Trust en Privacy | Toestemming per bron via 'Op jouw maat', uitleg bij elk moment, Engelbewaarder-logica bij gevoelige momenten |

**Waarom dit schaalt naar 2,3 miljoen klanten.** KBC bouwt niet per klant iets op maat, maar een beperkt aantal levensmomenten (ongeveer 40) met elk een playbook. De signalen en de score lopen automatisch voor iedereen. De LLM personaliseert enkel de laatste stap: de toon, het kanaal en de volgorde van de voorstellen.

**Waarom de eigen AI het verschil maakt.** Transacties en documenten vertellen wat al gebeurd is. Een vraag aan de eigen AI-assistent vertelt wat er gaat gebeuren. Via de KBC MCP-server is KBC er maanden eerder bij, in de AI die de klant al gebruikt.

## Wat we bouwen in 4 uur

We bouwen een klikbaar front-end prototype met twee schermen en twee echte LLM-calls. De rest draait op mockdata.

| Onderdeel | Wat het doet | Echt of gesimuleerd |
| --- | --- | --- |
| Levenslandschap (KBC Mobile) | Getekend landschap met huis, auto en gezin; het vierde figuurtje verschijnt bij 70% | Front-end met SVG, gestuurd door de score |
| Kate-paneel | Vraagt "Klopt dit?" en toont daarna het gezinsplan | Echte LLM-call op de mockdata |
| Backoffice-klantfiche | Tijdlijn van signalen, score die live stijgt, LLM-kaart met scenario en toon | Knop "Speel levensverhaal af", LLM-call voor de kaart |
| Signaalbronnen | Rekening, Doccle, geofencing, eigen AI | Mockdata in JSON |
| KBC MCP-koppeling | Eigen AI stuurt een moment door | Gesimuleerd met een tool-call-kaart |

### Planning

1.  **0:00 tot 0:30:** concept vastleggen, mockdata voor Tom en Lien afwerken.
2.  **0:30 tot 2:30:** bouwen in Lovable. Eén persoon doet het landschap, één de backoffice, één de prompts en de score, één de pitch en slides.
3.  **2:30 tot 3:15:** alles koppelen en de demo minstens vijf keer doorklikken. Neem een back-upvideo op.
4.  **3:15 tot 4:00:** pitch van 3 minuten drie keer hardop oefenen.

### Kernzin voor de pitch

"Vandaag ziet KBC de kinderbijslag. Met KBC Momentum ziet KBC maanden eerder dat er een kindje op komst is, en staat Kate klaar nog voor Tom en Lien erom vragen."
