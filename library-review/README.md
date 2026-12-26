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
| **Deterministic simulation testing** | Kun je een combinatie van vertraging, uitval en herstart met hetzelfde schema opnieuw afspelen? |
| **Crash consistency testing** | Welke gegevens zijn zichtbaar als een proces halverwege een schrijfactie stopt? |
| **Failover and recovery testing** | Neemt een nieuwe worker correct over en blijven late resultaten van de oude worker buiten de nieuwe sessie? |
| **Retry and idempotency testing** | Wat gebeurt er als de bewerking slaagt maar het antwoord verloren gaat? |
| **Backpressure testing** | Blijven geheugen, wachttijd en besturingsverkeer beheersbaar bij een trage ontvanger? |
| **Browser lifecycle testing** | Wat gebeurt er bij bevriezen, navigeren, terugkeren of het verwijderen van een tab uit het geheugen? |
| **Upgrade and rollback testing** | Kunnen oude en nieuwe clients naast elkaar draaien tijdens installatie en terugdraaien van een release? |
| **Boundary value analysis** | Wat gebeurt er vlak onder, op en boven een echte grens voor blokken, geheugen, tijd of berichten? |
| **Responsiveness testing** | Hoe snel reageert de app op invoer en annuleren tijdens zwaar werk? |
| **Convergence testing** | Komen deelnemers na gelijktijdige wijzigingen en herstel tot dezelfde juiste toestand? |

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

