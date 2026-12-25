# Library-review

Voer deze opdracht uit in de doelrepository die de gebruiker in Codex heeft geopend. Het resultaat staat rechtstreeks op `main`, met herstelde fouten, reproduceerbare metingen en documentatie die klopt met de geteste code. Een andere ontwikkelaar moet de library kunnen installeren, gebruiken en de belangrijkste proeven kunnen herhalen.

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

### Fuzz de publieke API

- **Definieer het verwachte gedrag.** Leg per ingang vast wat een geldig resultaat is en hoe ongeldige invoer wordt afgehandeld. Controleer het resultaat inhoudelijk. Bij ongeldige invoer verwacht je de gedocumenteerde fallback, een foutresultaat of een gerichte exception die de aanroeper kan opvangen. Toets ook afgewezen promises. De foutmelding moet duidelijk maken welk argument of welke toestand het probleem veroorzaakt.
- **Genereer invoer en handelingen.** Combineer geldige waarden met verkeerde types, ontbrekende velden, lege verzamelingen, Unicode en waarden rond ondersteunde grenzen. Roep een JavaScript-API ook aan vanuit gewoon JavaScript. Genereer voor interfaces met toestand reeksen zoals initialiseren → geldige update → ongeldige update → geldige update → opruimen. Controleer na iedere stap de toestand en het gedrag van andere instanties.
- **Maak fouten herhaalbaar.** Gebruik vaste seeds in de gewone CI-run. Bied een uitgebreidere run met instelbare seed en aantal gevallen. Noteer bij een fout de seed, invoer, handelingen en het herhaalcommando. Verklein het geval en bewaar het als regressietest.

### Controleer browsergedrag en zichtbare layout

- **Laden en gebruiken.** Laad het gebouwde pakket vanuit een consumer in Chromium, Firefox en WebKit. Doorloop dezelfde kernhandeling in elke engine en rapporteer ontbrekende dekking. Test waar relevant het projectsubpad, vertraagde assets en herstel na een laadfout.
- **Visuele interfaces.** Test een breed en smal scherm, een smalle container binnen een brede pagina, lange tekst en 200% zoom of tekstvergroting. Neem waar relevant vertraagde fonts en verminderde beweging mee. Controleer dat bediening bereikbaar blijft, labels leesbaar zijn en content en focusranden binnen de bedoelde grenzen vallen.
- **Automatiseer de verwachtingen.** Gebruik DOM-, focus- en geometriecontroles voor functionele eisen en screenshots voor visuele regressies. Leg toegestane browserverschillen vast. Bij een library zonder eigen UI volstaan de toepasselijke browser- en consumercontroles.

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
- **Eindcontrole.** Herhaal installatie, compilerchecks, lint, build, tests en consumerproef op de uiteindelijke revisie. Haal de laatste `main` op, integreer tussentijdse wijzigingen en herhaal de controles op de geïntegreerde versie. Commit en push rechtstreeks naar `main` zonder force-push of pull request. Volg de Actions-run voor de gepushte commit en herstel oplosbare fouten. Controleer bij een deployment ook de live versie. Onderscheid lokale testresultaten, CI en fysieke tests.
- **Eindrapport.** Link de eindcommit en de bijbehorende Actions-run. Rapporteer ook de geteste browsers, relevante layoutcontexten, fuzzdekking en herhaalcommando’s. Vat samen wat is hersteld, welke architectuurbeslissingen zijn genomen en wat de metingen vóór en na laten zien. Vermeld per belangrijke proef de omgeving en de uitkomst: geslaagd, gefaald, overgeslagen of geblokkeerd. Geef bij open punten het effect op de gebruiker en wat nodig is om ze af te sluiten.
