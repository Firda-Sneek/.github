# Een duidelijke naam voor je repository

Een goede naam helpt anderen begrijpen wat ze in een repository vinden. Je hoeft daarvoor nog niet veel van GitHub te weten. Deze gids legt de naamgeving stap voor stap uit.

Dit bestand is de leidende richtlijn voor de **beoogde naamgeving**. Het betekent niet dat alle bestaande repositories al zo heten. We hernoemen bestaande repositories niet zonder overleg.

> Alle voorbeeldnamen in deze gids zijn verzonnen. Ze vormen geen overzicht van bestaande repositories, projecten of studenten.

## 1. Wat geef je een naam?

Een **repository**, vaak afgekort tot **repo**, is een projectmap op GitHub met bestanden en hun wijzigingsgeschiedenis. Er kan bijvoorbeeld een applicatie, een lessenreeks of een verzameling sjablonen in staan.

Een **organisatie** is een gezamenlijke plek op GitHub die meerdere repositories kan beheren. In een adres als `github.com/voorbeeldschool/project.buurtbibliotheek` is `voorbeeldschool` de organisatie en `project.buurtbibliotheek` de repositorynaam. Ook dit adres is verzonnen.

We spreken hieronder over de **repositorynaam**. Dat is niet automatisch de naam van de applicatie, het product, een package of een map op je eigen computer.

## 2. De vorm: `prefix.kebab-case`

Onze doelconventie bestaat uit drie onderdelen:

```text
project.buurtbibliotheek
─────── ────────────────
 prefix   beschrijvende naam
       ↑
     één punt
```

- Het **prefix** is het eerste stukje. Het vertelt bij welke soort werk de repository hoort. Kies uit `template`, `tool`, `curriculum`, `docent`, `project` en `demo`.
- De **punt** scheidt het prefix van de beschrijvende naam. Gebruik één punt als scheiding, geen spatie, underscore of koppelteken.
- **Kebab-case** betekent: kleine letters, met een koppelteken tussen losse woorden. Bijvoorbeeld `controle-van-roosters`. Geen spaties, underscores of hoofdletters.

Een Nederlands samengesteld woord blijft gewoon één woord: `buurtbibliotheek` hoeft niet `buurt-bibliotheek` te worden. Maak de naam kort, maar niet zo kort dat niemand hem meer begrijpt. Gebruik bij voorkeur duidelijke Nederlandse woorden zonder accenten of andere bijzondere tekens. Een herkenbare productnaam mag blijven.

| Goed voorbeeld | Waarom? |
| --- | --- |
| `project.buurtbibliotheek` | Prefix en onderwerp zijn duidelijk. |
| `tool.controle-van-roosters` | Losse woorden zijn verbonden met koppeltekens. |
| `curriculum.basis-van-netwerken` | Je ziet dat het om lesinhoud gaat. |
| `project.boekenmaat` | Een herkenbare productnaam kan ook als korte naam dienen. |

| Niet volgens deze conventie | Betere vorm | Wat verandert er? |
| --- | --- | --- |
| `Project.BuurtBibliotheek` | `project.buurtbibliotheek` | Kleine letters. |
| `tool_controle_van_roosters` | `tool.controle-van-roosters` | Punt na het prefix; daarna koppeltekens tussen woorden. |
| `project-buurtbibliotheek` | `project.buurtbibliotheek` | Een punt scheidt prefix en naam. |
| `curriculum.basis.van.netwerken` | `curriculum.basis-van-netwerken` | Geen extra punten tussen woorden. |
| `mijn nieuwe project` | `project.buurtbibliotheek` | Beschrijf het onderwerp, niet alleen dat iets nieuw is. |

Sommige slechte voorbeelden zijn ook geen bruikbare GitHub-naam zoals geschreven. De tabel laat vooral zien welke schrijfwijze we bedoelen; wat GitHub technisch accepteert is niet automatisch onze conventie.

## 3. Waarom gebruiken we een prefix?

Als namen alfabetisch worden gesorteerd, staan repositories met hetzelfde prefix bij elkaar. Je vindt bijvoorbeeld hulpmiddelen bij `tool.` en lesmateriaal bij `curriculum.`. Je kunt bovendien op zo’n begin van een naam zoeken.

