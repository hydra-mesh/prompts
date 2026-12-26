# Library-review

Voer deze opdracht uit in de doelrepository die de gebruiker in Codex heeft geopend. Het resultaat staat rechtstreeks op `main`, met herstelde fouten, reproduceerbare metingen en documentatie die klopt met de geteste code. Een andere ontwikkelaar moet de library kunnen installeren, gebruiken en de belangrijkste proeven kunnen herhalen.

## Testmethodes

Gebruik dit overzicht bij het testplan. Noteer per relevante methode de proef, het slaagcriterium en de uitkomst. Markeer een toepasselijke maar onuitvoerbare proef als geblokkeerd en vermeld de reden.

| Methode | Kernvraag |
| --- | --- |
| **Property-based testing** | Welke eigenschappen moeten voor alle geldige invoer blijven gelden? |
| **Model-based testing** | Komt de toestand na elke handeling overeen met een onafhankelijk model? |
| **Metamorphic testing** | Heeft een gecontroleerde wijziging van de invoer het voorspelde effect op de uitkomst? |
| **Differential testing** | Leveren twee uitvoeringspaden voor dezelfde invoer gelijkwaardige resultaten? |
| **Mutation testing** | Detecteert de suite een bewust aangebrachte fout in een kritieke regel? |
| **Contract testing** | Werken bestaande consumers, types en berichtformaten nog? |
| **Fuzz testing** | Reageert de API voorspelbaar op gegenereerde invoer en reeksen handelingen? |
| **Race-condition testing** | Wat gebeurt er wanneer callbacks en annuleringen in een andere volgorde aankomen? |
| **Fault injection** | Blijft de library bruikbaar na een gecontroleerde storing? |
| **Combinatorial testing** | Welke combinatie van browser, backend en configuratie veroorzaakt een fout? |
| **Load testing** | Haalt de library haar doel bij normale belasting? |
| **Spike testing** | Hoe verwerkt ze een plotselinge piek en hoe snel herstelt ze? |
| **Stress testing** | Waar bereikt ze haar capaciteitsgrens en hoe gaat ze met overbelasting om? |
| **Soak testing** | Blijven snelheid, kwaliteit en resourcegebruik stabiel tijdens langdurig gebruik? |
| **Memory leak testing** | Welke objecten of resources blijven na herhaalde opruiming onbedoeld in leven? |
| **Cross-browser testing** | Werken dezelfde kernhandelingen in de ondersteunde browsers? |
| **Visual regression testing** | Blijven de schermen bruikbaar in verschillende lay-outs en bij vergroting? |
| **Accessibility testing** | Zijn bediening, focus, contrast en toegankelijke namen bruikbaar? |
| **Flaky test detection** | Welke tests hangen af van timing, volgorde of gedeelde toestand? |

## 1. Begin bij wat de gebruiker doet

- **Nulmeting.** Lees de lokale werkinstructies, README’s, publieke exports, ondersteunde platforms en workflows. Noteer de startcommit. Installeer vanuit een schone checkout en draai de gedocumenteerde build, compilerchecks, lint en tests. Bewaar bestaande fouten vóór je wijzigingen maakt.
- **Consumerproef.** Volg het installatievoorbeeld letterlijk in een apart minimaal project. Importeer de publieke API zoals een gebruiker dat doet en voer een volledige kernhandeling uit. Controleer waar relevant packaging, types, workers en laadpaden in de gebouwde versie.
- **Testplan.** Kies op basis van het contract en de code de belangrijkste faalwijzen. Noteer per proef de invoer, de verwachte uitkomst en een waarneembaar slaagcriterium. Voor een streaminglibrary kan dat bijvoorbeeld zijn dat na herstart ieder bevestigd segment precies eenmaal bij de consumer aankomt.

## 2. Verdeel het werk