Raadpleeg de [praktijkproeven uit andere projecten](#praktijkproeven-uit-andere-projecten). Zoek ook zelf naar nieuwe foutmeldingen en gerepareerde regressies in vergelijkbare libraries. Leg bij de geselecteerde gevallen vast welke aanname je in deze repo hebt getoetst.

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

## Praktijkproeven uit andere projecten

**Kies op basis van het risico.** Lees de relevante gevallen vóór je het testplan afrondt. Onderzoek daarnaast recente issues, fixes, regressietests en technische artikelen van de gebruikte dependencies en vergelijkbare projecten. Zoek ook op het concrete symptoom. Controleer de betrokken versie, het platform en eventuele latere correcties.

**Maak er een Hydra-proef van.** Kies per belangrijk risico een concrete uitgangssituatie, verstoring en controle na herstel. Voer de proef via de publieke API uit. Leg bronlink, revisie, herhaalcommando en resultaat vast bij de test. Gebruik externe meldingen als onderzoeksvraag. Een fout in Hydra is pas aangetoond als je die hier reproduceert.

### Gedeelde technieken

1. **Deterministic simulation testing.** Geef in een testharnas klok, netwerklevering en workeruitval een bestuurbare volgorde. Bewaar seed én gebeurtenisvolgorde. Speel dezelfde combinatie terug en stop daarna de storingen. Controleer tijdens de storing wat altijd waar moet blijven en meet apart hoe lang het duurt tot de dienst weer bruikbaar is. Bevestig het kritieke pad vervolgens in een echte browser. [FoundationDB, simulatie en herstel](https://www.foundationdb.org/files/fdb-paper.pdf#page=9)
2. **Crash consistency testing.** Laat bij elke uitvoering de volgende lees-, schrijf- of allocatiestap falen. Herhaal eerst met één fout, daarna met een aanhoudende fout. Open de testopslag opnieuw na elke onderbreking. Eis een complete oude of nieuwe versie, of een expliciet herstelpad. Gebruik wegwerpdata en een instelbare foutadapter. [SQLite, I/O- en crashtests](https://www.sqlite.org/testing.html)
3. **Retry and idempotency testing.** Laat de ontvanger een bewerking afronden en houd alleen de bevestiging tegen. Herhaal met hetzelfde verzoek-ID en lever het oude antwoord als laatste. Controleer één zichtbaar effect waar het contract dat garandeert. Bij onzekere uitkomst moet de aanroeper dat kunnen herkennen. Meet bij gelijktijdig herstel van meerdere peers ook het totale aantal pogingen en de spreiding ervan. [AWS over retries, backoff en jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
4. **Backpressure testing.** Laat één afnemer tijdelijk niets lezen terwijl een tweede normaal blijft werken. Blijf werk aanbieden op een vooraf bepaald tempo. Meet aangeboden, geaccepteerd, afgerond en geweigerd werk afzonderlijk. Controleer de maximale wachtrij, de vertraging van een klein besturingsbericht en het leeglopen van de wachtrij na herstel. [Hydra-overdrachtstests](https://github.com/hydra-mesh/peer-network/commit/f882dd3231aa9a0e4a4f491e0120bf4062e5c30e)
5. **Browser lifecycle testing.** Test een achtergrondtab, terugnavigeren via de back-forward cache en een herlaadbeurt na het verwijderen van een tab uit het geheugen afzonderlijk. Leg vast wat werkelijk gebeurde, bijvoorbeeld via `pageshow.persisted`. Controleer verouderde status, dubbele timers en dubbele abonnementen. [Chrome over paginafasen](https://developer.chrome.com/docs/web-platform/page-lifecycle-api) · [web.dev over bfcache](https://web.dev/articles/bfcache)
6. **Upgrade and rollback testing.** Houd versie A open, publiceer B in een geïsoleerde testomgeving, open een tweede tab en laat A een uitgesteld asset laden. Draai terug naar A. Controleer welke combinatie van JavaScript, WASM, workers en caches actief is. Een incompatibele combinatie moet begrijpelijk herstellen. Test bij een service worker ook het wachten en activeren van de update. [web.dev over de service worker](https://web.dev/articles/service-worker-lifecycle)

### Peer Network en Audio Fusion

- **Dubbele audiotrack bij reconnect.** Laat de automatische herpublicatie en een expliciete publicatie van dezelfde track samenvallen. Controleer bij de ontvanger het aantal actieve tracks, callbacks en hoorbare signalen, ook na opnieuw verbreken. [LiveKit #507](https://github.com/livekit/client-sdk-js/issues/507)
- **Lekken bij dempen.** Herhaal dempen en hervatten in één room en verlaat daarna de room. Vergelijk na meerdere cycli het aantal door de library beheerde audio-contexten, nodes en listeners. Controleer ook dat een door de aanroeper beheerde track bruikbaar blijft. [LiveKit #1969](https://github.com/livekit/client-sdk-js/issues/1969)
- **Wissel van audiobron.** Speel een bekende toon en spraak af. Wissel waar mogelijk tussen Bluetooth en de ingebouwde audio, keer terug en vergelijk sampletempo, toonhoogte, duur en gaten. Controleer op de 16 kHz-uitvoer of de tijdlijn blijft kloppen. [WebKit #232822](https://bugs.webkit.org/show_bug.cgi?id=232822)
- **Gemiste audiodeadlines.** Test verschillende blokgroottes en grillige aanlevertijden terwijl de browser ander werk uitvoert. Tel ontbrekende en dubbele samples, buffertekorten en de langste onderbreking. Een goed gemiddelde kan een hoorbare hapering verbergen. [Chrome over AudioWorklet en ringbuffers](https://developer.chrome.com/blog/audio-worklet-design-pattern)

### Device Profiler en Model Cache

- **Meetresolutie.** Simuleer een klok die meerdere opeenvolgende aanroepen dezelfde waarde geeft. Vergelijk met echte browserklokken. Controleer dat een te korte meting of ontbrekende opslaginformatie herkenbaar blijft als onzeker. Geef schattingen een bron en eenheid. [MDN over performance.now](https://developer.mozilla.org/en-US/docs/Web/API/Performance/now) · [Opslagschattingen](https://developer.mozilla.org/en-US/docs/Web/API/StorageManager/estimate)
- **Gelijktijdige modeldownloads.** Een melding bij Transformers.js betrof Node-processen. Test de Hydra-variant met twee tabs die dezelfde revisie laden. Pauzeer de eerste schrijver halverwege en open het model vanuit de tweede tab. Alleen een volledig gevalideerd bestand mag als gereed verschijnen. Beëindig de schrijver en controleer herstel. [Transformers.js #1544](https://github.com/huggingface/transformers.js/issues/1544)
- **Opslag verdwijnt.** Simuleer ontbrekende cacheonderdelen en een quotafout tijdens opslag. Heropen de library offline en vervolgens online. Controleer status, bruikbare bestaande bestanden, vrijgave van locks en hervatting. Meet hoeveel bytes opnieuw zijn opgehaald. [WebKit over quota en verwijdering](https://webkit.org/blog/14403/updates-to-storage-policy/)

### Transcription en Distributed LLM

- **Kwaliteitsregressie bij een runtime-update.** Verwerk dezelfde spraak met korte zinnen, stiltes en een laatste zachte zin. Varieer per vergelijking één factor, zoals runtimeversie, encoderprecisie of timestamps. Controleer woorden én segmentgrenzen, laatste segment, tijdsvolgorde en fout per spreker. [Transformers.js #1590](https://github.com/huggingface/transformers.js/issues/1590) · [#1684](https://github.com/huggingface/transformers.js/issues/1684)
- **Boundary value analysis.** Bepaal de werkelijke allocatie- of blokgrens van deze build. Meet bij grens − 1, grens en grens + 1 in de juiste eenheid. Gebruik werkelijk gevulde context en meet zowel de eenmalige sprong als herhaalde allocaties. Pas dezelfde methode toe op maximale berichtgroottes en audiovensters. [ONNX Runtime #33751](https://github.com/microsoft/onnxruntime/issues/33751)
- **Responsiveness testing.** Bedien de app tijdens laden en promptverwerking. Meet per fase de langste blokkering, tijd tot zichtbare feedback en tijd tot annuleren werkelijk werk stopt. Vergelijk kleine en grote batches onder dezelfde belasting. [wllama #249](https://github.com/ngxson/wllama/issues/249) · [web.dev over lange taken](https://web.dev/articles/optimize-long-tasks)
- **Trage modelverdeling.** Meet bij koude en warme start lezen, verificatie, wachttijd, verzending en installatie per peer afzonderlijk. Controleer in een tijdlijn welke stappen elkaar blokkeren en of een al gecachet model opnieuw wordt verstuurd. De bron gaat over native RPC. Meet Hydra’s browserpad apart. [llama.cpp #25890](https://github.com/ggml-org/llama.cpp/issues/25890)
- **GPU valt weg.** Test verlies van het device tijdens laden en tijdens generatie via een testadapter of gecontroleerde teardown. Controleer foutmelding, beëindiging van lopende aanvragen en een nieuwe geldige generatie. Rapporteer welke backend na herstel werkelijk draait. Onderscheid gesimuleerd verlies van een fysiek incident. [MDN over GPUDevice.lost](https://developer.mozilla.org/en-US/docs/Web/API/GPUDevice/lost)

### Workload Scheduler en gedeelde toestand

- **Failover and recovery testing.** Laat de worker met het enige tussenresultaat wegvallen. Test zowel een reproduceerbare berekening als een taak waarvan invoer ontbreekt. Controleer herberekening of een expliciete onderbreking. Laat de oude worker vervolgens terugkomen en verifieer dat zijn verouderde resultaat geen tweede uitvoer veroorzaakt. [Dask over herstel](https://distributed.dask.org/en/stable/resilience.html)
- **Convergence testing.** Laat twee gebruikers offline hetzelfde alineabegin bewerken. Synchroniseer in verschillende volgordes en herhaal updates waar het protocol dit toestaat. Controleer gelijke eindtoestand én de inhoud tegen een vooraf bepaald voorbeeld. Test in Hydra apart dat een oude offline kopie na een sessiereset geen gewiste tekst terugbrengt. [y-prosemirror #161](https://github.com/yjs/y-prosemirror/issues/161) · [Yjs-updatecontract](https://docs.yjs.dev/api/document-updates)

### Brand en browserinterfaces

- **Isolatie van SVG-instanties.** Render hetzelfde icoon tweemaal. Verberg, verwijder en herplaats de eerste instantie. Controleer met een gerichte visuele vergelijking dat de tweede zichtbaar en correct blijft, inclusief lokale verwijzingen naar maskers, kleurverlopen en labels waar aanwezig. Test bij Hydra ook twee koppen met tegengestelde microfoonstatus. [Fluent UI System Icons #936](https://github.com/microsoft/fluentui-system-icons/issues/936)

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