Het prefix helpt ook bij verwachtingen: een `demo` is een demonstratie, terwijl een `tool` bedoeld is om werk uit te voeren. Je hoeft daardoor niet eerst elke repository te openen.

Een prefix verandert **geen** toegangsrechten. `docent.` betekent niet automatisch privé en `curriculum.` betekent niet automatisch openbaar. Zichtbaarheid is een afzonderlijke GitHub-instelling.

## 4. Kies het prefix op basis van het doel

Kijk naar de belangrijkste reden waarom de repository bestaat. De gebruikte programmeertaal of het framework bepaalt meestal niet het prefix.

**Het doel bepaalt het prefix, niet de auteur.** Een jaarplanning van wat studenten leren en doen hoort bij `curriculum`, ook als een docent die schrijft. `docent` is bedoeld voor persoonlijke of gezamenlijke organisatie van het docentwerk. Verzonnen voorbeelden: `curriculum.leerroute-webontwikkeling` voor een leerplanning en `docent.overlegplanning` voor de organisatie van docentoverleg.

### `template`: iets herbruikbaars om op voort te bouwen

Gebruik dit voor sjablonen en huisstijlcomponenten die meerdere documenten of projecten kunnen gebruiken. Denk aan een documentsjabloon of een gedeelde vormgevingslaag.

**Verzonnen voorbeelden:** `template.voorbeeldbrief` en `template.schoolstijl`.

Een repository met één ingevulde brief is niet vanzelf een template. Het gaat om het herbruikbare uitgangspunt. Dit prefix is ook niet hetzelfde als de aparte GitHub-instelling waarmee een repository als template kan worden aangeboden.

### `tool`: een hulpmiddel dat werk uitvoert

Gebruik dit voor software of scripts waarvan het hoofddoel is om een terugkerende taak uit te voeren of te automatiseren. Het hulpmiddel wordt gebruikt om iets anders te maken, controleren of verwerken.

**Verzonnen voorbeelden:** `tool.controle-van-roosters` en `tool.afbeeldingen-verkleinen`.

Een tool kan klein of groot zijn. Eén script kan een tool zijn; een applicatie met meerdere schermen ook. De omvang bepaalt het prefix niet.

### `curriculum`: materiaal om van te leren of les mee te geven

Gebruik dit voor onderwijsinhoud: lessen, lessenreeksen, uitleg, oefeningen en bijbehorende materialen.

**Verzonnen voorbeelden:** `curriculum.basis-van-netwerken` en `curriculum.toegankelijke-websites`.

Bevat een lessenreeks ook scripts die de hand-outs maken? Dan kan het nog steeds curriculum zijn: de lessen zijn het hoofddoel, de scripts helpen daarbij.

### `docent`: planning en werkorganisatie voor docenten

Gebruik dit voor de organisatie van het docentwerk, zoals planningen, overzichten of werknotities. Het verschil met curriculum is het doel: werk organiseren in plaats van lesinhoud aanbieden.

**Verzonnen voorbeelden:** `docent.weekoverzicht` en `docent.planning-onderwijsontwikkeling`.

De naam is geen beveiliging. Controleer de gewenste zichtbaarheid afzonderlijk.

### `project`: een afgebakend project of een projectopdracht

Gebruik dit voor een concrete projectopdracht, de uitwerking daarvan of de applicatie die bij zo’n project hoort. Een project kan ook uit alleen een opdrachtbeschrijving bestaan.

**Verzonnen voorbeelden:** `project.buurtbibliotheek` en `project.boekenmaat`.

Een applicatie is niet automatisch een tool. Een bibliotheekapplicatie die als afgebakend project wordt ontwikkeld, kan bijvoorbeeld onder `project` vallen. Als het doel later verandert, bespreek dan eerst of een ander prefix nodig is.

### `demo`: een gericht voorbeeld van hoe iets werkt

Gebruik dit voor een demonstratie van een techniek of werkwijze. Het belangrijkste doel is iets laten zien, niet een volledige projectopdracht uitvoeren of een dagelijks hulpmiddel aanbieden.