- **Gebruik subagents waar mogelijk.** Verdeel onafhankelijke onderzoeken meteen: bijvoorbeeld API en architectuur, storingen en duurbelasting, browsercompatibiliteit, en documentatie en CI. Geef elke agent een afgebakende vraag, een testomgeving en een concreet op te leveren resultaat.
- **Test grondig.** Benut de beschikbare tijd, hardware en parallelle capaciteit. Kies dekking op basis van de gevolgen van een fout. Korte rooktests zijn het begin van de kwalificatie.
- **Houd metingen vergelijkbaar.** Gebruik aparte checkouts of duidelijk toegewezen bestanden voor parallelle wijzigingen. Voer concurrerende CPU-, GPU- en geheugenmetingen op dezelfde machine na elkaar uit, behalve wanneer gelijktijdige belasting juist de proef is.
- **Eén agent integreert.** De hoofdagent controleert bevindingen, ontdubbelt meldingen, combineert de wijzigingen en herhaalt de eindtests op dezelfde revisie. Als subagents ontbreken, voer je dezelfde onderzoeken zelf uit.

## 3. Test correctheid, belasting en herstel

- **Normaal gebruik en grenzen.** Test lege, ongeldige en grote invoer, grenswaarden, gelijktijdige aanroepen en herhaald gebruik voor zover het contract die situaties kent. Controleer behalve de terugkeerwaarde ook wat de consumer daarna nog kan doen.
- **Storingen.** Onderbreek een relevante bewerking, annuleer tijdens initialisatie, verbreek een verbinding of laat een afhankelijkheid falen. Herstart daarna. Controleer volgorde, verloren of dubbele resultaten, oude callbacks en het vrijgeven van middelen.
- **Duurproef.** Bouw ten minste één representatieve, herhaalbare belastingstest. Leg duur, invoer, warming-up, herhalingen, hardware en versies vast. Meet relevante grootheden zoals doorvoer, p95-vertraging, wachtrijgroei en achterblijvende workers of listeners. Noteer bij geheugenmetingen wat het meetinstrument werkelijk ziet.
- **Browsers.** Test de browserpaden in Chromium, Firefox en WebKit waar uitvoerbaar. Onderscheid echte Safari van Playwright WebKit en fysieke GPU’s van software-adapters. Voor microfoons, meerdere toestellen of andere hardware rapporteer je de werkelijk gebruikte opstelling.
- **Ontbrekende dekking.** Rond alle beschikbare proeven af. Geef voor elke geblokkeerde proef de reden, het exacte commando of de handelingen en het verwachte resultaat.

### Laat de foutgeschiedenis de tests sturen

Lees vóór de eerste wijziging recente bugfixes, bijbehorende testdiffs, meetrapporten en mislukte Actions-runs. Noteer **welke test de fout aantoonde** als dat is vastgelegd. Een later toegevoegde regressietest bewijst alleen dat die het probleem kan reproduceren. Herhaal de proef waar praktisch op de oude en de herstelde revisie met dezelfde test. Zoek daarna naar dezelfde fout in verwante functies en adapters.

Maak in het werkverslag een compacte matrix met **risico · proef · verwacht gedrag · gemeten resultaat · bewijs**. Gebruik onderstaande technieken waar ze bij het publieke contract passen. Bespreek ontbrekende dekking bij de belangrijkste risico’s. Benut bestaande testharnassen en leg nieuwe regressies vast in de normale suite.

### Controleer wat correct is, ook zonder exact verwacht antwoord

| Testvorm | Zo voer je de proef uit |
| --- | --- |
| Eigenschapstest | Formuleer een regel die voor alle toegestane invoer geldt. Denk aan oplopende sampleposities, eindige waarden of een wachtrij binnen de opgegeven limiet. Controleer de regel na iedere stap. |
| Modelgebaseerde test | Maak een klein onafhankelijk model van de toegestane toestanden en overgangen. Speel dezelfde reeks af op model en library. Vergelijk na elke stap de returnwaarde, events en zichtbare toestand. |
| Metamorfische test | Verander de invoer op een manier waarvan je het effect kent. Als pakketgrenzen vrij zijn, moet dezelfde bytestroom in andere blokgroottes na afronding dezelfde bytes opleveren. Benoem de voorwaarden en toegestane afwijking vooraf. |
| Differentiële test | Voer identieke gevallen uit op twee paden, bijvoorbeeld worker en hoofddraad of geoptimaliseerde code en een eenvoudige referentie. Onderzoek verschillen aan de hand van het contract. |
| Contract- en compatibiliteitstest | Test het echte distributieartefact vanuit een consumer. Controleer bestaande imports, types, foutcodes en waar relevant oudere configuraties of berichten. Test bij gegenereerde exports of een geïsoleerde bronwijziging overal correct doorwerkt. |
| Mutatietest | Verander tijdelijk één kritieke regel in een geïsoleerde checkout, bijvoorbeeld een grenswaarde of een controle op verouderde resultaten. Controleer dat de relevante test om de juiste reden faalt. Onderzoek overlevende wijzigingen op ontbrekende assertions of gelijkwaardig gedrag. Herstel de bron vóór oplevering. |