**Verzonnen voorbeelden:** `demo.formuliervalidatie` en `demo.bestanden-uploaden`.

Een losse demonstratie binnen een complete lessenreeks betekent niet dat de hele lessenreeks een `demo` moet heten.

## 5. Twijfel je tussen project, tool en template?

Stel jezelf deze vraag: **wat komt iemand hier vooral halen?**

| Wat iemand vooral komt halen | Waarschijnlijk prefix |
| --- | --- |
| Een herbruikbaar uitgangspunt of gedeelde vormgeving | `template` |
| Een hulpmiddel om een taak mee uit te voeren | `tool` |
| Een concrete opdracht of de bijbehorende projectuitwerking | `project` |

Een verzonnen voorbeeld met brieven:

- Een herbruikbare briefopmaak: `template.voorbeeldbrief`.
- Een programma dat uit invoer automatisch brieven maakt: `tool.brievenmaker`.
- Een afgebakende opdracht om een brievenapplicatie te ontwikkelen: `project.brievenportaal`.

Dezelfde technologie kan dus onder verschillende prefixes vallen. Kies niet automatisch `tool` omdat er code staat of `template` omdat een project ergens een sjabloon gebruikt. Bij meerdere doelen kies je het belangrijkste doel. Kun je dat nog niet uitleggen, vraag dan eerst mee te denken aan een docent of repositorybeheerder.

## 6. Stap voor stap een naam kiezen

1. **Beschrijf het doel in één zin.** Bijvoorbeeld: “Dit is een lessenreeks over toegankelijke websites.”
2. **Bepaal de soort inhoud.** Is het lesmateriaal, docentorganisatie, een template, een tool, een project of een demo? Gebruik de uitleg hierboven.
3. **Kies een korte, herkenbare naam.** Beschrijf het onderwerp. Gebruik bij voorkeur Nederlands; behoud een productnaam als die al duidelijk is.
4. **Schrijf de naam in kebab-case.** Kleine letters, geen spaties of underscores, koppeltekens tussen losse woorden.
5. **Zet prefix en naam samen met een punt.** Bijvoorbeeld `curriculum.toegankelijke-websites`.
6. **Controleer op een bestaande naam.** Zoek in de repositories van de organisatie. Een naam die al in gebruik is, kan niet voor een tweede repository in dezelfde organisatie worden gebruikt. Vertrouw niet op alleen een verschil in hoofdletters.
7. **Controleer of een speciale GitHub-naam nodig is.** Zie de uitzonderingen hieronder. Die namen veranderen we niet naar deze conventie.
8. **Laat je keuze controleren als je twijfelt.** Bespreek ook met de beheerder waar de repository hoort en welke zichtbaarheid nodig is. Een naam kiezen is geen toestemming om een repository te maken of te hernoemen.

Korte eindcontrole:

- [ ] Het doel is in één zin uit te leggen.
- [ ] Het prefix past bij het hoofddoel.
- [ ] Er staat één punt tussen prefix en naam.
- [ ] De rest van de naam gebruikt kleine letters en zo nodig koppeltekens.
- [ ] De naam is duidelijk zonder de bestanden te openen.
- [ ] Er is geen naamconflict of speciale GitHub-uitzondering.
- [ ] Een eventuele hernoeming is eerst afgestemd en goedgekeurd.

## 7. Veelgemaakte fouten

- **Alleen de techniek noemen.** `project.php` vertelt weinig over wat je maakt. Een onderwerpnaam zoals het verzonnen `project.buurtbibliotheek` helpt meer. Technologie mag in de naam als die echt nodig is om de identiteit te begrijpen, bijvoorbeeld bij een demonstratie van die technologie.
- **Een tijdelijk label gebruiken.** Namen als `nieuw`, `test2` of `definitief-nieuw` worden snel onduidelijk. Kies een naam die over een paar maanden nog klopt.
- **Afkortingen bedenken die alleen jij kent.** Een iets langere duidelijke naam is beter dan een onbegrijpelijke korte naam.
- **Elk woord uit elkaar trekken.** Kebab-case maakt `jaaroverzicht` niet automatisch `jaar-over-zicht`. Gebruik gewone Nederlandse woorden.
- **Alle code als tool indelen.** Code kan ook bij een project, demo of lessenreeks horen.
- **Het prefix zien als een toegangsregel.** Een docentprefix schermt niets af. De GitHub-zichtbaarheid en rechten staan daar los van.
- **Een bestaande naam zelfstandig “verbeteren”.** Verwijzingen van anderen kunnen daarvan afhangen. Overleg eerst.