### Dwing lastige timing en herstel af

- **Wedlopen en callbacks.** Gebruik bestuurbare promises of expliciete synchronisatiepunten. Start A, annuleer A, start B en lever A pas daarna af. Laat een callback zichzelf afmelden en opnieuw aanmelden, of tijdens levering stoppen. Toets aantallen en volgorde van events, eenmalige opruiming en isolatie van B. Bewaar ook het uitvoeringsschema bij een fout.
- **Klok en levenscyclus.** Test vlak vóór, op en na een deadline. Simuleer grove klokstappen, jitter, een grote tijdsprong en hervatten na een pauze. Controleer daarnaast in een echte browser wat er bij een achtergrondtab en terugkeer gebeurt. Meet prestaties met een echte klok.
- **Foutinjectie.** Laat op een gecontroleerde testopstelling een vereiste API ontbreken, een worker vastlopen, een schrijfactie openblijven of een deelbewerking falen. Herhaal met een trage en een gezonde deelnemer tegelijk. Controleer dat de gezonde deelnemer vooruitgaat en dat na herstel een nieuwe geldige aanvraag slaagt.
- **Netwerk en streams.** Test waar relevant verlies, vertraging, duplicaten en omgekeerde volgorde op de laag waar die kunnen optreden. Onderbreek een overdracht halverwege, verbind opnieuw en controleer de ontvanger op ontbrekende, dubbele of verouderde resultaten. Vermeld op welke laag de storing is nagebootst.
- **Configuraties.** Combineer relevante factoren zoals browser, backend, cachetoestand en ontbrekende API. Gebruik paarsgewijze dekking bij een grote matrix. Voeg expliciet risicovolle combinaties van drie of meer factoren toe die uit eerdere fouten blijken.

### Belastingproeven

Leg vooraf de werklast, duur, meetinterval, verwachte grenzen en stopcriteria vast. Gebruik dezelfde kernhandeling in de vier proeven. Rapporteer per fase doorvoer, p95-vertraging, fouten, wachtrij en relevante resources.

- **Load testing** — Meet na opwarming de normale belasting. Leg vast hoeveel werk de library per seconde correct afrondt en hoe lang gebruikers wachten. Gebruik dit als referentie voor herstel.
- **Spike testing** — Spring vanuit de basislast in één stap naar een korte piek, bijvoorbeeld tienmaal zoveel gelijktijdige aanvragen binnen de capaciteit van de testopstelling. Keer abrupt terug naar de basislast. Meet geweigerde, verloren of dubbele resultaten, de maximale wachtrij en de tijd tot de vooraf gekozen herstelgrenzen weer gehaald worden. Controleer dat een nieuwe geldige aanvraag slaagt.
- **Stress testing** — Verhoog de druk stapsgewijs tot de eerste afgesproken grens of het stopcriterium. Noteer waar de doorvoer stagneert, hoe de library nieuw werk afremt of weigert en of annuleren en herstellen blijven werken.
- **Soak testing** — Houd een representatieve belasting langere tijd aan. Vergelijk na opwarming gelijke tijdvakken aan het begin, midden en einde. Controleer of achterstand, geheugengebruik en vertraging blijven oplopen. Vermeld de werkelijke duur en voer na afloop een opruim- en herstartproef uit.

### Meet kwaliteit en opruiming