## 8. Speciale GitHub-namen blijven uitzonderingen

Sommige namen hebben bij GitHub een speciale functie. Daar zetten we geen gewoon prefix voor:

- **`.github`** kan organisatiebrede standaardbestanden bevatten en het openbare organisatieprofiel ondersteunen.
- **`<organisatie>.github.io`** is de speciale naam voor een GitHub Pages-site van een organisatie. Vervang `<organisatie>` door de echte organisatienaam; schrijf de punthaken niet mee. Dit is een naamvorm, geen bestaande repository uit onze inventaris.
- **`.github-private`** wordt gebruikt voor een organisatieprofiel dat alleen leden kunnen zien.

Een map met de naam `.github` **binnen** een gewone repository is iets anders dan een repository die `.github` heet. Zo’n map is geen reden om de repository zelf een speciale naam te geven.

## 9. Repositorynaam, productnaam en packagenaam zijn verschillend

Een repositorynaam is de naam van de plek op GitHub. De productnaam is wat gebruikers herkennen. Een **package-ID** is een technische naam waarmee andere code een pakket kan opzoeken of importeren.

De verzonnen repository `project.boekenmaat` kan bijvoorbeeld het product **Boekenmaat** bevatten. De productnaam hoeft niet de punt en het prefix over te nemen.

Hetzelfde geldt voor packages. Een Typst-package gebruikt bijvoorbeeld een import met een namespace, naam en versie; een npm-package kan een eigen naam of een naam met een scope hebben. Die identifiers volgen hun eigen regels en verwijzingen. Neem `prefix.kebab-case` dus niet blind over in Typst- of npm-package-ID’s.

Een repository hernoemen vereist **niet automatisch** dat ook de productnaam, package-ID of versie verandert. Bespreek zulke wijzigingen apart: andere projecten kunnen ervan afhankelijk zijn.

## 10. Een bestaande repository hernoemen

Hernoem geen repository van iemand anders op basis van deze gids. Ook bij je eigen repository kunnen anderen afhankelijk zijn van de huidige naam.

**Eerst afstemmen en toestemming vragen:**

1. Leg aan de verantwoordelijke docent of repositorybeheerder uit waarom een andere naam beter past.
2. Spreek de nieuwe naam af en controleer op naamconflicten en speciale functies.
3. Breng in kaart waar de oude naam gebruikt wordt. Denk aan README-links, clone-instructies, workflows, scripts, koppelingen met andere repositories en eventuele websites.
4. Spreek af wie de wijziging uitvoert en wanneer. Alleen een bevoegde persoon voert de goedgekeurde hernoeming uit.

**Pas na de geautoriseerde hernoeming:**

- Werk verwijzingen en instructies bij. Vertrouw niet alleen op automatische doorverwijzingen.
- Controleer scripts en workflows die de oude repositorynaam of een vaste mapnaam gebruiken.
- Werk zo nodig de Git-remote bij. Een **remote** is het opgeslagen adres waarmee jouw lokale kopie contact maakt met GitHub. Laat een docent of beheerder hierbij helpen als je dit nog niet kent; controleer eerst de juiste repository en het nieuwe adres.
- Controleer betrokken websites en koppelingen. Wijzig product- en package-identifiers alleen als daar afzonderlijk voor is gekozen.
- Laat betrokken gebruikers weten welke verwijzingen of lokale instellingen zij moeten aanpassen.

Deze gids beschrijft naamgeving. Hij voert geen hernoemingen uit en geeft daar op zichzelf geen toestemming voor.