1. **Memory leak testing en resourcebalans.** Herhaal starten, annuleren en opruimen in dezelfde sessie. Tel aangemaakte en vrijgegeven workers, timers, listeners, object-URL’s, tracks en buffers waar relevant. Vergelijk na opwarming meerdere rustpunten. Onderzoek blijvende groei met snapshots en zoek welke referenties objecten vasthouden.
2. **Meetbetrouwbaarheid.** Controleer statistiek met kleine handmatig berekende reeksen, ontbrekende waarden en identieke samples. Rapporteer aantallen, spreiding, ontbrekende metingen en koude en warme runs apart. Vergelijk dezelfde invoer per geval, wissel de volgorde waar zinvol en verander één factor per proef.
3. **Kwaliteit per groep.** Splits resultaten uit waar gemiddelden verlies verbergen, bijvoorbeeld per taal, spreker, apparaat of backend. Gebruik bij niet-deterministische modellen een vaste referentieset, herhalingen en een vooraf vastgelegde kwaliteitsmaat. Houd synthetische tests van de meetopstelling apart van echte modeluitvoer.

### Fuzz de publieke API

- **Definieer het verwachte gedrag.** Leg per ingang vast wat een geldig resultaat is en hoe ongeldige invoer wordt afgehandeld. Controleer het resultaat inhoudelijk. Bij ongeldige invoer verwacht je de gedocumenteerde fallback, een foutresultaat of een gerichte exception die de aanroeper kan opvangen. Toets ook afgewezen promises. De foutmelding moet duidelijk maken welk argument of welke toestand het probleem veroorzaakt.
- **Genereer invoer en handelingen.** Combineer geldige waarden met verkeerde types, ontbrekende velden, lege verzamelingen, Unicode en waarden rond ondersteunde grenzen. Roep een JavaScript-API ook aan vanuit gewoon JavaScript. Genereer voor interfaces met toestand reeksen zoals initialiseren → geldige update → ongeldige update → geldige update → opruimen. Controleer na iedere stap de toestand en het gedrag van andere instanties.
- **Maak fouten herhaalbaar.** Gebruik vaste seeds in de gewone CI-run. Bied een uitgebreidere run met instelbare seed en aantal gevallen. Noteer bij een fout de seed, invoer, handelingen en het herhaalcommando. Verklein het geval en bewaar het als regressietest.

### Controleer browsergedrag en zichtbare layout

- **Laden en gebruiken.** Laad het gebouwde pakket vanuit een consumer in Chromium, Firefox en WebKit. Doorloop dezelfde kernhandeling in elke engine en rapporteer ontbrekende dekking. Test waar relevant het projectsubpad, vertraagde assets en herstel na een laadfout.
- **Visuele interfaces.** Test een breed en smal scherm, een smalle container binnen een brede pagina, lange tekst en 200% zoom of tekstvergroting. Neem waar relevant vertraagde fonts en verminderde beweging mee. Controleer dat bediening bereikbaar blijft, labels leesbaar zijn en content en focusranden binnen de bedoelde grenzen vallen.
- **Automatiseer de verwachtingen.** Gebruik DOM-, focus- en geometriecontroles voor functionele eisen en screenshots voor visuele regressies. Leg toegestane browserverschillen vast. Bij een library zonder eigen UI volstaan de toepasselijke browser- en consumercontroles.
- **Toegankelijkheid.** Combineer een automatische scan met een volledige kerntaak via het toetsenbord. Controleer focusvolgorde, zichtbare focus, toegankelijke namen, werkelijk toegepast contrast en leesbaarheid bij verminderde beweging. Noteer wat nog een handmatige schermlezertest vraagt.
- **Visuele regressies.** Maak referentiebeelden per stabiele omgeving met vaste fonts, viewport en animatiestatus. Onderzoek afwijkingen vóór je een referentiebeeld vervangt.

## 4. Beoordeel de structuur en herstel oorzaken

- **Kijk voorbij de gewijzigde functie.** Volg aanroepers, gegevensstroom, eigenaarschap van toestand en foutafhandeling over modulegrenzen. Zoek bijvoorbeeld naar dezelfde beslisregel op drie plekken of functies die laden, plannen én opslaan. Bepaal of de oorzaak lokaal is of een samenhangende refactor vraagt.
- **Schrijf kleine, leesbare functies.** Geef de voorkeur aan functionele stijl: pure berekeningen met expliciete invoer en uitvoer, immutable data waar praktisch, en I/O aan de rand. Zo kan een testharnas direct de kernlogica aanroepen. Een object of klasse past goed wanneer die een resource of levenscyclus duidelijk beheert.
- **Gebruik het typesysteem.** Geef in JavaScript-ecosystemen de voorkeur aan TypeScript met strikte compilerchecks. Benut in andere talen de passende typechecker, compilerwaarschuwingen en exhaustieve controles. Valideer onbekende invoer aan de grens. Behoud de gedocumenteerde JavaScript-API bij een interne typeverbetering.
- **Ontdubbel gedeeld gedrag.** Breng dezelfde domeinregel op één logische plaats onder. Controleer vóór samenvoegen of de betrokken callers dezelfde semantiek en foutafhandeling nodig hebben. Maak een abstractie wanneer die verantwoordelijkheden aantoonbaar verduidelijkt.
- **Bescherm gedrag.** Reproduceer elke gevonden fout. Leg bij een grotere refactor eerst het bestaande publieke gedrag vast. Voeg een gerichte regressietest toe die de oorspronkelijke fout zichtbaar maakt en verifieer de reparatie via de normale ingang. Onderbouw optimalisaties met dezelfde meting vóór en na, inclusief correctheid en kwaliteit.
- **Sluit elke wijziging af.** Draai de relevante tests en controleer meteen de bijbehorende documentatie. Vermeld bij een structurele ingreep kort de oorzaak, het gekozen ontwerp en de gevolgen voor bestaande consumers.

## 5. Documenteer dicht bij de code

- **Hoofd-README.** Leg in eenvoudige taal uit wat de library doet, hoe iemand begint en waar de details staan. Voer het kortste werkende voorbeeld daadwerkelijk uit.
- **Module-README.** Zet uitleg in de map waar de code staat. Plaats de benchmarkinstructies bijvoorbeeld bij de benchmark. Gebruik de hoofd-README als wegwijzer. Werk bij het verplaatsen van bestaande uitleg ook verwijzingen bij.
- **Functiedocumentatie.** Geef functies en methoden een korte documentatiezin in de conventie van de taal. Beschrijf het resultaat of het effect voor de aanroeper. Bijvoorbeeld: “Geeft de laatst bevestigde samplepositie terug, zodat een nieuwe worker op de juiste plek hervat.” Voeg eenheden, bijwerkingen of opruimplichten toe waar ze van belang zijn.
- **Schrijf scanbaar.** Gebruik korte alinea’s, duidelijke tussenkoppen, **vette kernwoorden** en bullets waar die helpen. Leg een contract eenmaal vast en verwijs ernaar vanuit andere plekken.

## 6. Verifieer de oplevering

- **GitHub Actions.** Controleer triggers, matrix, jobs en resultaatcodes. Ga na of een kapotte test een falende job oplevert. Laat de kernproeven en de korte fuzzsuite draaien bij een push naar `main`. Geef duur- en hardwaretests een afzonderlijk uitvoerbare route en beschrijf hoe je hun resultaat terugvindt.
- **Testniveaus.** Houd de snelle suite op elke push uitvoerbaar. Plan bredere browser-, integratie- en belastingproeven periodiek of op aanvraag. Geef per niveau het herhaalcommando, de criteria en de locatie van de rapporten. Voer tijdens de review de relevante uitgebreide proeven ook echt uit.
- **Wisselvallige tests.** Bewaar de eerste fout met de seed, uitvoeringsvolgorde, trace en relevante omgevingsgegevens. Draai de proef afzonderlijk en met de volledige suite, ook in een andere volgorde. Rapporteer een geslaagde herkansing apart en onderzoek gedeelde toestand of timing. Gebruik voor alle rapporten uitsluitend deelbare testgegevens.
- **Eindcontrole.** Herhaal installatie, compilerchecks, lint, build, tests en consumerproef op de uiteindelijke revisie. Haal de laatste `main` op, integreer tussentijdse wijzigingen en herhaal de controles op de geïntegreerde versie. Commit en push rechtstreeks naar `main` zonder force-push of pull request. Volg de Actions-run voor de gepushte commit en herstel oplosbare fouten. Controleer bij een deployment ook de live versie. Onderscheid lokale testresultaten, CI en fysieke tests.
- **Eindrapport.** Link de eindcommit en de bijbehorende Actions-run. Rapporteer ook de geteste browsers, relevante layoutcontexten, fuzzdekking en herhaalcommando’s. Vat samen wat is hersteld, welke architectuurbeslissingen zijn genomen en wat de metingen vóór en na laten zien. Vermeld per belangrijke proef de omgeving en de uitkomst: geslaagd, gefaald, overgeslagen of geblokkeerd. Geef bij open punten het effect op de gebruiker en wat nodig is om ze af te sluiten.

## Praktijkvoorbeelden en bronnen

Gebruik deze Hydra-voorbeelden om zelf een gerichte proef te ontwerpen. De links verwijzen naar de onderzochte revisies.

| Library | Proef en bevinding |
| --- | --- |
| [peer-network](https://github.com/hydra-mesh/peer-network/blob/f882dd3231aa9a0e4a4f491e0120bf4062e5c30e/tests/STRESS.md) | Een schrijfoperatie bleef hangen terwijl een andere bestemming bereikbaar moest blijven. Controleer ook opnieuw afsluiten vanuit een callback en vrijgave na een RPC-deadline. |
| [device-profiler](https://github.com/hydra-mesh/device-profiler/blob/98e2b55d3d061a8869cdb7c9d129d14b8ea25dfb/scripts/README.md) | Annuleren tijdens de resultaatcallback gaf negen opruimacties voor zes workers. De regressieproef telt per resource en controleert wat achterblijft. |
| [audio-fusion](https://github.com/hydra-mesh/audio-fusion/blob/15bb00341b40034590d8c86c8235a49f6dbdbbcc/diagnostics/README.md) | Het vertrek van één bron kon audio van een gezonde bron wissen. Al 0,25 ms jitter kon de analyse herhaaldelijk resetten. Controleer de inhoud van beide uitgangen na herstel. |
| [brand](https://github.com/hydra-mesh/brand/blob/c9f92b88b07637e16685dc9c9f943505f96dd1e5/scripts/accessibility.md) | Controleer de werkelijk toegepaste tekstkleur en achtergrond in de browser naast de tokenwaarden. Onderzoek onbesliste resultaten van de toegankelijkheidsscan apart. |
| [transcription](https://github.com/hydra-mesh/transcription/blob/5ec1fa488e31b4b4c26894417678a1a48c62a26a/docs/PROFILING.md) | Vergelijk dezelfde fragmenten los en samengevoegd, met een gelijk aantal referentiewoorden. Een lage totale woordfout kan een weggevallen zachte spreekbeurt verbergen. |

### Methodes om verder te lezen

- [Toestandsmodellen](https://fast-check.dev/docs/guides/model-based-testing/) en [gecontroleerde asynchrone volgordes](https://fast-check.dev/docs/guides/race-conditions/) bij fast-check.
- [Metamorfische tests](https://idus.us.es/items/a8835a99-987a-4841-8f14-a4a824507ebd), [mutatietests](https://stryker-mutator.io/docs/) en [combinaties van configuraties](https://csrc.nist.gov/Projects/automated-combinatorial-testing-for-software/software-testing-methodology/dos-and-don-ts-of-testing).
- [Belastingprofielen](https://grafana.com/docs/k6/latest/testing-guides/test-types/), [geheugenonderzoek](https://developer.chrome.com/docs/devtools/memory-problems) en [achtergrondtabs](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API).
- Playwright over [tijd sturen](https://playwright.dev/docs/clock), [visuele regressies](https://playwright.dev/docs/test-snapshots), [toegankelijkheid](https://playwright.dev/docs/accessibility-testing) en [herhalingen na fouten](https://playwright.dev/docs/test-retries).
